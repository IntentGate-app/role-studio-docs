---
id: rs.04.imports
title: Imports
part: 04-user-manual
edition: macos
status: accepted
acceptance: accepted
publish: true
doc_state: written
version: macOS 1.4.0
nav_order: 16
summary: Bringing HR, access and SAP extracts into a project, and what a re-import changes.
---
# Imports

Imports is where data enters a project. You bring in HR extracts, directory and application extracts, and SAP role extracts as CSV or Excel files. Role Studio recognises what each file contains, checks every row, and keeps the original file as evidence. Every analysis in Role Studio works on what has been imported here, so this is usually the first page you use in a new project and the page you return to whenever a source system delivers a newer extract.

Open it from the sidebar under Data, with Command-6, from Go › Imports, or with File › Import Files (Command-I). The page needs the Workbench operator access role. On a Mac the local operator holds it.

## Before you start

Open the project you want to fill: each project keeps its own data, and an import goes into the project that is open. Prepare complete extracts as CSV or Excel files with one header row in which each column name appears once and no title row above it; [Import file formats](../05-integration-guide/import-file-formats.md) describes what each extract must contain. Use real workforce data only once your organisation's security and privacy approvals are in place.

On a Mac, [Prepare HR and access data for a Mac project](../05-integration-guide/macos-data-preparation.md) takes you through the preparation step by step.

## Import a workbook, worksheet by worksheet

In Role Studio macOS the Imports page opens with Import a workbook. You choose one file, see every worksheet in it, confirm what each worksheet contains and which column holds each item, let Role Studio check every row, and then import the worksheets you want. Nothing is imported until you choose Import.

Screenshot pending update: there is no screenshot of this screen yet. On a Mac the page shows, from top to bottom:

1. The heading Imports and source mappings, with a short introduction.
2. The panel Import a workbook, with the line "Step 1: choose a file. Step 2: check what each worksheet contains and which column holds each item. Step 3: import. Nothing is imported until you choose Import.", the field File (Excel or CSV) and the button Read worksheets.
3. After Read worksheets, two columns inside that panel. On the left, "Worksheets in" followed by the file name and the number of worksheets, then one line per worksheet: its name, its number of rows and the suggested data type, with the status label on the right. Under the list: "Every worksheet is listed. Choose one to check it." On the right, for the chosen worksheet: What does the worksheet "name" contain?, the data type list, an SAP system field for SAP data types, a short description of the data type, and a table with the columns Role Studio needs, Column in your worksheet and First values, with a label at the end of each row: OK, Required, Optional or Used twice. Under the table is the Import mode list, with Merge with earlier imports (default) selected, then the buttons Check all rows, Import this worksheet and Skip this worksheet, and a line that begins "Import is available after a check without problems."
4. Import from OneDrive / document library, only when OneDrive synchronises a folder on the Mac.
5. Side by side, Remembered column choices and Design Workbook (offline review and bulk edit).
6. Import history (provenance), and at the bottom Data types Role Studio can import.

Check two things before you import: every required item has a column with the label OK, and no column is marked Used twice.

1. Under File (Excel or CSV), choose a file. The file dialog offers `.csv`, `.txt`, `.xlsx` and `.xlsm` files. Choose Read worksheets.
2. The worksheet list, headed with the name of your file, shows every worksheet with its number of rows, the data type Role Studio suggests, and a status:
   - **Ready**: Role Studio recognised the data type and found every required column.
   - **Check columns**: a data type is suggested, or none was found, and you need to confirm it and the columns. The line under the name says how many required columns were found, for example "3 of 4 required columns found".
   - **Choose type**: the worksheet fits two data types almost equally well. Choose the right one.
   - **Skip**: the worksheet has no data table, for example a cover sheet with instructions.
