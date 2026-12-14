# Part 1: Host pool and user access

## Goal

Give CloudMart users a Windows 11 desktop from Azure:

1. **1a.** Resource group and network ✅
2. **1b.** Pooled host pool with two Windows 11 multi-session hosts, joined to Microsoft Entra ID ✅
3. **1c.** Workspace and Desktop app group ✅
4. **1d.** Give users access ✅
5. **1e.** Validate access, with more than one user on the same host ✅

## Concept

AVD is split in two:

| | Control plane | Session hosts |
|---|---|---|
| Managed by | Microsoft | Us |
| What it is | Web access, gateway, broker, diagnostics, the workspace feed | Windows VMs that run the user sessions |
| Billed? | No | Yes (compute, disks) |

The building blocks:

| Object | What it does |
|---|---|
| **Host pool** | A group of identical session hosts. **Pooled**: users share hosts and get any free one. **Personal**: each user owns one VM |
| **Session host** | A VM with the AVD agent, registered to one host pool |
| **Application group** | What is published from the host pool: a **Desktop** or a set of **RemoteApps**. Users are assigned here |
| **Workspace** | Groups app groups into the feed users see in Windows App |

**Reverse connect:** the session hosts open an **outbound** connection on port 443 to the AVD service, and user traffic comes back through that connection. Nothing connects **in** to the VMs, so they need no public IP and no inbound RDP rule.

**Windows 11 Enterprise multi-session** lets several users sign in to the same VM at once, which is what makes a pooled host pool cheaper than one VM per user.

## 1a. Resource group and network

| Field | Value |
|---|---|
| Resource group | `sallam-AVD-RG`, Central US |
| Virtual network | `sallam-vnet-avd` |
| Subnet | `snet-sessionhosts` (10.0.1.0/24) |

![Resource group](images/01-resource-group.png)

![VNet deployment complete](images/01-vnet-deployment-complete.png)

## 1b. Host pool and session hosts

Portal → **Azure Virtual Desktop** → **Host pools** → **+ Create**

**Basics**

| Field | Value | Why |
|---|---|---|
| Host pool name | `sallam-avd-hp` | |
| Location | Central US | Metadata location, same region as the VMs |
| Preferred app group type | Desktop | See part 2 |
| Host pool type | Pooled | Users share hosts |
| Max session limit | 2 | Low on purpose, so a few test users can fill a host |
| Load balancing | Breadth-first (changed to Depth-first in part 4) | |

![Host pool review, basics](images/01-hostpool-review-basics.png)

**Virtual Machines**

| Field | Value | Why |
|---|---|---|
| Name prefix | `sallamavd` | Hosts become `sallamavd-0`, `sallamavd-1` |
| Image | Windows 11 Enterprise multi-session, 25H2 | |
| Size | Standard_D2s_v6 (2 vCPU, 8 GB) | See the problems below |
| Security type | Trusted launch | Secure boot and vTPM |
| OS disk | Standard SSD, 128 GB | |
| Network | `sallam-vnet-avd` / `snet-sessionhosts`, **Public inbound ports: None** | Reverse connect needs no inbound ports |
| Domain join type | Microsoft Entra ID | No domain controller needed |

![Host pool review, network and join](images/01-hostpool-review-network.png)

**Workspace:** new workspace `sallam-avd-ws`, with the default Desktop app group `sallam-avd-hp-DAG` registered to it.

The second host was added later from **Session hosts** → **+ Add** with the same settings:

![Add host review, basics](images/01-add-host-review-basics.png)

![Add host review, VMs](images/01-add-host-review-vms.png)

### Problems hit while creating the hosts

| Problem | Cause | Fix |
|---|---|---|
| `SkuNotAvailable` for Standard_D2as_v5 | No capacity for that size in Central US for this subscription | Pick another size |
| Deployment failed with Standard_D2ps_v6 | The **p** sizes are **Arm64**; the Windows image is x64 | Avoid sizes with **p** in the name |
| Host registered, but stayed missing from the host pool. The **DSC** extension failed with *"Unable to connect to the remote server"* | New VNets now get **private subnets** (no default outbound access). The DSC extension downloads the AVD agent from the internet and could not reach it | Untick **Enable private subnet** on the subnet, delete the VM (with its disk and NIC) and add it again. In production keep the subnet private and add a NAT gateway |

![Failed deployment (D2as_v5 / Arm64 attempts)](images/01-hostpool-deployment-failed.png)

![DSC extension failed](images/01-dsc-extension-failed.png)

After the fix both extensions succeeded: **AADLoginForWindows** (Entra join) and **Microsoft.PowerShell.DSC** (AVD agent).

![Extensions succeeded](images/01-extensions-succeeded.png)

![VM overview: D2s_v6, no public IP](images/01-vm-overview.png)

![Session host available](images/01-session-host-available.png)

## 1c. RDP properties for Entra-joined hosts

Host pool → **RDP Properties** → **Advanced**

| Property | Why |
|---|---|
| `targetisaadjoined:i:1` | Lets clients connect to Entra-joined hosts |
| `enablerdsaadauth:i:1` | Sign in with Microsoft Entra ID (single sign-on) |

![RDP properties](images/01-rdp-properties.png)

## 1d. User access

Two things are needed, at two different places:

| Role | Scope | What it allows |
|---|---|---|
| **Desktop Virtualization User** | The app group | See the desktop or apps in the feed |
| **Virtual Machine User Login** | The resource group | Sign in to the Entra-joined VMs (not as administrator) |

The role on the resource group, not on each VM, so any host added later is covered too. **User** Login rather than **Administrator** Login: least privilege.

> The first try to assign users failed with `AuthorizationFailed`: the Contributor role cannot write role assignments. The admin later gave the needed rights (see part 5).

## 1e. Validate access

Users sign in at [windows.cloud.microsoft](https://windows.cloud.microsoft) or in the Windows App. The desktop user sees **SessionDesktop** in the workspace feed:

![Windows App feed](images/01-windows-app-desktop.png)

![Desktop session](images/01-desktop-session.webp)

### Multiple users on the same host

Two users connected at the same time landed on the **same** host (Depth-first, max 2 sessions):

![Two sessions on one host](images/01-two-sessions-one-host.png)

![Two users on sallamavd-1](images/01-two-users-same-host.png)

## Result

A pooled host pool with two Entra-joined Windows 11 multi-session hosts, no public IPs, reached through the AVD service. Two users shared one host.
