---
id: rs.05.sap-role-extracts
title: SAP role extracts
part: 05-integration-guide
edition: macos
status: accepted
acceptance: accepted
publish: true
doc_state: written
version: macOS 1.4.0
nav_order: 2
summary: Preparing SAP role and user extracts (AGR and USR tables) and importing them with a system id.
topics: sap, agr_users, agr_define, usr02
---
# SAP role extracts

SAP authorisation data is often the largest and least structured part of an organisation's access, which is why Role Studio reads it directly from the standard SAP tables. You export the tables with the tools your SAP basis team already uses, for example as one Excel workbook with a sheet per table, and import the files on the Imports page. Role Studio recognises the tables by their SAP column names.

SAP roles are imported as observed technical roles. They never become business roles by themselves: a business role is designed in Role Studio and links access profiles, and you map SAP roles to those profiles, either on the Technical roles page or in the Design Workbook. This keeps the business design independent of how SAP happens to be configured today.

## The tables Role Studio reads

| Category | SAP source | Required fields |
|---|---|---|
| `sap_roles` | Role catalogue: `AGR_DEFINE`, with descriptions from `AGR_TEXTS` | `role_key` |
| `sap_composite_roles` | Composite-to-single role links: `AGR_AGRS` | `composite_key`, `child_key` |
| `sap_user_roles` | User-to-role assignments: `AGR_USERS` | `role_key`, `user_key` |
| `sap_role_auths` | Authorisation values: `AGR_1251` | `role_key`, `auth_object`, `field` |
| `sap_role_tcodes` | Transactions: `AGR_TCODES` | `role_key`, `tcode` |
| `sap_role_orglevels` | Organisational levels: `AGR_1252` | `role_key`, `org_field` |
| `sap_users` | User master: `USR02` or `USR21` | `user_key` |

You need the role catalogue and the user assignments for role mining and reconciliation. The composite links let Role Studio see which single roles a user receives through a composite role. Authorisation values, transactions and organisational levels add detail to the technical role pages and to segregation-of-duties analysis.

To match SAP users to people in the HR data, the user master needs a column with the personnel number or employee id. Add it to the `USR02` export if your system holds it elsewhere.

## Import with the system id

SAP extracts do not say which SAP system they come from, and the same role name can exist in several systems. Every SAP import therefore needs the SAP system id, such as `SAP-PRD` for production or `SAP-S4P` for an S/4HANA system. Enter it in the SAP system id field before you inspect and import (on a Mac: in the SAP system field, before Check all rows and Import this worksheet). Without it, Role Studio refuses the import with "SAP extracts do not carry the system id: specify the system (e.g. SAP-PRD)".

Use the same system id every time you import from the same system. A re-import of a corrected or newer export then updates the earlier one for that system, and the data of other SAP systems is untouched.

On a Mac this holds for the same file and worksheet: changed rows are updated and rows no longer in it are removed. An export under a new file name is a second source for that system; choose Replace on the worksheet screen to make it the complete content of its data type for that system.

## Column names

Role Studio recognises the SAP column names and a few common alternatives. For example, for user assignments:

| Field | Required | Column names recognised |
|---|---|---|
| `role_key` | yes | `AGR_NAME`, `ROLE`, `Role` |
| `user_key` | yes | `UNAME`, `USER`, `BNAME`, `User` |
| `valid_from` | no | `FROM_DAT`, `VALID_FROM`, `From` |
| `valid_to` | no | `TO_DAT`, `VALID_TO`, `To` |
| `indirect` | no | `COL_FLAG`, `INDIRECT` |

If your export tool renames columns, check the file first and tell Role Studio which column holds each field it reports as missing. The complete list of categories is in [Import file formats](import-file-formats.md).
