---
id: rs.03.import-your-first-data
title: Import your first HR and access data
part: 03-getting-started
edition: macos
status: accepted
acceptance: accepted
publish: true
doc_state: written
version: macOS 1.4.0
nav_order: 4
summary: The order in which to import extracts, how to check a file before importing it and what happens to rows that cannot be trusted.
---
# Import your first HR and access data

Role Studio works from extracts: CSV or Excel files exported from your HR system, your directories, your applications and SAP. It recognises the common kinds of extract, from job functions and workforce assignments to SAP role transactions, and detects which kind a file is from its column names. You do not need to rename columns to a fixed format, because Role Studio knows the usual column names of common sources and lets you map any others. [Import file formats](../05-integration-guide/import-file-formats.md) lists every kind with its required fields.

Imports are designed so that you can repeat them. Every file is preserved read-only with its SHA-256 checksum, so you can always prove which data a result was based on. A re-import of a corrected or newer extract merges by each record's natural key: changed rows are updated and nothing is duplicated.

On a Mac each file name, together with its worksheet, is one source. Importing the same file and worksheet again replaces only what that source delivered before: records it no longer contains are removed, including records whose rows are quarantined in it, and records from other files are kept. Give a corrected extract the same file name, or choose Replace on the worksheet screen to make one worksheet the complete content of its data type (see [Merge or replace](../04-user-manual/imports.md#merge-or-replace)). Use a separate project for trial imports with small files.

Rows that cannot be trusted, such as a row that lacks a required value, are kept in quarantine with the original row and the reason. Role Studio never corrects them silently; you fix them in the source and import again.

## A sensible order

Role Studio does not force an order, but results make sense sooner if the data that others refer to comes first. In a typical assessment of a manufacturing company that runs SAP and Microsoft Entra ID, an operator would import in this sequence:

1. HR reference data: job functions, job codes, organisation units, legal entities and locations.
2. HR workforce data: one row per worker, then the effective-dated job assignments.
3. Applications and directories, then their entitlement catalogues, such as Entra ID groups and application roles.
4. Accounts and the entitlements each account holds, such as group memberships.
5. SAP extracts, each with the SAP system id, such as `SAP-PRD`: the role catalogue, composite role links, user assignments and, where you have them, authorisation values, transactions and organisational levels.

With HR data alone you can already design roles and eligibility rules. With access data alone you can already run role mining. Reconciliation needs both.

## Check, then import

Imports are done on the Imports page, which you reach from the sidebar under Data or with File › Import Files (Command-I). Importing needs the Workbench operator access role.

In Role Studio macOS you import a workbook worksheet by worksheet:

1. Under File (Excel or CSV), choose the extract in the file dialog and choose Read worksheets. Role Studio lists every worksheet with its rows, the data type it suggests and a status: Ready, Check columns, Choose type or Skip.
2. Choose a worksheet. Confirm what it contains, and for each item Role Studio needs, the column that holds it. The first values of each column are shown next to it, so you can see whether the choice is right.
3. For an SAP extract, enter the SAP system, for example `SAP-PRD`. SAP files do not carry it themselves, and the same role name can exist in several SAP systems.
4. Choose Check all rows. Every row is checked with the import's own rules, and the result says how many rows can be imported and how many would be set aside for review, with the reasons.
5. Choose Import this worksheet. Import is offered only after a check without problems for the same choices.

Repeat this for each worksheet you need, and skip the others. The steps are described in detail on [Imports](../04-user-manual/imports.md).

## When a column has a different name

In Role Studio macOS you choose the right column for the item on the worksheet screen, for example "Personnel No." for the Person key. Your choice is remembered and suggested again for the next file with the same columns.

## Check what happened

The Import history table on the Imports page records every import with its time, the person who imported it, the category, the SAP system, the file and sheet, the row counts and the first characters of the file's checksum. After each import Role Studio checks the role design against the new data again; if eligibility values, job functions, entitlements or owners in the design no longer exist in the data, the link above the history table takes you to the design issues on Business roles.

Quarantined rows are listed on the [Data quality](../04-user-manual/data-quality.md) page with the rule that rejected them. Row-level problems are reported with a rule code. A required field without a value is quarantined under DQ-IMP-001, two rows with the same identifier but different values under DQ-IMP-002, and a value that is not a valid date, number or Y/N flag under DQ-IMP-003 or DQ-IMP-004. An exact duplicate row is collapsed into one and noted as a minor finding (DQ-IMP-005).

The Data quality page also shows each quarantined row as it was delivered.

Some problems stop a table from being imported at all, and then nothing from that table is written:

| Message | What to do |
|---|---|
| several schemas fit; choose the category explicitly | Choose the data type or category yourself and check again. On a Mac this message appears only for a file imported from the OneDrive-synchronised folder, where the data type is detected automatically. Import the file with Import a workbook instead. |
| no supported schema matched; map the columns (Source Mappings) or choose the category explicitly | Check the column names against [Import file formats](../05-integration-guide/import-file-formats.md), tell Role Studio which column holds each field, or choose the data type or category yourself. On a Mac this message appears only for a file imported from the OneDrive-synchronised folder, where the data type is detected automatically; Source Mappings is not a panel on the Mac. Import the file with Import a workbook instead. |
| required fields not mapped: … | Tell Role Studio which column holds each field named in the message, then check again. On a Mac this message appears only for a file imported from the OneDrive-synchronised folder. Import the file with Import a workbook instead and choose the column for each item; there, Check all rows names each missing item as "Choose the column that holds the" followed by the item. |
| SAP extracts do not carry the system id: specify the system (e.g. SAP-PRD) | Enter the SAP system id and import again. |

Use synthetic data until your organisation's security and privacy approvals for real workforce data are in place.
