# Part 3: FSLogix profiles

## Goal

Make each user's profile follow them to whichever pooled host they land on, while keeping profiles private:

1. **3a.** Storage account and Azure file share ✅
2. **3b.** Identity-based access with Microsoft Entra Kerberos ✅
3. **3c.** FSLogix profile containers on the hosts ✅
4. **3d.** Persistence across hosts ✅
5. **3e.** Profile isolation ✅ (after a fix)

## Concept

On a pooled host pool a user gets a different VM each time. Without roaming profiles their desktop, settings and files would be different on every host.

**FSLogix profile containers** put the whole Windows profile in a **VHDX** virtual disk on a file share. At sign-in FSLogix mounts the VHDX on the host as the user's profile; at sign-out it detaches it. The profile never lives on the VM.

| Layer | Controls | Set where |
|---|---|---|
| **Share-level permission** (RBAC) | Who can reach the share at all | Storage account |
| **NTFS permissions** (ACLs) | Who can open which folder inside the share | The share's folders |

**Why Microsoft Entra Kerberos and not "normal" Entra ID?** Windows mounts file shares over **SMB**, and SMB only understands Kerberos or NTLM, not OAuth tokens. With Entra Kerberos, Entra ID itself issues the Kerberos ticket for the storage account, so the share is opened **as the signed-in user**, with no domain controller.

| Option | Problem |
|---|---|
| Storage account key | One shared secret for everyone: no per-user identity, no isolation |
| AD DS | Domain controllers to build and run |
| Microsoft Entra Domain Services | A managed domain billed every hour |
| **Microsoft Entra Kerberos** ✅ | No extra infrastructure, works with cloud-only users |

## 3a. Storage account and file share

| Field | Value | Why |
|---|---|---|
| Storage account | `sallamavdprofile` | |
| Primary service | Azure Files | |
| Performance | Premium (SSD), file shares | Low latency at sign-in and sign-out |
| Redundancy | LRS | Enough for a lab |
| File share | `profiles`, 100 GiB provisioned | Premium bills the provisioned size, so keep it small |

![Storage account review](images/03-storage-account-review.png)

> The share was first created with 150 GiB and **Azure Backup enabled** (a new Recovery Services vault and daily policy). It was resized to 100 GiB, backup was stopped with **Delete backup data**, and the storage account was unregistered from the vault so the backup lock would not block cleanup later.

![File share review (before the fix)](images/03-file-share-review.png)

## 3b. Identity-based access

Storage account → **File shares** → **Identity-based access**

**Step 1:** Microsoft Entra Kerberos → **Enabled**. Domain name and GUID left empty (cloud-only users).

![Entra Kerberos enabled](images/03-entra-kerberos-enabled.png)

**Step 2:** Default share-level permission → **Enable permissions for all authenticated users and groups** → **Storage File Data SMB Share Contributor**. This is a storage account setting, not a role assignment, so Contributor was enough.

![Share-level permission](images/03-share-level-permissions.png)

Enabling Kerberos creates an app registration, **[Storage Account] sallamavdprofile.file.core.windows.net**, which needs **admin consent** (openid, profile, User.Read). Neither Owner (Azure RBAC) nor User Administrator (Entra) can grant it; it needs Cloud Application Administrator or Global Administrator, so the tenant admin granted it.

![Admin consent missing](images/03-admin-consent-missing.png)

![Admin consent granted](images/03-admin-consent-granted.png)

## 3c. FSLogix on the hosts

FSLogix is already installed in the Windows 11 multi-session image. It was configured on **both** hosts with **Run command**, then the hosts were restarted:

```powershell
# FSLogix profile container settings
$fsl = "HKLM:\SOFTWARE\FSLogix\Profiles"
New-Item -Path $fsl -Force | Out-Null
New-ItemProperty -Path $fsl -Name Enabled -Value 1 -PropertyType DWord -Force
New-ItemProperty -Path $fsl -Name VHDLocations -Value "\\sallamavdprofile.file.core.windows.net\profiles" -PropertyType MultiString -Force
New-ItemProperty -Path $fsl -Name VolumeType -Value "VHDX" -PropertyType String -Force
New-ItemProperty -Path $fsl -Name SizeInMBs -Value 30000 -PropertyType DWord -Force
New-ItemProperty -Path $fsl -Name IsDynamic -Value 1 -PropertyType DWord -Force
New-ItemProperty -Path $fsl -Name DeleteLocalProfileWhenVHDShouldApply -Value 1 -PropertyType DWord -Force
New-ItemProperty -Path $fsl -Name FlipFlopProfileDirectoryName -Value 1 -PropertyType DWord -Force

# Let the VM get Kerberos tickets from Microsoft Entra ID
$krb = "HKLM:\SYSTEM\CurrentControlSet\Control\Lsa\Kerberos\Parameters"
New-Item -Path $krb -Force | Out-Null
New-ItemProperty -Path $krb -Name CloudKerberosTicketRetrievalEnabled -Value 1 -PropertyType DWord -Force

# Load the Entra credential key from the user profile (needed with FSLogix + Entra Kerberos)
$aad = "HKLM:\SOFTWARE\Policies\Microsoft\AzureADAccount"
New-Item -Path $aad -Force | Out-Null
New-ItemProperty -Path $aad -Name LoadCredKeyFromProfile -Value 1 -PropertyType DWord -Force
```

