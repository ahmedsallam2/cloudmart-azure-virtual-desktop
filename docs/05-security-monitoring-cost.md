# Part 5: Security, monitoring and cost

## Goal

1. **5a.** RBAC with least privilege ✅
2. **5b.** Network security: no public inbound RDP ✅
3. **5c.** Monitor health, sessions and failures ✅
4. **5d.** Investigate and document a connection issue ✅
5. **5e.** Pooled vs Personal ✅
6. **5f.** Cost estimate ✅

## 5a. RBAC

Azure has two separate permission systems, and this project needed both:

| | Azure RBAC | Microsoft Entra roles |
|---|---|---|
| Controls | Resources: VMs, storage, host pools | Identities: users, apps, consent |
| Example | Owner, Contributor | User Administrator, Cloud Application Administrator |

Owner on the subscription could not grant admin consent for the storage app (part 3), because consent is an Entra action.

**Role assignments used**

| Role | Assigned to | Scope | Why |
|---|---|---|---|
| Desktop Virtualization User | Users | Each app group | See the desktop or apps in the feed |
| Virtual Machine User Login | The AVD users | `sallam-AVD-RG` | Sign in to Entra-joined hosts, without local admin rights |
| Desktop Virtualization Power On Off Contributor | Azure Virtual Desktop service principal | `sallam-AVD-RG` | Scaling plan and Start VM on Connect |
| Storage File Data SMB Share Contributor | All authenticated users (default share-level permission) | `sallamavdprofile` | Read and write their own profile; NTFS limits them to their folder |

![Power On Off Contributor for Azure Virtual Desktop](images/05-power-on-off-role.png)

Working with only **Contributor** at first showed why each right matters: assigning users failed with `AuthorizationFailed` (`Microsoft.Authorization/roleAssignments/write`), and creating users failed with *Insufficient privileges*.

![AuthorizationFailed](images/05-assignment-failed.png)

## 5b. Network security

**No public IP.** The hosts only have private addresses in `snet-sessionhosts`. Reverse connect means they only make **outbound** connections, so nothing on the internet can reach RDP (3389), which is the most common target for brute-force attacks.

![No public IP](images/05-vm-no-public-ip.png)

**NSG on the subnet** (defense in depth): if someone later adds a public IP by mistake, the NSG still blocks inbound traffic. Default rules only:

| Direction | Rule | Effect |
|---|---|---|
| Inbound | AllowVnetInBound, AllowAzureLoadBalancerInBound | Traffic inside the VNet only |
| Inbound | **DenyAllInBound** | Blocks RDP and everything else from the internet |
| Outbound | AllowInternetOutBound | Hosts reach the AVD service, Entra ID and Azure Files on 443/445 |

![NSG inbound rules](images/05-nsg-inbound.png)

![NSG outbound rules](images/05-nsg-outbound.png)

![NSG on snet-sessionhosts](images/05-nsg-subnet.png)

Both hosts stayed **Available** after the NSG was attached:

![Hosts available with the NSG](images/05-hosts-after-nsg.png)

**Further hardening for production:** keep the subnet private (no default outbound) and add a NAT gateway; use private endpoints for the storage account; require MFA with Conditional Access for Windows App (excluding the storage app); turn on Microsoft Defender for Servers.

## 5c. Monitoring

Workspace `sallam-avd-law` (Pay-as-you-go). Host pool → **Diagnostic settings** → **allLogs** → `sallam-avd-law`. The scaling plan sends its logs to the same workspace (part 4).

![Log Analytics workspace](images/05-log-analytics-review.png)

![Host pool diagnostic setting](images/05-hostpool-diagnostic-setting.png)

**Sessions:** who connected, to which host, from which client

```kusto
WVDConnections
| where TimeGenerated > ago(24h)
| where State == "Connected"
| project TimeGenerated, UserName, SessionHostName, ClientOS, ClientType
| order by TimeGenerated desc
```

![Connections](images/05-kql-connections.png)

**Failures**

```kusto
WVDErrors
| where TimeGenerated > ago(4d)
| summarize Count = count(), LastSeen = max(TimeGenerated) by CodeSymbolic, Source, UserName
| order by LastSeen desc
```

![Errors](images/05-kql-errors.png)

| Error | Source | Meaning |
|---|---|---|
| ConnectionFailedNoHealthyRdshAvailable | RDBroker | No host could take the session (see 5d) |
| ConnectionFailedClientDisconnect | RDGateway | The user closed the client before the connection finished |
| ConnectionBroken, MissedHeartbeatThresholdExceeded | Client | The connection dropped (network or browser) |
| WebCodecsGraphicsDecodingFailure | Client | Unsupported browser (Brave) for the web client |
| ConnectionInitiationSequenceTimeout | RDStack | The connection took too long to start |

