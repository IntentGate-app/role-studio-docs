---
id: rs.07.data-handling
title: Data handling and synthetic data
part: 07-security-and-privacy
edition: macos
status: accepted
acceptance: accepted
publish: true
doc_state: written
version: macOS 1.4.0
nav_order: 2
summary: How workforce and access data moves through Role Studio, what leaves it, and how it is removed.
---
# Data handling and synthetic data

This page follows workforce and access data through Role Studio: what is stored when you import it, what Role Studio derives from it, what leaves Role Studio and in which form, and how the data is removed at the end. Use it together with your organisation's own data protection assessment, and with your client's instructions if you process a client's data.

## What comes in

Role Studio works on extracts that you import yourself: HR data (people, their employment and organisation), directory and application data (accounts, groups and entitlements), and SAP role data. It does not connect to the source systems in Role Studio macOS. On a Mac you choose the files in the file dialog or, if OneDrive synchronises a folder on the Mac, from that folder on the Imports page. The categories and their fields are listed in [Import file formats](../05-integration-guide/import-file-formats.md).

Role Studio needs few personal details. People are identified by a person key, such as a personnel number. Names are not needed for any analysis and no HR category has a name field, so leave names out of the extracts. Import only the categories and columns the work needs. Special categories of personal data, such as health or trade union membership, have no place in any extract.

When you import a file, Role Studio keeps a read-only copy of the original with its SHA-256 checksum, so that every result can be traced to the exact data it was based on. Rows that fail a check are kept in quarantine with the reason. The imported data stays in the project until it is replaced by a newer import of the same category or the data folder is deleted.

The quarantine keeps the original row as it was delivered.

## What Role Studio derives

From the imported data Role Studio derives the role design work: role mining candidates and outliers, access findings, segregation of duties conflicts, eligibility and lifecycle simulations, and readiness checks. These results contain person keys, because they are about who holds which access. The audit trail records who did what, when, including every download and publication. It is append-only and cannot be edited.

## What goes out

Data leaves Role Studio only when someone takes it out:

| Output | Contains | Where it goes |
|---|---|---|
| Excel reports | Depending on the report, person keys with their access, findings and HR issues, or aggregates only | Your Downloads folder, or a publication target |
| Owner review packages | The roles, access and people within one owner's scope | As above, addressed to that owner |
| IGA package | Role definitions, eligibility rules, profiles, entitlements and SoD rules, no person-level data | As above |
| Log files | Technical events, which can include identifiers from your data | The `logs` folder; shared only when you send a log file to someone |

On a Mac the publication targets are a folder on the Mac and, if OneDrive synchronises a folder on the Mac, a OneDrive folder. Publishing to OneDrive copies the reports to Microsoft's cloud. Choose the target deliberately (see [Reports and publishing](../04-user-manual/reports-and-publishing.md)).

Never paste extracts, reports or log contents into an AI assistant or another online service unless the data's owner has authorised it. Check a log file for client identifiers before you send it to anyone.

At the end of an engagement, remember that Role Studio has no action that deletes one project's data. Archive a finished project to make it read-only. When the data must be deleted or returned, hand over the reports and packages that are needed, then delete the data folder as described in [Data folder and backup on a Mac](../06-administration/macos-data-folder-and-backup.md), together with the published reports, downloads, extracts and backup copies. Record what you deleted and when, if your agreement requires it.

Related pages: [Security and privacy on a Mac](macos-security-and-privacy.md), [Data folder and backup on a Mac](../06-administration/macos-data-folder-and-backup.md), [Import file formats](../05-integration-guide/import-file-formats.md).