| Setting | Why |
|---|---|
| `Enabled = 1` | Turn on profile containers |
| `VHDLocations` | The share that holds each user's VHDX |
| `VolumeType = VHDX`, `SizeInMBs = 30000`, `IsDynamic = 1` | Up to 30 GB per user, grows only as used |
| `DeleteLocalProfileWhenVHDShouldApply = 1` | Remove an old local profile so the container is used |
| `FlipFlopProfileDirectoryName = 1` | Folder named `username_SID`, easy to read |
| `CloudKerberosTicketRetrievalEnabled = 1` | The VM asks Entra ID for Kerberos tickets |
| `LoadCredKeyFromProfile = 1` | Required for Entra Kerberos with FSLogix |

![Registry output 1](images/03-fslogix-registry-1.png)

![Registry output 2](images/03-fslogix-registry-2.png)

![Registry output 3](images/03-fslogix-registry-3.png)

### Troubleshooting: the share stayed empty

Users signed in fine, but no profile folder appeared.

![Share empty](images/03-share-empty.png)

From inside a session the Kerberos ticket and the share both worked:

![Kerberos ticket for cifs/sallamavdprofile](images/03-klist-ticket.png)

![The user can open the share](images/03-dir-share.png)

The FSLogix log on the host (`C:\ProgramData\FSLogix\Logs\Profile`) showed why:

```
ErrorCode set to 1265 - Message: The system cannot contact a domain controller to service the authentication request.
No FSLogix user session info found for user S-1-12-1-... This is not a profile we should handle
```

That sign-in happened **before** admin consent was granted, so FSLogix could not get a ticket at sign-in and silently fell back to a local profile. Reconnecting does not help: FSLogix only acts when a **new** session starts. After signing the user out from the portal (Session hosts → Users → **Sign out**) and signing in again, the profile was created.

![Profile folder](images/03-profile-folder.png)

![Profile VHDX](images/03-profile-vhdx.png)

## 3d. Persistence across hosts

On `sallamavd-1`: a test file on the desktop and a new wallpaper. Then sign out, drain `sallamavd-1`, and sign in again.

![Before, on sallamavd-1](images/03-persistence-before.png)

The new session landed on `sallamavd-0`, with the same file and wallpaper:

![Session on sallamavd-0](images/03-persistence-host0-session.png)

![After, on sallamavd-0](images/03-persistence-after.png)

## 3e. Profile isolation

**First test failed:** Ahmed could list user1's folder and VHDX.

![Isolation failed](images/03-isolation-fail.png)

**Cause:** the root of a new share has default NTFS permissions that give **Authenticated Users** Modify and **BUILTIN\Users** Read on all subfolders, and every profile folder copied those permissions when it was created.

![Default root ACL](images/03-root-acl-default.png)

**Fix:** share → **Browse** → **Manage access** (portal, signed in with Entra, no storage key), following Microsoft's FSLogix guidance for the root folder:

| Entry | Before | After |
|---|---|---|
| Authenticated Users | Modify, this folder, subfolders and files | Modify, **this folder only** (can create their own folder) |
| BUILTIN\Users | Read, subfolders and files | **Removed** |
| CREATOR OWNER | Full control, subfolders and files | Unchanged: whoever creates a folder owns it |

![Editing Authenticated Users](images/03-root-acl-edit.png)

![Fixed root ACL](images/03-root-acl-fixed.png)

Existing folders keep the permissions they were created with:

![Old profile folder ACL](images/03-user-folder-acl-old.png)

The users were signed out, the two old profile folders were deleted, and FSLogix created new ones at the next sign-in. The new folder only lists the owner, SYSTEM and Administrators:

![New profile folder ACL](images/03-user-folder-acl-new.png)

**Second test passed.** Ahmed cannot list or even read the permissions of user1's folder, but can open his own:

![dir on user1's folder](images/03-isolation-dir.png)

![icacls: Access is denied](images/03-isolation-icacls.png)

![Own folder](images/03-own-folder.png)

| Command | Ahmed's folder | user1's folder |
|---|---|---|
| `dir` | Lists the folder | File Not Found (cannot list) |
| `icacls` | | Access is denied |

## Result

Profiles live in per-user VHDX files on Azure Files, opened with each user's own Entra identity. They follow users between hosts, and one user cannot open another's profile.