**Host health**

```kusto
WVDAgentHealthStatus
| where TimeGenerated > ago(24h)
| summarize arg_max(TimeGenerated, Status, LastHeartBeat) by SessionHostName
```

![Health](images/05-kql-health.png)

## 5d. Connection issue: "No available resources"

**Symptom.** user1 opened Notepad++ and got: *"We couldn't connect because there are currently no available resources."*

![No available resources](images/04-no-available-resources.png)

**Investigation.**

1. Log Analytics `WVDErrors`: **ConnectionFailedNoHealthyRdshAvailable** from the **RDBroker** at the same time, so the broker found no host to place the session on (first row of the errors screenshot above).
2. Host pool → **Session hosts**: `sallamavd-1` was in **drain mode** (set by hand for the drain test), and `sallamavd-0` was also in **drain mode**.
3. Host pool → **Activity log**: *Sessionhosts Write* operations by **Azure Virtual Desktop**, meaning the scaling plan had changed the session hosts. During ramp-down it drains a host it plans to stop. The scaling plan was then disabled for the test, which left that host drained.

**Root cause.** Every host was in drain mode, so there was no host that accepted new sessions. Start VM on Connect does not help here: it starts stopped VMs, it does not clear drain mode.

**Fix.** Turn drain mode off on `sallamavd-0` and reconnect. The session landed on `sallamavd-0`.

**Prevention.** Check drain mode on every host after changing autoscale; use the scaling plan's exclusion tag for hosts under maintenance; alert on `ConnectionFailedNoHealthyRdshAvailable`.

### Other issues met during the project

| Symptom | Cause | Fix |
|---|---|---|
| Session host missing, DSC extension failed | Private subnet, no outbound access to download the agent | Allow outbound (part 1) |
| *"Sign in failed. Please check your username and password"* | User lacked **Virtual Machine User Login** | Assign the role on the resource group |
| Profile not created, FSLogix error 1265 | No admin consent for the storage app | Admin consent, then a new session (part 3) |
| Scaling plan creation failed (BadRequest) | Azure Virtual Desktop lacked Power On Off Contributor | Assign the role (part 4) |

## 5e. Pooled vs Personal

| | Pooled (used here) | Personal |
|---|---|---|
| Users per VM | Many, shared (Windows multi-session) | One user owns one VM |
| Profile | Must roam (FSLogix) | Stays on the VM |
| User can install apps or have admin rights | No | Yes |
| Hosts for 4 users | 2 (max 2 sessions each) | 4 |
| Scaling | Pack users, stop empty hosts | Each VM on or off for its owner |
| Best for | Task and knowledge workers with the same apps | Developers, power users, apps that need a dedicated machine |

## Cost estimate

Monthly estimate for 2 hosts and 4 users in Central US, pay-as-you-go. **Prices are estimates and must be checked in the [Azure pricing calculator](https://azure.microsoft.com/pricing/calculator/)** before use.

Assumptions:

- Standard_D2s_v6 at about **$0.114/hour**. AVD with Windows 11 Enterprise multi-session is billed at the base (Linux) rate when users hold an eligible license (Microsoft 365 E3/E5, Business Premium, or Windows Enterprise E3/E5). User licenses are not included.
- OS disk: Standard SSD 128 GiB (E10), about $9.60 a month each, billed even while the VM is deallocated.
- Azure Files Premium: 100 GiB provisioned at about $0.16 per GiB.
- Log Analytics: under 1 GB a month, about $3.
- The AVD control plane is free.
- With autoscaling: 22 working days, the first host runs about 10 hours a day (08:00 to 18:00) and the second about 8 hours a day when all four users are signed in.

**Without autoscaling** means no scaling plan and no Start VM on Connect: both VMs run 24 hours a day, 7 days a week, even when nobody is signed in. **With autoscaling**, hosts run only during working hours and the second host only when the first is full; the rest of the time they are deallocated and compute is not billed.

| Item | Without autoscaling (24/7) | With autoscaling |
|---|---|---|
| Compute | 2 × 730 h × $0.114 = **$166.44** | (220 h + 176 h) × $0.114 = **$45.14** |
| OS disks | $19.20 | $19.20 |
| Azure Files Premium | $16.00 | $16.00 |
| Log Analytics | ~$3.00 | ~$3.00 |
| **Total per month** | **~$205** | **~$83** |

Autoscaling cuts compute by about **73%** and the total by about **59%**. The saving grows with more hosts, because disks and storage are a smaller share of the bill.

For comparison, **Personal** for the same 4 users needs 4 VMs: about $333 a month of compute always on, or about $100 with Start VM on Connect and the same working hours, plus 4 disks.
