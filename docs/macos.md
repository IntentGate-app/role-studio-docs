---
id: rs.macos
title: Role Studio macOS
part: hub
edition: macos
status: accepted
acceptance: accepted
publish: true
doc_state: written
version: 1.4.0
nav_order: 2
summary: Start page for the macOS desktop edition, with the pages in reading order.
---
# Role Studio macOS

Role Studio macOS is the desktop edition. It opens in its own window, signs you in automatically as the local operator of the Mac and keeps all of your work on that computer. Nothing is sent to a server, and the application has no network service that other computers can reach.

The desktop edition has no sign-in of its own: there is no Microsoft Entra ID, no single sign-on and no password. The person using the Mac account is signed in automatically as the local operator. Where Role Studio uses OneDrive, it only reads and writes the folder that OneDrive synchronises on the Mac, and it never signs in to Microsoft 365.

For a pilot or a first engagement, begin with [Start here](start-here-macos.md), which takes you from installation to the deliverables, backup and troubleshooting. [Documentation contents](contents-macos.md) lists every page with its stable page id.

The pages below follow the order in which most people use the product. The first group gets you running; the second explains everyday work; the third is for reference when something does not behave as you expect.

| Stage | Pages |
|---|---|
| Decide whether it fits your work | [Who Role Studio is for and which edition to choose](01-product-overview/audiences-and-edition-choice.md), [Practical use cases for IAM consultants](01-product-overview/consultant-use-cases.md) |
| Install and start | [Install Role Studio on a Mac](02-installation-and-deployment/macos-installation.md), [First start on a Mac](03-getting-started/first-start-macos.md), [Version compatibility](10-release-documentation/compatibility.md) |
| Learn with fictional data | [Try Role Studio with demonstration data](03-getting-started/demonstration-data.md), [Understand the dashboard](03-getting-started/understanding-the-dashboard.md) |
| Work with your own data | [Create a project](03-getting-started/create-a-project.md), [Import your first HR and access data](03-getting-started/import-your-first-data.md), [Run your first role analysis](03-getting-started/first-role-analysis.md) |
| Prepare extracts | [Import file formats](05-integration-guide/import-file-formats.md), [HR extracts](05-integration-guide/hr-extracts.md), [SAP role extracts](05-integration-guide/sap-role-extracts.md) |
| Reference | [Navigation map](09-technical-reference/navigation-map.md), [Menus and keyboard shortcuts on a Mac](09-technical-reference/macos-menus-and-shortcuts.md) |
| When something goes wrong | [Start-up and service messages on a Mac](08-operations-and-troubleshooting/macos-start-up-messages.md), [Log file and support information on a Mac](08-operations-and-troubleshooting/macos-log-file.md) |

There is one user, the local operator, who does the role engineering. That user can turn a mining candidate into a local design role but cannot record gate decisions. Gate decisions are recorded by the governance parties the register makes accountable, with verifiable evidence, and validation and approval are never recorded by the role's designer. The OneDrive page, which browses OneDrive and document libraries with a Microsoft 365 sign-in, is not offered in the desktop edition. If OneDrive synchronises a folder on the Mac, Role Studio uses that folder as an ordinary folder on the Mac: the Imports page offers it as an import source, and Reports and publishing lists it first as a publication target and selects it. Anything published there is copied to Microsoft's cloud by OneDrive, so check the target before you publish (see [Reports and publishing](04-user-manual/reports-and-publishing.md)).
