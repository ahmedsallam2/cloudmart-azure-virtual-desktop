# Part 2: Desktop and RemoteApp

## Goal

1. **2a.** Full desktop for selected users ✅ (part 1)
2. **2b.** RemoteApp app group ✅
3. **2c.** Install and publish two sample apps ✅
4. **2d.** Different users for Desktop and RemoteApp ✅
5. **2e.** Verify access and explain the difference ✅

## Concept

| | Full Desktop | RemoteApp |
|---|---|---|
| What the user sees | A whole Windows desktop in one window | Only the app, in its own window next to local apps |
| What the user can open | Anything installed on the host | Only the published apps. No Start menu, no File Explorer |
| Feels like | Using another computer | The app is installed locally |
| Good for | Knowledge workers who need a full workspace | Contractors, or a team that needs one line-of-business app |

The apps are installed **on the session hosts**, so a desktop user can also start them from the Start menu. The app group only decides **how** they are delivered. To stop desktop users from running some apps you need AppLocker or Intune policies; app groups do not do that.

**Preferred app group type:** when a user is assigned to **both** the Desktop and a RemoteApp group of the same host pool, only the preferred type shows in the feed. Our host pool prefers Desktop, so users with both see only the desktop. This is why users were split between the two groups.

![Only the desktop shows when a user has both](images/01-windows-app-desktop-only.png)

## 2b. RemoteApp app group

Host pool → **Application groups** → **+ Create**

| Field | Value |
|---|---|
| Name | `sallam-avd-remoteapp` |
| Type | RemoteApp |
| Applications | Microsoft Edge, Task Manager (built into Windows) |
| Workspace | Registered automatically to `sallam-avd-ws`, because another app group of the same host pool is already registered there |

![Built-in apps from the Start menu](images/02-start-menu-apps.png)

![Workspace registration](images/02-remoteapp-workspace.png)

![RemoteApp group review](images/02-remoteapp-review.png)

## 2c. Install and publish two apps

Edge and Task Manager come with Windows. To cover **install** as well as **publish**, two more apps were installed on **both** hosts with **Run command**, without signing in to the VMs: **7-Zip** (latest x64 MSI from 7-zip.org) and **Notepad++** (latest x64 installer from its official GitHub releases, signature checked).

```powershell
[Net.ServicePointManager]::SecurityProtocol = [Net.SecurityProtocolType]::Tls12
$ProgressPreference = 'SilentlyContinue'
$dir = "C:\Temp\apps"; New-Item $dir -ItemType Directory -Force | Out-Null

# 7-Zip: latest x64 MSI from the official site
$page = Invoke-WebRequest "https://www.7-zip.org/download.html" -UseBasicParsing
$msiName = ($page.Links.href | Where-Object { $_ -match '^a/7z\d+-x64\.msi$' } | Select-Object -First 1)
$msi = Join-Path $dir "setup-7zip.msi"
Invoke-WebRequest "https://www.7-zip.org/$msiName" -OutFile $msi -UseBasicParsing
Start-Process msiexec.exe -ArgumentList "/i `"$msi`" /qn /norestart" -Wait

# Notepad++: latest x64 installer from the official GitHub releases
$installer = Join-Path $dir "setup-npp.exe"
$rel = Invoke-RestMethod "https://api.github.com/repos/notepad-plus-plus/notepad-plus-plus/releases/latest" -Headers @{ 'User-Agent' = 'avd-lab' }
$asset = $rel.assets | Where-Object { $_.name -match 'Installer\.x64\.exe$' } | Select-Object -First 1
Invoke-WebRequest $asset.browser_download_url -OutFile $installer -UseBasicParsing
"Notepad++ signature: " + (Get-AuthenticodeSignature $installer).Status
Start-Process $installer -ArgumentList "/S" -Wait

# Verify both apps
$npp = Join-Path (Join-Path $env:ProgramFiles "Notepad++") "notepad++.exe"
$7z  = Join-Path (Join-Path $env:ProgramFiles "7-Zip") "7zFM.exe"
"7-Zip installed:     " + (Test-Path $7z) + "  ($msiName)"
"Notepad++ installed: " + (Test-Path $npp) + "  ($($rel.tag_name))"
```

![Install output](images/02-install-apps-output.png)

> **Run command gotcha:** the portal turns `\n` inside the script into a new line, so a path like `C:\Temp\apps\npp.exe` broke into two lines. The script builds paths with `Join-Path` and avoids file names that start with `n`.

Pooled hosts must be identical: a RemoteApp user can land on any host, so an app missing on one host fails for whoever lands there.

### Publish

RemoteApp group → **Applications** → **+ Add**

| App | Source | Path | Identifier |
|---|---|---|---|
| 7-Zip | Start menu | `C:\Program Files\7-Zip\7zFM.exe` | 7-Zip File Manager |
| Notepad++ | File path | `C:\Program Files\Notepad++\notepad++.exe` | `NotepadPlusPlus` (display name `Notepad++`) |

![Add 7-Zip](images/02-add-7zip.png)

**Problem:** adding Notepad++ from the Start menu used the identifier `Notepad++`, and the portal then failed with *"Failed to retrieve application"*. The `+` in a resource name breaks the API URL (`+` is read as a space). Fix: add it again from **File path** with the identifier `NotepadPlusPlus` and keep `Notepad++` only as the display name.

![Notepad++ from the Start menu](images/02-add-notepadpp-start-menu.png)

![Failed to retrieve application](images/02-notepadpp-name-error.png)

![Notepad++ from File path](images/02-add-notepadpp-filepath.png)

![Four published apps](images/02-remoteapp-applications.png)

## 2d. Assignments

| App group | Users |
|---|---|
| `sallam-avd-hp-DAG` (Desktop) | Ahmed Sallam |
| `sallam-avd-remoteapp` (RemoteApp) | user1 |

## 2e. Verify

The desktop user sees only **SessionDesktop** (part 1). The RemoteApp user sees only the four apps:

![RemoteApp feed](images/02-windows-app-remoteapps.png)

Notepad++ opens as a single window, with no Windows desktop around it:

![Notepad++ as a RemoteApp](images/02-notepadpp-remoteapp-session.png)

## Result

The same hosts serve a full desktop to one group of users and four individual apps to another. RemoteApp users only reach what was published.
