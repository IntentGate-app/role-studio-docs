---
id: rs.08.performance
title: Performance guidance
part: 08-operations-and-troubleshooting
edition: macos
status: accepted
acceptance: accepted
publish: true
doc_state: written
version: macOS 1.4.0
nav_order: 4
summary: The data volumes Role Studio has been measured with, and how to keep large projects manageable.
---
# Performance guidance

This page tells you what volume of data Role Studio has been measured with, and how to keep large imports and reports manageable.

## Measured scale

The Role Studio engine has been measured with a synthetic organisation of 25,000 people in 8 business domains and 120 job functions, 40 applications with 32,927 entitlements, 328,619 accounts and 1,037,193 entitlement assignments, including 101,619 SAP role assignments, 20,000 SAP technical roles, and a role design of 281 business roles. The measurement was made on a small cloud server with 2 virtual processors and 8 GB of memory, not on a Mac. It shows the order of magnitude, not the times you will see.

At that scale the measured times were, for example, about 4 seconds for the HR import, about 75 seconds for the access import of 1.3 million rows, about 17 seconds for role mining and about 9 seconds for the access comparison. The largest Excel report, the reconciliation workbook, took about 100 seconds and was 117 MB. Processing used up to about 5 GB of memory.

## Keep large projects manageable

1. For large extracts, prefer CSV to Excel. XLSX imports are limited by a per-workbook memory budget (about 1.2 million unstyled cells; a 25,000-identity unstyled SAP export fits). Styled or dated exports fit fewer rows. For full-scale SAP extracts, use CSV.
2. Close other memory-intensive applications while you import large extracts or generate the reconciliation workbook.
3. Generate only the reports you need. The reconciliation and role mining workbooks grow with the number of people and assignments. Tables longer than an Excel sheet continue on numbered sheets.
4. Keep enough free disk space for the imported originals, which Role Studio keeps, and for each version of every report, because reports are never overwritten.

While an import runs, the import form shows "Working...". Leave Role Studio open until a long operation finishes. If the local service stops unexpectedly, Role Studio restarts it and tells you, and you repeat the last action.

Related pages: [Known limitations](../10-release-documentation/known-limitations.md), [Import file formats](../05-integration-guide/import-file-formats.md), [Algorithms and limitations](../09-technical-reference/algorithms-and-limitations.md).
