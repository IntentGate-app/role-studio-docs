---
id: rs.02.macos-upgrade
title: Upgrade Role Studio on a Mac
part: 02-installation-and-deployment
edition: macos
status: accepted
acceptance: accepted
publish: true
doc_state: written
version: 1.4.0
nav_order: 2
summary: Replacing the application with a newer release while keeping all projects, and going back.
---
# Upgrade Role Studio on a Mac

Upgrading Role Studio on a Mac replaces the application and keeps your work. Projects live in the data folder, not in the application, and a new release opens the projects of the earlier ones unchanged, including projects created with earlier RBAC Workbench versions.

Plan the upgrade for a moment when no import or report generation is running, and allow a few minutes. You need the disk image of the new release with its `.sha256` file, a current backup of the data folder, and the same rights on the Mac as for installing the application in the Applications folder. Role Studio itself asks for no access role during an upgrade, because it is not running.

## Upgrade

1. Make a backup of the data folder as described in [Data folder and backup on a Mac](../06-administration/macos-data-folder-and-backup.md). The backup is your way back if anything goes wrong.
2. Quit Role Studio: choose Stop Role Studio in the account menu, or Quit IG Role Studio (Command-Q). Quitting stops the local service, and everything you did is already saved.
3. Obtain the new disk image and its `.sha256` file, and check the checksum as for a first installation (see [Install Role Studio on a Mac](macos-installation.md)).
4. Open the disk image and drag IntentGate Role Studio onto the Applications shortcut. When Finder asks, choose Replace.
5. Eject the disk image and open Role Studio.

Role Studio opens on My Work with your projects. To confirm the new version, choose About IG Role Studio in the application menu, or look at the version shown at the bottom of the sidebar. The upgrade has worked when the new version is shown there and the project switcher lists the same projects as before, with their data.

If the old copy is still running when you start the new one, Role Studio does not start and says that it is already running. Quit the other copy, then open Role Studio again. [Start-up and service messages on a Mac](../08-operations-and-troubleshooting/macos-start-up-messages.md) explains this and the other start-up messages.

## Going back to the earlier release

Going back to an earlier release is not part of the normal procedure. Clear it with IntentGate support (support@intentgate.app) before you do it. The dependable way back is to quit Role Studio, install the earlier release from its disk image, and restore the backup you made in step 1. Work you did after the upgrade is not in that backup.

Related pages: [Upgrade guidance](../10-release-documentation/upgrade-guidance.md), [Release notes](../10-release-documentation/macos-1-4-0-release-notes.md), [Data folder and backup on a Mac](../06-administration/macos-data-folder-and-backup.md).
