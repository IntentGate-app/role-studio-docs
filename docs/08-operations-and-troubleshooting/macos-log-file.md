---
id: rs.08.macos-log-file
title: Log file and support information on a Mac
part: 08-operations-and-troubleshooting
edition: macos
status: accepted
acceptance: accepted
publish: true
doc_state: written
version: 1.4.0
nav_order: 2
summary: Finding the log file, what it contains and what to send to your IAM team.
---
# Log file and support information on a Mac

Role Studio macOS keeps a log of what the application and its local service did: when it started, which version and runtime it used, which port it took, when the service stopped or was restarted and why. The log is the first thing your IAM team or IntentGate support will ask for when a problem is reported, because most start-up and service problems can be diagnosed from it without access to your Mac.

## Find the log

Choose Help › Show Log File. The Finder opens with the current log file selected. Log files are kept in the `logs` folder inside the Role Studio data folder, one file per day, named after the date in UTC, such as `rbw-2026-12-08.log`, so near midnight the date in the name can differ from your Mac's date. When a message box stops Role Studio, its last line usually names the log file.

The data folder itself opens with File › Open Data Folder. It is `~/Library/Application Support/RBAC Workbench`; the folder keeps the name of the earlier RBAC Workbench product so that upgrades find existing projects. File › Open Reports Folder opens a separate folder, `Documents/RBAC Workbench`. Reports you download from Role Studio are saved in your Downloads folder.

## Send it to support

1. Note the time at which the problem happened and what you were doing.
2. Choose Help › Show Log File.
3. Attach the selected file, and the file of the previous day if the problem started then, to your support request. Send it through your organisation's usual channel, or e-mail it to IntentGate support at support@intentgate.app.

The log does not contain passwords. It is still internal information about your computer, so send it only to the people handling your request.

It also helps to say which version you use; the About IG Role Studio window in the application menu shows it, together with the build number. If the problem concerns a particular project, name the project id but do not send the project data unless you are asked to and your organisation allows it. If a message box appeared, copy its exact text: [Start-up and service messages on a Mac](macos-start-up-messages.md) explains each message, and the exact text tells support which check failed.
