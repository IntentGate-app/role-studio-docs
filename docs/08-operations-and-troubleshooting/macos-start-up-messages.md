---
id: rs.08.macos-start-up-messages
title: Start-up and service messages on a Mac
part: 08-operations-and-troubleshooting
edition: macos
status: accepted
acceptance: accepted
publish: true
doc_state: written
version: 1.4.0
nav_order: 1
summary: Every message Role Studio shows when it cannot start or its local service stops, with what to do.
topics: error, cannot start, already running, port, synchronised folder
---
# Start-up and service messages on a Mac

Role Studio macOS checks a few conditions before it starts its local service, and it watches the service while you work. When something is wrong it shows a message box and, where the problem would put your data at risk, it stops rather than continuing. None of these messages means that saved work has been lost: your projects stay in the data folder on the Mac. Most messages that stop Role Studio end with the location of the log file. You can always reach the log with Help › Show Log File.

The messages are listed below with their title as it appears in the box, what causes them and what to do.

## The application does not start

| Message | Cause and what to do |
|---|---|
| "IntentGate Role Studio is already running" | Another copy of Role Studio, or an earlier RBAC Workbench version, is open and using the same data. Two copies working on one database could overwrite each other's changes, so the second copy does not start. Close the other copy with Stop Role Studio in its account menu, or quit it, and then open Role Studio again. If you only see one window, look in the Dock for a second application icon. |
| "IntentGate Role Studio cannot start", saying that your workbench data is marked as in use but by which copy cannot be determined | Role Studio found a lock file that it cannot attribute to a running copy, for example because it was only partly written when the Mac lost power. It leaves the file as it is rather than guessing. First make sure no other copy of Role Studio or RBAC Workbench is open. Then remove the file that the message names, which lies in the data folder, and open Role Studio again. |
| "IntentGate Role Studio cannot start", saying that the workbench keeps its database on this computer, not in a synchronised folder | The path of the data folder, which the message shows, contains the name of a known sync service: OneDrive, SharePoint, Dropbox, iCloud or CloudStorage. A database that is synchronised while in use can be damaged, so Role Studio refuses to use it. Ask IT to check why the Library folder of your user account is synchronised; the data folder must be on the Mac's own storage. Role Studio recognises a synchronised folder only by these names, so the absence of this message does not prove that the data folder is not synchronised. |
| "IntentGate Role Studio cannot start", saying that the data folder, and every folder above it, must belong to you and be private to you | The data folder or one of the folders above it is not a real folder, belongs to another user, can be changed by other users of the Mac or has access-control entries that give others access. If other users can only read the data folder, Role Studio removes that access itself and starts normally. Role Studio keeps workforce data, so it refuses to use a folder that is not private. Ask IT to restore the normal ownership and permissions of your user Library. Do not make the folder accessible to other users to work around the message. |
| "IntentGate Role Studio cannot start", saying that the application files are incomplete | Part of the application is missing, usually because a copy was interrupted. Remove the application from Applications and install it again from the disk image; your projects are kept. |
| "IntentGate Role Studio cannot start", saying that no free local port between 3210 and 3299 was found, or "IntentGate Role Studio could not start" with "No local port could be used" | Role Studio's local service listens only on the Mac's own loopback address and needs one free port in that range. Other applications occupy all of them. Close applications you do not need, or restart the Mac, and open Role Studio again. |
| "IntentGate Role Studio could not start", saying that the local service did not start, or that the previous session could not be cleared | Open Role Studio again. If the message comes back, send the log file to your IAM team. |

## While you work

| Message | Cause and what to do |
|---|---|
| "The workbench was restarted" | The local service stopped unexpectedly and Role Studio restarted it. Your saved work is kept; an action that was in progress may need to be repeated. |
| "IntentGate Role Studio keeps stopping" | The local service stopped more than three times within ten minutes, so Role Studio stops instead of restarting it again. Your saved work is kept. Send the log file to your IAM team before you try again, because the log records why the service stopped. |
| "IntentGate Role Studio stopped", saying that an unexpected error occurred | The application itself met an error it could not handle and closed in an orderly way. Open it again; if it happens again, send the log file. |
| "IntentGate Role Studio is not responding" | A long analysis is keeping the window busy. Choose Wait to let it finish, or Reload to reload the page; saved work is kept either way. |
| "No download is in progress" | You chose File › Cancel Download when nothing was being downloaded. A report that finished downloading is already saved in your Downloads folder and is not changed. |

[Log file and support information on a Mac](macos-log-file.md) explains what the log contains and how to send it.
