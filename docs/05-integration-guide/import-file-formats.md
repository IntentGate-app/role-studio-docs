---
id: rs.05.import-file-formats
title: Import file formats
part: 05-integration-guide
edition: macos
status: accepted
acceptance: accepted
publish: true
doc_state: written
version: macOS 1.4.0
nav_order: 1
summary: The source categories Role Studio recognises in CSV and Excel extracts, with their required fields.
topics: csv, xlsx, schema, columns, mapping
---
# Import file formats

Role Studio reads extracts as CSV, TXT, XLSX or XLSM files. A workbook may contain several sheets, and each sheet is detected on its own, so one SAP export workbook with a sheet per table can be imported in a single step. This page lists the categories of extract Role Studio recognises and the fields each one needs. The same list, with example column names, is shown at the bottom of the Imports page under Supported source schemas.

Role Studio macOS recognises 27 categories.

Detection works from the column headers. For every category Role Studio knows the canonical field names and the column names commonly used by the source systems, such as `personIdExternal` or `PERNR` for a person's key. A sheet is assigned to the category whose required fields it covers best. When two categories fit almost equally well, Role Studio does not guess: it asks you to choose the category. When your extract uses a column name Role Studio does not know, you tell it which column holds the field on the Imports page, and Role Studio remembers that choice for later imports in the project. [Import your first HR and access data](../03-getting-started/import-your-first-data.md) shows the procedure.

Only the fields you map are used. A column that does not map to any field is ignored and reported, never guessed at, and nothing in an HR extract is assumed to be authoritative unless it is mapped.

To see how Role Studio reads a file before anything is stored, choose the file on the Imports page and choose Read worksheets. For each worksheet, confirm what it contains and which column holds each item, and choose Check all rows. Nothing is imported until you choose Import this worksheet.

Every category merges by its natural key, so a corrected or newer extract updates the earlier import instead of duplicating it. On a Mac each file, and each worksheet of a workbook, is one source: importing it again replaces only what that source delivered before, and records that other files delivered for the same category are kept. A record that another file already delivered with different values is not imported and is listed on Data quality. To make one worksheet the complete content of its category, choose Replace on the worksheet screen and confirm it; [Imports](../04-user-manual/imports.md#merge-or-replace) explains both modes. SAP categories are kept per SAP system, which is why every SAP extract needs the SAP system id when you import it.

## HR and organisation

| Category | What it contains | Required fields |
|---|---|---|
| `hr_job_functions` | The job-function catalogue. HR owns job functions. | `job_function_id`, `name` |
| `hr_job_codes` | Job classifications (job codes) mapped to job functions. In Role Studio macOS a job function name column can stand in for `job_function_id`; a code beginning `DERIVED-JF-` is then made from the name. | `job_code_id`, `name`, `job_function_id` |
| `hr_positions` | Positions. Used only as an eligibility attribute; HR owns job functions, not positions. | `position_id` |
| `hr_org_units` | Organizational hierarchy. In Role Studio macOS the level may be left out; each unit's depth is then reported instead. | `org_unit_id`, `name`, `level` |
| `hr_org_hierarchy` | Role Studio macOS only: the organisation hierarchy with one column per level (business unit, division, department, team); units, levels and parents are derived row by row. | `level_1_name` |
| `hr_legal_entities` | Legal entities (companies). | `legal_entity_id`, `name` |
| `hr_locations` | Locations. | `location_id`, `name` |
| `hr_workers` | Workers / employments (one row per person). | `person_key`, `start_date` |
| `hr_assignments` | Effective-dated workforce assignments (SuccessFactors EmpJob style). In Role Studio macOS, when a position column is chosen, a row with a position may leave `org_unit_id` and `job_code_id` empty: the position supplies them. | `person_key`, `valid_from`, `legal_entity_id`, `org_unit_id`, `location_id`, `job_code_id`, `status` |

## Applications, directories and IGA platforms

| Category | What it contains | Required fields |
|---|---|---|
| `access_applications` | Applications and directories. | `app_id`, `name`, `owner_ref` |
| `access_entitlements` | Entitlement catalogue (groups, app roles, licences, ...). | `app_id`, `entitlement_key`, `name`, `entitlement_type`, `privileged` |
| `access_entitlement_hierarchy` | Nested groups / composite entitlements. | `app_id`, `parent_key`, `child_key` |
| `access_permissions` | Granular permissions (level 5). | `app_id`, `permission_key`, `resource`, `action` |
| `access_entitlement_permissions` | Entitlement-to-permission mapping. | `app_id`, `entitlement_key`, `permission_key` |
| `access_accounts` | Application / directory accounts. | `app_id`, `account_key`, `account_type`, `status`, `match_value` |
| `access_account_entitlements` | Account entitlement assignments / group memberships. | `app_id`, `account_key`, `entitlement_key` |
| `access_match_overrides` | Manual account-to-person match table (Application Owner). | `app_id`, `account_key`, `person_key` |
| `access_technical_roles` | Existing technical roles from an IGA or application. | `tech_role_key`, `name` |
| `access_technical_role_entitlements` | Technical role content. | `tech_role_key`, `app_id`, `entitlement_key` |
| `access_role_assignments` | Observed role assignments (evidence of approved requests). | `match_value`, `role_key`, `valid_from` |

## SAP

| Category | What it contains | Required fields |
|---|---|---|
| `sap_roles` | SAP role catalogue (AGR_DEFINE / AGR_TEXTS style). | `role_key` |
| `sap_composite_roles` | SAP composite-to-single role links (AGR_AGRS style). | `composite_key`, `child_key` |
| `sap_user_roles` | SAP user-to-role assignments (AGR_USERS style). | `role_key`, `user_key` |
| `sap_role_auths` | SAP role authorization values (AGR_1251 style). | `role_key`, `auth_object`, `field` |
| `sap_role_tcodes` | SAP role transactions (AGR_TCODES style). | `role_key`, `tcode` |
| `sap_role_orglevels` | SAP role organizational restrictions (AGR_1252 style). | `role_key`, `org_field` |
| `sap_users` | SAP user master (USR02 / USR21 style). | `user_key` |

The fields of the HR categories are described in more detail in [HR extracts](hr-extracts.md), and the SAP categories in [SAP role extracts](sap-role-extracts.md). For the correlation of application accounts with people, the HR worker extract can also carry directory identifiers (e-mail address, user principal name and Windows account name with its domain); see [Matching accounts to people](account-correlation.md).