3. Choose a worksheet in the list. Under What does the worksheet contain?, the data type is preselected when Role Studio suggests one. The list starts with the group Suggested, followed by All data types. A short description of the chosen type appears under the list.
4. The table shows, for each item Role Studio needs, the column in your worksheet and the first values from that column. Required items are marked with an asterisk. Suggested columns are preselected and marked "suggested". Change a column in its drop-down list when the suggestion is wrong, or choose "Not in this file" for an optional item your file does not have. A column chosen for two items is marked "Used twice".
5. For an SAP extract, enter the SAP system the extract comes from, for example `SAP-PRD`. Use the same name every time you import from the same system.
6. Choose Check all rows. Role Studio checks every row of the worksheet with the same rules as the import, not only the first rows on screen. If something must be fixed first, a box lists it, for example "Choose the column that holds the Job function code." Otherwise the result reads, for example, "Checked all 1,200 rows: 1,199 can be imported, 1 would be set aside for review", followed by the reasons. If none of the rows can be imported, the box reads "None of the N rows can be imported. Correct them in the file and check again." with the most frequent reasons, and if the worksheet has a header row but no data rows, it reads "This worksheet has no data rows to import." In both cases Import this worksheet stays unavailable.
7. Under Import mode, keep Merge with earlier imports (default) unless you want this worksheet to replace everything imported earlier for its data type (see [Merge or replace](#merge-or-replace) below). To replace, choose Replace earlier imports of this data type: a box names the data type (and the SAP system) and, after Check all rows, lists every earlier import that would be replaced, with its file, worksheet, date and number of rows. Tick "I confirm: replace ... with this worksheet" to confirm. Changing the mode, or any choice that needs a new check, clears the confirmation.
8. Choose Import this worksheet. The button is available only after a check without problems, for exactly the choices you checked, and with Replace only after you confirm; if you change the data type, a column or the SAP system, check again. The result reads, for example, "Imported "Job codes" (merge): 1200 rows read, 1199 accepted, 1 set aside for review (Data quality); 1199 added, 0 updated, 0 removed." The worksheet's status changes to Imported.
9. Choose the next worksheet, or Skip this worksheet for one you do not want to import.

Rows set aside for review are kept with their reason on [Data quality](data-quality.md). Correct them in the source and import again.

Your confirmed column choices are remembered. They are suggested again for the next file with the same columns, and you can change them on each import. The panel Remembered column choices, lower on the page, lists them by data type in business terms.

## Import

Rows that cannot be trusted are quarantined, not corrected. A row with an empty required field, an unreadable date or a key that appears twice with different values is kept with its reason and shown on [Data quality](data-quality.md). Correct the source and import again.

### Merge or replace

Every import merges unless you explicitly choose to replace.

- **Merge (the default, on every import path).** Each file, and each worksheet of a workbook, is one source. A re-import of the same file and worksheet replaces only what that source delivered before: changed records are updated, records no longer in it are removed, and nothing is duplicated. Records that other files delivered for the same data type are kept. A record that two sources deliver identically is kept once (DQ-IMP-012, Minor). A record that another source already delivered with different values is not imported; the existing record is kept and both sources are named on [Data quality](data-quality.md) (DQ-IMP-013, Blocker). Nothing of such a row is stored. When a source no longer delivers a record and another source exists for the data type, the record is named on Data quality (DQ-IMP-014, Minor); re-import the other source if it also delivers that record.
- **Replace (worksheet screen only, explicit and confirmed).** The worksheet becomes the complete content of its data type, and for SAP extracts of that SAP system: every record of the earlier imports listed in the confirmation box is removed unless the worksheet delivers it again. Other data types, and the same data type for another SAP system, are not touched. Role Studio refuses a replacement that is not confirmed, has no scope, or whose scope changed after you checked (for example because another import ran); nothing is imported or replaced then, and you check again.

Rows that are quarantined in the new file count as missing for their own source, so their earlier records from that source are removed as well. Every step is recorded in the import history and the audit trail. The audit record of each import names who imported, when, the mode, the data type and system, the earlier imports it superseded and the counts added, updated, unchanged and removed.

Suppose the monthly workers extract from the HR system contains three new joiners, four people whose job changed and two fewer leavers than last month's file. Imported over the previous file, the result line reads +3 ~4 for the joiners and movers and -2 for the leavers, and everyone else is counted as unchanged.

## Import from a OneDrive-synchronised folder

If OneDrive synchronises a folder on your Mac, the Imports page shows a second panel, Import from OneDrive / document library, below the import form. Role Studio reads the files from that folder on the Mac; it does not sign in to Microsoft 365. Without OneDrive on the Mac the panel is not shown.

1. Under Source, the OneDrive folder is listed by its folder name, for example "OneDrive (OneDrive-Contoso)".
2. Under Folder, enter a folder inside your OneDrive folder, for example `RBAC Workbench/inputs`, and choose Open. The panel lists the subfolders and the `.csv`, `.txt`, `.tsv`, `.xlsx` and `.xlsm` files in it, with their size and modification time. Choose a subfolder to open it, or (up) to go back.
3. For an SAP extract, enter the SAP system id next to the file, for example `SAP-PRD`.
4. Choose Import next to the file. There is no Inspect step and the category is always detected automatically. The result line gives, for each table, the category and the accepted and quarantined row counts.

The file goes through the same import as the form above: its SHA-256 is recorded in the audit trail and the original is kept read-only. Every import here merges, as with the form: a re-import of the same file updates what that file delivered before, removes the records it no longer contains and keeps the records of other files. Replace is offered only on the worksheet screen. Import a file here only when you know what it contains; to check a file first, open it with Read worksheets and Check all rows in the import form above.

## Map columns that Role Studio does not recognise

In Role Studio macOS you choose the column for each item on the worksheet screen (see above). Remembered column choices lists the choices you confirmed, by data type and item in business terms; they are suggested again for the next file with the same columns.

## Import history and supported schemas

The import history lists every import with the time, who imported it, the category, the SAP system, the file and sheet, the row counts, the first characters of the file's SHA-256 checksum, and whether the batch is still active. After an import, references in the role design are checked again. If roles or profiles now refer to entitlements, accounts or SAP roles that are no longer present, the link above the history takes you to the design issues on [Business roles](business-roles.md).

Data types Role Studio can import, at the bottom of the page, lists the 27 data types with what each contains, in business terms. The import history names the data type in the same terms.

The Design Workbook panel on this page is described in [Design Workbook](design-workbook.md).

## Check it worked

On a Mac, the result line names the mode and the record counts, for example "Imported "Job codes" (merge): 1200 rows read, 1199 accepted, 1 set aside for review (Data quality); 1199 added, 0 updated, 0 removed." After a replacement it reads "(replace)" and "replaced" instead of "removed". When you import the same worksheet a second time without changes, it reports 0 added, 0 updated and 0 removed. A record that another file delivered differently is on Data quality with rule DQ-IMP-013 and is not imported.

After an import, check where it is recorded. In the Import history, a new row gives the file, the worksheet, and the rows read, accepted and quarantined, which match the result message; on a Mac the worksheet's status in the list also reads Imported. On the [Dashboard](dashboard.md), the Data strip counts the new identities, entitlements or account assignments. The [audit trail](audit-trail.md) records the import with an action that starts with `data.`, and the file name as its object. Rows set aside for review are on [Data quality](data-quality.md).

## If something goes wrong

| Message | Meaning and what to do |
|---|---|
| "Choose a CSV or XLSX file." or "Choose a CSV or Excel file." | No file was selected. Choose a file and try again |
| "This worksheet has no data rows to import." (macOS) | The worksheet has a header row but no data rows. Nothing can be imported from it. Choose another worksheet, or Skip this worksheet |
| "None of the N rows can be imported. Correct them in the file and check again." (macOS) | Every row would be set aside for review, so the worksheet is not imported. The box lists the most frequent reasons. Correct the rows in the file, choose Read worksheets again and check again |
| "No worksheet with data could be read in this file. If it opens in Excel, save it there again as an Excel workbook (.xlsx), or export each worksheet as CSV, and choose it again." (macOS) | Read worksheets found no worksheet with data in the file. Save it again as .xlsx or export each worksheet as CSV, then choose it again |
| A message that a row "looks like a title, not column names" (macOS) | The first row with values holds a single value, such as a report title, above the column names. Nothing was changed. Remove the title row or rows so that the column names are the first row, and import again |
| "Refused: nothing was imported and nothing was replaced - a replacement must be confirmed explicitly" (macOS) | Import mode is Replace but the confirmation box is not ticked. Tick "I confirm: replace ..." after Check all rows, or choose Merge |
| "Refused: nothing was imported and nothing was replaced - what this replacement would replace has changed since you confirmed it: check the worksheet again" (macOS) | Another import of the same data type ran after your check. Choose Check all rows again, read the new list of earlier imports and confirm again |
| A Data quality finding DQ-IMP-013 after a merge (macOS) | Another file already delivered the same record with different values. The existing record is kept and the new row is not imported. Correct one of the two sources, or replace the data type explicitly with the complete extract |
| "Choose the file again." (macOS) | The file is no longer selected when you check or import a worksheet. Choose the same file and choose Read worksheets again |
| "SAP extracts do not carry the system id: specify the system (e.g. SAP-PRD)" | The table is an SAP category. Enter the SAP system id and import again |
| A message that names a column appearing twice, for example "column 'person_key' appears twice (columns 1 and 2)" | The header row repeats a column name. Nothing was changed. Correct the header and import again |
| A message about a value without a header or beyond the last header | A row has more values than the header row has names. Nothing was changed. Check the delimiter and quoting of the file |

More messages and their causes are listed in [Common errors](../08-operations-and-troubleshooting/common-errors.md).

Related pages: [Import your first HR and access data](../03-getting-started/import-your-first-data.md), [Data quality](data-quality.md), [Import file formats](../05-integration-guide/import-file-formats.md), [HR extracts](../05-integration-guide/hr-extracts.md), [SAP role extracts](../05-integration-guide/sap-role-extracts.md).
