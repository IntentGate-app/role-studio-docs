---
id: rs.02.macos-installation
title: Install Role Studio on a Mac
part: 02-installation-and-deployment
edition: macos
status: accepted
acceptance: accepted
publish: true
doc_state: written
version: 1.4.0
nav_order: 1
summary: System requirements, installing from the disk image, the first start and removing the app.
topics: install, dmg, requirements
---
# Install Role Studio on a Mac

Role Studio macOS is delivered as a disk image that contains the application. Installing it takes a minute and needs no administrator rights beyond what your Mac normally asks for when you copy an application into the Applications folder.

## Before you install

You need a Mac with Apple silicon running macOS 11 Big Sur or later. The release is built for Apple silicon only; it is not offered for Intel-based Macs.

Role Studio keeps its database on the Mac's internal storage, in your user Library. A database that is synchronised while it is in use can be damaged, so Role Studio refuses to start if the path of that folder contains the name of a known sync service: OneDrive, SharePoint, Dropbox, iCloud or CloudStorage. The check reads only the path and does not detect every synchronised folder. Keep the data folder outside iCloud Drive, Google Drive and any other synchronisation service. On a standard Mac this needs no action. If your organisation redirects the Library or uses folder synchronisation policies, ask IT to confirm that the folder described in [Data folder and backup on a Mac](../06-administration/macos-data-folder-and-backup.md) stays local.

Real workforce data may only be used in Role Studio once your organisation's security and privacy approvals are in place. Until then, use the [demonstration data](../03-getting-started/demonstration-data.md).

## Install the application

The release consists of a disk image named `IntentGate-Role-Studio-<version>-macos-arm64.dmg` and a checksum file with the same name ending in `.sha256`. IntentGate provides both files to licensed customers.

1. Optionally, check that the download is complete and unchanged. Open Terminal, go to the folder that holds both files and run `shasum -a 256 IntentGate-Role-Studio-<version>-macos-arm64.dmg`. The value printed must equal the value in the `.sha256` file.
2. Double-click the disk image. A window opens showing IntentGate Role Studio and a shortcut to the Applications folder.
3. Drag IntentGate Role Studio onto the Applications shortcut.
4. Eject the disk image, for example by dragging it to the Bin in the Dock.

The application is signed with an Apple Developer ID and notarised by Apple, so macOS opens it without a warning about an unidentified developer. If your Mac nevertheless shows such a warning, do not override it: the copy may not be the released one. Download it again and compare the checksum.

## Start it for the first time

Open IntentGate Role Studio from Applications, Launchpad, Spotlight or the Dock. A loading screen appears while the application starts its local service, and then the main window opens on My Work. You are signed in automatically as the local operator of the Mac; the account menu at the top right shows "Local operator". [First start on a Mac](../03-getting-started/first-start-macos.md) explains the window and what to do next.

In the menu bar the application is called IG Role Studio. To check which version is installed, choose IG Role Studio › About IG Role Studio. The panel names IntentGate Role Studio and the Desktop edition, and shows the version with its build number.

Opening the application a second time brings the existing window to the front instead of starting another copy. If an earlier RBAC Workbench version is still running on the same data, Role Studio does not start and asks you to stop the other copy first; see [Start-up and service messages on a Mac](../08-operations-and-troubleshooting/macos-start-up-messages.md).

## Remove the application

Quit Role Studio with Quit IG Role Studio (Command-Q), then move the application from Applications to the Bin. Your projects are not removed, because they live in the data folder rather than in the application. Installing Role Studio again later opens them unchanged. To remove your projects as well, delete the data folder after you have made any backup you need; [Data folder and backup on a Mac](../06-administration/macos-data-folder-and-backup.md) gives its location.
