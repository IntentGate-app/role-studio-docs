---
id: rs.10.known-limitations
title: Known limitations
part: 10-release-documentation
edition: macos
status: accepted
acceptance: accepted
publish: true
doc_state: written
version: macOS 1.4.0
nav_order: 3
summary: What Role Studio macOS 1.4.0 does not do, or does only within limits, and what to do instead.
---
# Known limitations

This page lists what Role Studio macOS 1.4.0 does not do, or does only within limits, so that you can plan around it. Each item says what to do instead.

## Data and imports

XLSX imports are limited by a per-workbook memory budget (about 1.2 million unstyled cells; a 25,000-identity unstyled SAP export fits). Styled or dated exports fit fewer rows. For full-scale SAP extracts, use CSV.

A text file may have at most 3,000,000 data rows per sheet or file. When a limit is reached, the message names it. Split the extract or deliver it as CSV.

Dates in month-first order, such as `12/31/2025`, are read day first. They are either quarantined as unreadable or read as a different date. Deliver dates as `YYYY-MM-DD`, or convert month-first dates before importing.

An import merges by source: a source is a file name together with its worksheet. A re-import updates only what the same file and worksheet delivered before, so a corrected extract under a new file name does not remove the records of the old one, and records it delivers with different values are set aside for review. Give corrected extracts the same file name, or choose Replace on the worksheet screen to make one worksheet the complete content of its data type (see [Merge or replace](../04-user-manual/imports.md#merge-or-replace)).

Accounts are matched to people by person key, alias and recorded override. Matching by email address, user principal name or domain account name for selected applications cannot be configured on a Mac. Deliver such identifiers as aliases (see [Account correlation](../05-integration-guide/account-correlation.md)).

Role Studio macOS does not pseudonymise data on import. Leave names and other details that the work does not need out of the extracts.

## Governance and outputs

On a Mac, with a single local operator, approvals are not recorded. Gate decisions need a governance party resolved by the register and an approver other than the designer. Prepare the design on the Mac and have it approved by the responsible people.

No approved evidence system is integrated in this release. Recorded approval evidence stays pending when it is verified, so IGA packages are always drafts and production publication fails closed. Do not use a draft package to configure production access.

Advanced role mining is not part of this release.

## The Mac

Role Studio macOS runs on Macs with Apple silicon and macOS 11 or later. It is not offered for Intel-based Macs.

If your Downloads folder is on a volume formatted as exFAT or FAT (for example some USB sticks or SD cards), Role Studio saves an export there directly under its file name, because such a volume cannot complete the save in one step. While the file is being written, it is already visible in Downloads under its name before it is complete. The notice "Saved to Downloads" appears only when the file is complete and checked, and says that the file was visible while it was being written. Open or copy the file only after that notice. Keep your Downloads folder on your Mac's own disk (APFS or Mac OS Extended), which is the macOS default, to avoid this.

If OneDrive synchronises a folder on the Mac, the OneDrive target is listed first under Reports and publishing and is selected by default. Check the publication target before you publish, and choose This computer unless publishing to OneDrive has been agreed. The same folder is offered as an import source on the Imports page. The OneDrive page, which browses OneDrive and document libraries with a Microsoft 365 sign-in, is not available on a Mac.

There is no action that deletes a single project. Archive finished projects, and delete the whole data folder when the data must go (see [Data folder and backup on a Mac](../06-administration/macos-data-folder-and-backup.md)).

The data folder must stay on the Mac's own storage. When it starts, Role Studio refuses to use a data folder whose path contains OneDrive, SharePoint, Dropbox, iCloud or CloudStorage, in any letter case. This check reads only the folder's path, so it does not detect every synchronised folder: iCloud Drive's own folder, `~/Library/Mobile Documents`, is not recognised, for example, and neither is a folder that a sync service synchronises under another name. Keep the data folder outside iCloud Drive, Google Drive, OneDrive, Dropbox and any other synchronisation service, because a database that is synchronised while it is in use can be damaged.

If the database and the files in the data folder come from different moments, for example after only part of the data folder was restored, generating reports can fail with "Conflict - nothing was saved: this item already exists" although one report file was written. In that case the message is inaccurate. Quit Role Studio, restore the whole data folder from one backup and generate again (see [Common errors in the application](../08-operations-and-troubleshooting/common-errors.md)).

## Accessibility

At 200 percent zoom the page scrolls sideways, and all controls remain reachable with the keyboard. Choose a smaller zoom level with View › Zoom Out (Command-−) if you prefer to see the whole width of a page.

Some pages still show technical values, such as finding classes, in their original form.

[Menus and keyboard shortcuts on a Mac](../09-technical-reference/macos-menus-and-shortcuts.md) describes how Role Studio follows the accessibility settings of the Mac.

Related pages: [Release notes](macos-1-4-0-release-notes.md), [Compatibility](compatibility.md), [Algorithms and limitations](../09-technical-reference/algorithms-and-limitations.md).
