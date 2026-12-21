---
id: rs.10.macos-1-4-0-release-notes
title: Role Studio macOS 1.4.0 release notes
part: 10-release-documentation
edition: macos
status: accepted
acceptance: accepted
publish: true
doc_state: written
version: 1.4.0
nav_order: 1
summary: What is new in Role Studio macOS 1.4.0 and its known limitations.
---
# Role Studio macOS 1.4.0 release notes

Role Studio macOS 1.4.0 is the first release under the name IntentGate Role Studio. It brings the role engineering workbench of the earlier RBAC Workbench versions to the Mac as a native, signed and notarised application, with the same analysis engine and the same data.

| | |
|---|---|
| Product | IntentGate Role Studio for macOS |
| Version | 1.4.0 (build 1400020; signed with an Apple Developer ID and notarised by Apple; formal acceptance in progress) |
| Status | In acceptance |
| Requirements | A Mac with Apple silicon, macOS 11 Big Sur or later |
| Distribution | Disk image signed with an Apple Developer ID and notarised by Apple, with a SHA-256 checksum file |

## What is new for Mac users

Role Studio now opens in its own window with a Mac sidebar, toolbar and menus. The Go menu opens the main pages with Command-1 to Command-7, Settings (Command-comma) and Switch Project (Shift-Command-P) open Project & members, Edit › Find (Command-F) searches the current page, and Control-Command-S hides the sidebar. Opening the application a second time brings the existing window to the front. The application follows the Mac's Light or Dark appearance and respects Reduce Motion and Increase Contrast. It is signed and notarised, so macOS confirms where it comes from.

The work starts on My Work, which lists what is waiting for you, and Notifications shows what has changed in the project. Role Studio macOS uses plain-language wording instead of specification codes. Business roles, Access profiles, Technical roles, Access findings and the role mining candidates are shown in tables that you can sort, filter and navigate with the keyboard, with a column chooser and a side panel for the selected row.

Role mining has tabs for candidates, outliers, sensitive access and limitations, and the candidate panel explains each measure. On a Mac, the local operator can turn a candidate into a draft business role for further design; the draft still goes through the approval gates. Each role shows its approval path, its readiness checks and, when publication is blocked, the reason.

Imports read a workbook worksheet by worksheet. Role Studio lists every worksheet with the data type it suggests, shows for each item it needs the column it would use and that column's first values, and lets you choose another column or another data type. Check all rows checks every row with the import's own rules before anything is imported, and the import is offered only after a check without problems. Your column choices are remembered for the next file with the same columns. See [Imports](../04-user-manual/imports.md).

On Project & members, the as-of date of a new project is filled in with today's date and can be picked from a calendar. Data quality names the area, the record, the problem and who corrects it in business terms, with the rule code as a reference, and shows the original quarantined rows on request. Role mining names each candidate's anchor in business terms, for example "Job function" followed by its code.

A download never replaces an existing file in your Downloads folder, and File › Cancel Download stops a download that is running.

Projects created with earlier RBAC Workbench versions open unchanged, because Role Studio keeps the data folder `~/Library/Application Support/RBAC Workbench`.

## What is new in build 1400020

Imports merge by default. Importing a file again updates only what that file delivered before and keeps what other files delivered; a record that two files deliver differently is kept as it was and listed on Data quality. To make one worksheet the complete content of its data type, choose Replace on the worksheet screen, read the list of earlier imports it replaces and confirm it. See [Merge or replace](../04-user-manual/imports.md#merge-or-replace).

HR extracts import with less preparation. Role Studio recognises more HR, Dutch, German and SAP column names, keeps the suggested columns when you choose another data type, and reads an organisation hierarchy delivered with one column per level. An assignment without its own job code or organisation unit takes them from its position. A job-code worksheet that names job functions without codes gives derived job function codes beginning `DERIVED-JF-`. Data quality, the Eligibility matrix and the Excel reports show whether a record came from a source file or was derived by Role Studio. Excel error cells, formulas without a saved result, date-formatted identifiers, a title row above the column names and a file without a readable worksheet are now reported in plain words. A project setting on Project & members recognises an organisation unit that names itself as its parent as the valid root.

Role mining can also work top-down from HR structure alone. Choose the Mining method on the Role mining page: HR-driven mining proposes eligibility criteria per job function, cluster of job codes and organisation subtree, for people or, without named employees, for positions. Every such candidate is labelled "HR-only proposal: eligibility criteria only, not validated access", and a role promoted from it is blocked from production, assignments and export until validated access is designed. See [Role mining](../04-user-manual/role-mining.md#top-down-hr-driven-mining).

## Known limitations

- XLSX imports are limited by a per-workbook memory budget (about 1.2 million unstyled cells; a 25,000-identity unstyled SAP export fits). Styled or dated exports fit fewer rows. For full-scale SAP extracts, use CSV.
- **Downloads to exFAT or FAT volumes.** If your Downloads folder is on a volume formatted as exFAT or FAT (for example some USB sticks or SD cards), Role Studio saves an export there directly under its file name, so the file is visible before it is complete. Open or copy it only after the notice "Saved to Downloads", which then says that the file was visible while it was being written. Keep your Downloads folder on your Mac's own disk (APFS or Mac OS Extended), which is the macOS default; downloads there are not affected.
- At 200 percent zoom, all controls remain reachable with the keyboard, and the page scrolls sideways.
- Some pages still show technical values, such as finding classes, in their original form.
- Approvals are not recorded on a Mac with a single local operator, and IGA packages remain drafts while no approved evidence system is integrated.

[Known limitations](known-limitations.md) lists all limitations of this release with what to do instead.

## Install or upgrade

New users follow [Install Role Studio on a Mac](../02-installation-and-deployment/macos-installation.md). Users of an earlier version follow [Upgrade Role Studio on a Mac](../02-installation-and-deployment/macos-upgrade.md) and make a backup of the data folder first.

Related pages: [Compatibility](compatibility.md), [Known limitations](known-limitations.md), [What Role Studio is](../01-product-overview/what-is-role-studio.md).
