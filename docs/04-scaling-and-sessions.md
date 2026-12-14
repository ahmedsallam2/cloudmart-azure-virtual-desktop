# Part 4: Scaling and session management

## Goal

1. **4a.** Load balancing and max session limit ✅
2. **4b.** Drain mode ✅
3. **4c.** Monitor active and disconnected sessions ✅
4. **4d.** Start VM on Connect ✅
5. **4e.** Scaling plan with automatic start and deallocation ✅

## Concept

| | Breadth-first | Depth-first |
|---|---|---|
| New session goes to | The host with the **fewest** sessions | The host with the **most** sessions that is still below the limit |
| Effect | Load spread evenly, best performance | Hosts fill one by one, so the others stay empty |
| Good for | Peak hours | Saving money: empty hosts can be shut down |

**Max session limit** caps how many sessions one host takes. **Drain mode** stops a host from taking **new** sessions while existing ones continue, used before maintenance.

A **deallocated** VM costs nothing for compute; only its disk is billed. Two features turn VMs off and on for us:

| Feature | Starts VMs when | Stops VMs |
|---|---|---|
| **Start VM on Connect** | A user connects and no host is running | No |
| **Scaling plan** | Load rises above the capacity threshold, or a schedule phase begins | Yes, when hosts are empty and not needed |

Both need the **Azure Virtual Desktop** service principal to hold **Desktop Virtualization Power On Off Contributor** on the VMs' resource group.

## 4a. Load balancing and max sessions

Host pool → **Properties**

| Field | Value |
|---|---|
| Load balancing algorithm | Depth-first (created as Breadth-first) |
| Max session limit | 2 |
| Start VM on connect | Yes |

![Host pool properties](images/04-hostpool-properties.png)

![Start VM on Connect](images/04-start-vm-on-connect.png)

With Depth-first, two users landed on the same host while the other host stayed empty (see part 1):

![Two sessions on one host](images/01-two-sessions-one-host.png)

## 4b. Drain mode

**Existing sessions continue.** With drain mode on, both users stayed connected to `sallamavd-1`:

![Drain on, existing sessions kept](images/04-drain-on-existing-sessions.png)

**Disconnected is not signed out.** Closing a RemoteApp window only **disconnects** the session. The user reconnected to the same session on the drained host, which is by design so work in progress is not lost:

![Disconnected session](images/04-drain-disconnected.png)

**New sessions go elsewhere.** After the user was signed out from the portal, the new session went to `sallamavd-0`:

![New session on sallamavd-0](images/04-drain-redirect-host0.png)

### Drain mode and the scaling plan

While testing, the scaling plan changed drain mode by itself: during ramp-down it drains a host it wants to stop, and it turned drain off on another host it needed. Stopping the scaling plan in the middle left **both** hosts drained, and the next user got *"no available resources"* (documented in part 5). In production, exclude a host from autoscale with the scaling plan's **exclusion tag** before putting it in drain mode for maintenance.

## 4c. Monitor sessions

Host pool → **Session hosts** shows sessions per host; select a host → **Users** for each user's state (**Active** or **Disconnected**). The same data is in Log Analytics (part 5).

![Session hosts](images/04-session-hosts-available.png)

## 4d. Start VM on Connect

Both hosts deallocated, no sessions:

![Both deallocated](images/04-both-deallocated.png)

A user opened the desktop; the client showed *"Virtual machine starting"*:

![Virtual machine starting](images/04-vm-starting.webp)

The host came up and took the session. The other host stayed deallocated:

![sallamavd-1 running](images/04-start-vm-host1-running.png)

The VM's activity log shows **Start Virtual Machine** by **Azure Virtual Desktop** right after the manual deallocate:

![Start by Azure Virtual Desktop](images/04-vm-activity-start-on-connect.png)

## 4e. Scaling plan

Portal → **Scaling plans** → **+ Create**

| Field | Value | Why |
|---|---|---|
| Name | `sallam-avd-scaling` | |
| Location | Central US | Same region as the host pool |
| Time zone | (UTC+02:00) Cairo | Schedules follow local working hours |
| Scaling method | Power management autoscaling | Turns existing VMs on and off. Dynamic autoscaling (create and delete VMs) needs a session host configuration, which this host pool does not use |

**Schedule** `schedule-all-days` (Mon, Tue, Wed, Thu, Sat, Sun; Friday has no schedule, so autoscale does nothing that day)

| Phase | Start | Load balancing | Min % hosts | Capacity threshold |
|---|---|---|---|---|
| Ramp-up | 08:00 | Breadth-first | 50% (one host) | 60% |
| Peak | 09:00 | Depth-first | | 60% |
| Ramp-down | 17:00 | Depth-first | 0% | 90% |
| Off-peak | 22:00 | Depth-first | | 90% |

Ramp-down: **Force sign out = No**, stop VMs only when they have **no active or disconnected sessions**, so nobody loses unsaved work. With **0%** minimum hosts, every host can be stopped; Start VM on Connect covers late users.

![General](images/04-schedule-general.png)

![Ramp-up](images/04-schedule-ramp-up.png)

![Peak](images/04-schedule-peak.png)

![Ramp-down](images/04-schedule-ramp-down.png)

![Off-peak](images/04-schedule-off-peak.png)

![Review](images/04-scaling-review.png)

**Problem:** creating the plan with the host pool assignment failed:

```
BadRequest: unable to access host pool with name 'sallam-avd-hp', please make sure that you have given
the Azure Virtual Desktop service permissions to access your resource
```

**Fix:** assign **Desktop Virtualization Power On Off Contributor** on `sallam-AVD-RG` to the **Azure Virtual Desktop** service principal (part 5), then assign the host pool:

![Scaling plan assigned](images/04-scaling-assigned.png)

The scaling plan also sends its decisions to Log Analytics:

![Scaling plan diagnostics](images/04-scaling-diagnostics.png)

### Automatic deallocation and start

With one user signed out, `sallamavd-1` held 1 of 2 sessions (50%, below the 90% threshold), so `sallamavd-0` was not needed and was shut down:

![sallamavd-0 shutting down](images/04-autoscale-shutdown.png)

When the second user came back, `sallamavd-1` was at 2 of 2 (100%, above 90%), so the plan started `sallamavd-0` again. All of it is in the activity logs, initiated by **Azure Virtual Desktop**:

![Host pool activity: autoscale updating session hosts](images/04-hostpool-activity-autoscale.png)

![VM activity: Deallocate then Start, 4 minutes apart](images/04-vm-activity-dealloc-start.png)

| Users signed in | Load on running hosts | Scaling plan decision |
|---|---|---|
| 1 | 1 of 2 = 50% | Below 90%: deallocate the empty host |
| 2 | 2 of 2 = 100% | Above 90%: start another host |

## How this saves money

Without automation both hosts run 24/7, about 730 hours each a month. With Depth-first, the scaling plan and Start VM on Connect, hosts run only while people work and only as many as the load needs. Deallocated hosts pay only for their disks. See the [cost estimate](05-security-monitoring-cost.md#cost-estimate).

## Result

Sessions pack onto as few hosts as possible, drain mode moves new users off a host without disconnecting anyone, and VMs start and stop on their own based on schedule and load.
