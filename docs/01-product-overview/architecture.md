---
id: rs.01.architecture
title: Architecture and supported environments
part: 01-product-overview
edition: macos
status: accepted
acceptance: accepted
publish: true
doc_state: written
version: macOS 1.4.0
nav_order: 3
summary: How each edition is built and where it runs, with the requirements of Role Studio macOS.
---
# Architecture and supported environments

This page describes how each edition of Role Studio is built and where it runs, at the level an architect or a security officer needs to approve it. It does not describe internal implementation.

## Role Studio macOS

Role Studio macOS is a desktop application for one person on one Mac. Everything runs on that Mac:

- The application window shows Role Studio and nothing else. It is the user interface.
- A local service, started by the application when it opens and stopped when it quits, holds the analysis engine and the data. It listens only on the Mac's loopback address, so it cannot be reached from the network, and the window reaches it over an encrypted local connection reserved for that window.
- The data folder in the user's Library holds the projects in a local database, together with read-only copies of every imported file and the generated reports. It must be private to the user and must not be in a synchronised folder. Role Studio refuses to start when the folder's path contains the name of a known sync service, but it does not detect every synchronised folder, so keep it outside iCloud Drive, Google Drive and any other synchronisation service.

The user is signed in automatically as the local operator of the Mac. There is no server to install, no account to administer and no connection to the internet or to source systems. Data enters through files the user imports and leaves through reports and packages the user downloads or publishes.

| Requirement | Role Studio macOS 1.4.0 |
|---|---|
| Hardware | A Mac with Apple silicon |
| Operating system | macOS 11 Big Sur or later |
| Distribution | A disk image signed with an Apple Developer ID and notarised by Apple |
| Network | None required |
| Storage | The user's Library on the Mac's own storage, with room for the imported extracts and the reports |

Related pages: [Security and privacy on a Mac](../07-security-and-privacy/macos-security-and-privacy.md), [Install Role Studio on a Mac](../02-installation-and-deployment/macos-installation.md), [Compatibility](../10-release-documentation/compatibility.md).

