# CloudMart on Azure Virtual Desktop

A hands-on project for **Azure Virtual Desktop (AVD)**. CloudMart staff get Windows 11 desktops and published apps from Azure, with roaming profiles, automatic scaling to save money, and no inbound ports open to the internet.

Each part is documented in [`docs/`](docs/) with the concept, the exact Azure Portal settings, screenshots, and the problems hit along the way. An animated HTML version of the same docs is in [`site/index.html`](site/index.html).

## Architecture

![Architecture](docs/images/architecture.svg)

```mermaid
flowchart LR
    user[Users<br/>Windows App / web client] -- "HTTPS 443" --> cp
    subgraph ms[Microsoft-managed control plane]
        cp[Gateway + Broker<br/>Workspace feed]
    end
    subgraph rg[Resource group: sallam-AVD-RG, Central US]
        subgraph vnet[VNet sallam-vnet-avd / snet-sessionhosts 10.0.1.0/24<br/>NSG sallam-avd-nsg, no public IPs]
            h0[sallamavd-0<br/>Win 11 multi-session]
            h1[sallamavd-1<br/>Win 11 multi-session]
        end
        hp[Host pool sallam-avd-hp<br/>Pooled, max 2 sessions]
        sp[Scaling plan<br/>sallam-avd-scaling]
        st[(Azure Files Premium<br/>sallamavdprofile/profiles<br/>FSLogix VHDX)]
        law[Log Analytics<br/>sallam-avd-law]
    end
    h0 & h1 -- "reverse connect, outbound 443" --> cp
    h0 & h1 -- "SMB 445, Entra Kerberos" --> st
    sp -- "start / deallocate" --> h0 & h1
    hp -. diagnostics .-> law
```

## Azure resources

| Resource | Name | Notes |
|---|---|---|
| Resource group | `sallam-AVD-RG` | Central US |
| Virtual network / subnet | `sallam-vnet-avd` / `snet-sessionhosts` | 10.0.1.0/24, default outbound access (see part 1) |
| Network security group | `sallam-avd-nsg` | On the subnet, default rules only, no inbound from the internet |
| Host pool | `sallam-avd-hp` | Pooled, Depth-first, max 2 sessions per host, Start VM on Connect |
| Session hosts | `sallamavd-0`, `sallamavd-1` | Standard_D2s_v6 (2 vCPU, 8 GB), Windows 11 Enterprise multi-session 25H2, Microsoft Entra joined, no public IP |
| Workspace | `sallam-avd-ws` | Feed shown in Windows App |
| Desktop app group | `sallam-avd-hp-DAG` | Full desktop |
| RemoteApp app group | `sallam-avd-remoteapp` | Edge, Task Manager, 7-Zip, Notepad++ |
| Storage account / file share | `sallamavdprofile` / `profiles` | Azure Files Premium (SSD), 100 GiB, LRS, Microsoft Entra Kerberos |
| Scaling plan | `sallam-avd-scaling` | Power management autoscaling, Cairo time zone |
| Log Analytics workspace | `sallam-avd-law` | Host pool and scaling plan diagnostics |

## Users

| User | App group | Sees in Windows App |
|---|---|---|
| Ahmed Sallam | Desktop | SessionDesktop |
| user1 | RemoteApp | The four published apps |

Both have **Virtual Machine User Login** on the resource group.

## Project parts

| # | Part | Azure concepts |
|---|---|---|
| 1 | [Host pool and user access](docs/01-host-pool-and-access.md) | Host pools, session hosts, workspaces, Entra join, reverse connect |
| 2 | [Desktop and RemoteApp](docs/02-desktop-and-remoteapp.md) | App groups, preferred app group type, publishing apps |
| 3 | [FSLogix profiles](docs/03-fslogix-profiles.md) | Profile containers, Azure Files, Entra Kerberos, share and NTFS permissions |
| 4 | [Scaling and session management](docs/04-scaling-and-sessions.md) | Load balancing, max sessions, drain mode, Start VM on Connect, scaling plans |
| 5 | [Security, monitoring and cost](docs/05-security-monitoring-cost.md) | RBAC, NSG, Log Analytics (KQL), troubleshooting, Pooled vs Personal, cost |

## Result in one line

Two pooled hosts serve Desktop and RemoteApp users. Profiles follow users between hosts and are isolated from each other. The scaling plan was seen deallocating an idle host and starting it again when load rose, and Start VM on Connect started a host from fully deallocated. Estimated monthly cost drops from about **$205** to about **$83** with autoscaling (see [part 5](docs/05-security-monitoring-cost.md#cost-estimate)).
