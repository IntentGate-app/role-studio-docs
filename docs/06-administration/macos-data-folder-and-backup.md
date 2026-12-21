---
id: rs.06.macos-data-folder-and-backup
title: Data folder and backup on a Mac
part: 06-administration
edition: macos
status: accepted
acceptance: accepted
publish: true
doc_state: written
version: 1.4.0
nav_order: 2
summary: Where Role Studio keeps data on a Mac, how to back it up and restore it, and how to delete it.
---
# Data folder and backup on a Mac

Everything Role Studio stores on a Mac is in one folder: the projects with their imported files, design, decisions and audit trails, and the log files. Knowing where that folder is, and how to back it up, is part of running Role Studio responsibly, particularly once it holds an organisation's workforce data.

## Where your data is

| What | Where | How to open it |
|---|---|---|
| Data folder (projects, imported originals, results) | `~/Library/Application Support/RBAC Workbench` | File › Open Data Folder |
| Log files, one per day | `logs` inside the data folder, named `rbw-YYYY-MM-DD.log` | Help › Show Log File |
| Published reports | `~/Documents/RBAC Workbench`, in a folder per project | File › Open Reports Folder |
| Downloaded reports | Your Downloads folder | Finder |

The data folder keeps the name RBAC Workbench from the product's earlier versions, so that an upgrade keeps all work.

Role Studio protects the data folder when it starts. It must be a real folder owned by you and private to you. Role Studio refuses to start if another user owns it, if other users can write to it or have been given access to it, or if its path contains the name of a known sync service (OneDrive, SharePoint, Dropbox, iCloud or CloudStorage), because a database that is synchronised while it is in use can be damaged. That check reads only the path, so it does not detect every synchronised folder. The start-up message names the exact problem. [Start-up and service messages on a Mac](../08-operations-and-troubleshooting/macos-start-up-messages.md) explains each message and what to do.

The data folder must stay on the Mac. Do not move it into iCloud Drive, Google Drive, OneDrive, Dropbox or any other synchronised folder, and do not change its permissions.

## Keeping the data consistent

The projects are kept in a database in the data folder. Role Studio saves each change as a whole: a change that is interrupted, for example because the Mac shuts down, is not saved halfway. An upgrade keeps every project with its data and history. To keep the database consistent, do not edit, add or remove files in the data folder yourself, and copy it only while Role Studio is not running, as described below. If the data folder has been damaged, for example by a copy taken while Role Studio was running or by a synchronisation service, quit Role Studio and restore your most recent backup. Always restore the whole folder from one backup: when the database and the files beside it come from different moments, generating reports can fail with "Conflict - nothing was saved: this item already exists" even though one report file was written.

## Back up and restore

Back up the data folder before every upgrade, and regularly while a project holds work you cannot recreate. Backing up and restoring are done in Finder while Role Studio is not running, so they need no access role in Role Studio. You need to be signed in to the Mac as the user whose data folder it is, and a backup destination that is encrypted.

1. Quit Role Studio: choose Stop Role Studio in the account menu, or Quit IG Role Studio. Copy the folder only while Role Studio is not running, because a copy taken while the database is being written can be incomplete.
2. Choose File › Open Data Folder before you quit, or go to the folder in Finder with Go › Go to Folder.
3. Copy the whole RBAC Workbench folder to the backup destination.

The backup is complete when the destination holds a copy of the whole RBAC Workbench folder, including its `logs` folder, taken after Role Studio was quit.

To restore, quit Role Studio, replace the RBAC Workbench folder in `~/Library/Application Support` with the backup copy, and open Role Studio. The restore has worked when Role Studio starts without a message and the project switcher lists the projects of the backup, in the state they had when the backup was made. The restored folder must again be a real folder that belongs to you and is private to you. If it is not, for example because the copy came from a disk that does not keep owners and permissions, Role Studio does not start and its message names the problem.

Restoring needs nothing besides the folder. Role Studio keeps no password or key in the macOS Keychain, and everything it needs to open your projects is inside the data folder, including the browser profile of its window.

Time Machine can serve as the backup if its backup disk is encrypted, which Time Machine offers when you choose the disk. For a backup you rely on, for example before an upgrade, quit Role Studio first and then choose Back Up Now in the Time Machine menu, so that the copy is not taken while the database is being written. To restore from Time Machine, quit Role Studio and restore the whole RBAC Workbench folder, not single files inside it. A Time Machine disk that is not encrypted must exclude the data folder, `~/Documents/RBAC Workbench` and the folder with the extracts.

Treat a backup with the same care as the data folder itself. Use an encrypted destination, such as an encrypted external disk or an encrypted Time Machine backup, and never a folder that is synchronised to a cloud service unless the data's owner has agreed to that storage. [Security and privacy on a Mac](../07-security-and-privacy/macos-security-and-privacy.md) describes what your Mac should have in place.

## Remove data at the end of an engagement

Role Studio has no action that deletes a single project. Projects can be archived, which makes them read-only. When an engagement ends and its data must be deleted or returned, export what you need to hand over, quit Role Studio, and delete the RBAC Workbench data folder, the project's folder under `~/Documents/RBAC Workbench`, the reports in Downloads and any backup copies. Role Studio creates a new, empty data folder the next time it starts.

Related pages: [Install Role Studio on a Mac](../02-installation-and-deployment/macos-installation.md), [Upgrade Role Studio on a Mac](../02-installation-and-deployment/macos-upgrade.md), [Log file on a Mac](../08-operations-and-troubleshooting/macos-log-file.md), [Data handling](../07-security-and-privacy/data-handling.md).
