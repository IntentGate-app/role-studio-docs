---
id: rs.07.macos-security-and-privacy
title: Security and privacy on a Mac
part: 07-security-and-privacy
edition: macos
status: accepted
acceptance: accepted
publish: true
doc_state: written
version: 1.4.0
nav_order: 1
summary: What Role Studio protects on a Mac and what the Mac should have in place before real data is used.
---
# Security and privacy on a Mac

Role Studio macOS is built so that an organisation's workforce and access data stays on the Mac of the person doing the role engineering. This page describes the protections the application provides and what you should have in place on the Mac before you import real data. It does not replace your organisation's own security and privacy approval, which is required before real workforce data is used.

## What Role Studio does

The application is signed with an Apple Developer ID and notarised by Apple, so macOS can confirm that it comes from IntentGate and has not been changed. It runs with the macOS hardened runtime.

Role Studio has no server you connect to. It starts its own service on the Mac when you open it and stops it when you quit. That service listens only on the Mac's internal loopback address and is not reachable from the network. The window talks to it over an encrypted local connection that only this window can use, and the application signs you in automatically as the local operator of the Mac, so there are no passwords to manage. Links to websites open in your default browser, and the window shows nothing but Role Studio itself.

Only one copy of Role Studio can use the data folder at a time. Opening the application again brings the existing window to the front, and a second copy, such as an earlier RBAC Workbench version, does not start while the first one is running; [Start-up and service messages on a Mac](../08-operations-and-troubleshooting/macos-start-up-messages.md) explains the message it shows.

The automatic sign-in starts a session that ends after 30 minutes without activity, and in any case after 8 hours. An administrator can make both periods shorter, but not longer; see [Workspace configuration](../09-technical-reference/workspace-configuration.md). When the session has ended, the next page you open says "Your session has ended". To continue:

1. Quit Role Studio with Quit IG Role Studio (Command-Q).
2. Open Role Studio again. It signs you in automatically.

Your work is saved, so nothing is lost when a session ends.

Your data stays in a private folder in your user Library. Role Studio refuses to start if that folder is accessible to other users, or if its path contains the name of a known sync service (OneDrive, SharePoint, Dropbox, iCloud or CloudStorage). That second check reads only the path and does not detect every synchronised folder, so keep the data folder outside iCloud Drive, Google Drive and any other synchronisation service. Imported files are kept read-only with their checksums, and every change, decision, download and publication is recorded in an append-only, hash-chained audit trail.

Role Studio does not need an internet connection to work. Data leaves the Mac only when you take it out: when you download or publish a report or an IGA package, copy files, or send a log file to someone. A OneDrive-synchronised folder offered as a publication target is the one place where publishing copies data to a cloud service, which is why you should check the target before publishing (see [Reports and publishing](../04-user-manual/reports-and-publishing.md)). The same folder is offered as an import source on the Imports page; Role Studio reads files from it on the Mac and does not sign in to Microsoft 365.

## What you should have in place

Before you import real workforce data, check these points with your organisation's security and privacy officers:

- FileVault is on, so the data folder is encrypted at rest.
- The Mac locks the screen after a short idle time, and only you use the account in which Role Studio runs.
- macOS is up to date.
- iCloud Drive's Desktop and Documents Folders option is off, or reports are published elsewhere, because the reports folder is in Documents.
- Backups of the data folder are encrypted, or exclude the data folder.
- Extracts are kept in one dedicated folder that is not synchronised to a cloud service and is not shared with other applications.
- Only the data needed for the work is imported. Role Studio identifies people by a person key and does not need names.

Role Studio also reminds you on the Imports page that real data needs the approvals of your organisation.

## If you work for a client

If you process a client's data as a consultant or service provider, the client's instructions or your processing agreement with the client govern what you may do. That includes where the data may be stored, whether any part of it may be processed by other tools, including AI assistants, how long you keep it and how you return or delete it. [Data handling](data-handling.md) describes how the data moves through Role Studio, and [Data folder and backup on a Mac](../06-administration/macos-data-folder-and-backup.md) describes how to delete it at the end.

Related pages: [Security and compliance control mapping for Role Studio macOS 1.4.0](macos-control-mapping.md), [Data handling](data-handling.md), [Data folder and backup on a Mac](../06-administration/macos-data-folder-and-backup.md), [Install Role Studio on a Mac](../02-installation-and-deployment/macos-installation.md).
