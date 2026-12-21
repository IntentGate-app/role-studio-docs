---
id: rs.05.macos-data-preparation
title: Prepare HR and access data for a Mac project
part: 05-integration-guide
edition: macos
status: accepted
acceptance: accepted
publish: true
doc_state: written
version: 1.4.0
nav_order: 11
summary: The minimum HR and access extracts a role engineering project needs, the key that links them, the values Role Studio interprets, and a checklist for the people who produce the extracts.
---
# Prepare HR and access data for a Mac project

Role Studio needs two kinds of data, joined by one key. HR data says who people are in organisational terms: their job, organisation unit, legal entity and location. Access data says what they hold: their accounts and entitlements in each application. This page describes the smallest set of extracts that supports role mining, role design and reconciliation, and what to ask of the people who produce them. Use it when you agree the data delivery with an organisation's HR team and application owners, before the first import.

The exact column names that Role Studio recognises are in [Import field reference](macos-import-field-reference.md) and [HR extracts](hr-extracts.md). Before an organisation's real data is imported, the conditions in [Security and privacy on a Mac](../07-security-and-privacy/macos-security-and-privacy.md) must be in place.

## The minimum data set

| Purpose | Category | Required columns |
|---|---|---|
| Who exists | `hr_workers` | `person_key`, `start_date` |
| Which job, where, from when | `hr_assignments` | `person_key`, `valid_from`, `legal_entity_id`, `org_unit_id`, `location_id`, `job_code_id`, `status` |
| Job catalogue | `hr_job_codes` | `job_code_id`, `name`, `job_function_id` |
| Job functions | `hr_job_functions` | `job_function_id`, `name` |
| Organisation | `hr_org_units` | `org_unit_id`, `name`, `level` |
| Companies and sites | `hr_legal_entities`, `hr_locations` | the id and `name` |
| Applications | `access_applications` | `app_id`, `name`, `owner_ref` |
| Entitlement catalogue | `access_entitlements` | `app_id`, `entitlement_key`, `name`, `entitlement_type`, `privileged` |
| Accounts | `access_accounts` | `app_id`, `account_key`, `account_type`, `status`, `match_value` |
| Who holds what | `access_account_entitlements` | `app_id`, `account_key`, `entitlement_key` |

Some optional data adds a lot. `parent_org_unit_id` in the organisation extract builds the hierarchy that eligibility rules with the operator `UNDER` use. `access_entitlement_hierarchy` describes nested groups. `access_technical_roles` with its content brings in existing roles from an identity governance platform or an application, and `access_match_overrides` records accounts that an application owner has matched to a person by hand. For SAP, the role, composite, assignment, authorisation value and transaction tables are described in [SAP role extracts](sap-role-extracts.md). Without the authorisation values and transactions of an SAP system, segregation of duties at permission level and the comparison of role content cannot be evaluated for that system, and role mining lists that as a limitation.

## Leave out what the work does not need

No HR category has a field for a person's name. People are identified by `person_key`, so names, addresses, salaries, performance data and free-text HR notes do not belong in the extracts. Optional columns such as `email`, `upn`, `manager_key` and the descriptions can stay out unless the analysis needs them, and descriptions should not contain personal data. Role Studio macOS does not pseudonymise data when it imports it. If the organisation requires pseudonyms, replace `person_key`, and the same value wherever it appears in `match_value` and `alias_keys`, with a stable pseudonym before the extracts leave the organisation's systems, and let the organisation keep the table that links the two.

## The linking key

Each account is matched to a person, in this order. A row in `access_match_overrides` for the application and account names the person. Otherwise the account's `match_value` equal to a worker's `person_key` matches that worker. Otherwise a `match_value` equal to one of a worker's `alias_keys`, ignoring letter case, matches that worker; several aliases in one cell are separated by a semicolon or a comma. If the value matches more than one person, the account is ambiguous.

The practical rule is therefore to make every account extract carry the HR person key in its `match_value`, or to list the application's user id among the worker's `alias_keys`. For example, a worker whose SAP user is `JDOE01` and whose directory account is `jdoe` gets `alias_keys` `jdoe;JDOE01`. Matching on e-mail address, user principal name or Windows account name cannot be configured on a Mac; [Account correlation](account-correlation.md) explains the matching in full.

Accounts of type Service or Shared are not personal and are not matched. An unmatched account (DQ-AC-002) or an ambiguous one (DQ-AC-003, DQ-AC-020) is left out of role mining, and the role mining page reports how many accounts it left out. An active account of a person who is not active on the evaluation date is reported as DQ-AC-004. Account statuses `INACTIVE`, `DISABLED`, `LOCKED`, `DELETED`, `EXPIRED` and `SUSPENDED` count as inactive.

## Values Role Studio interprets

| Field | Accepted values | Otherwise |
|---|---|---|
| `status` in `hr_assignments` | Active: `A`, `ACTIVE`, `1`, `TRUE`, `Y`, `EMPLOYED`. Inactive: `T`, `TERMINATED`, `INACTIVE`, `RETIRED`, `0`, `FALSE`, `N`, `DISCARDED` | DQ-HR-012, unrecognised employment status (Major) |
| `identity_type` in `hr_workers` | `Human`, `NonHuman`, `AIAgent`; empty counts as `Human` | DQ-HR-013 (Major). Business roles are for human identities only |
| `worker_type` in `hr_workers` | Free text, such as Employee or Contractor | Missing for a human: DQ-HR-014 (Minor) |
| `valid_from`, `valid_to` | One row per change; an open end is empty or a date beginning with `9999` | Overlaps DQ-HR-004, gaps DQ-HR-005, an end before its start DQ-HR-009 |
| References to the catalogues | `org_unit_id`, `legal_entity_id`, `location_id` and `job_code_id` must exist in their catalogues | DQ-HR-003 and DQ-HR-002 |
| `privileged` in `access_entitlements` | `Y` or `N`, agreed with the application owner | A value that is not yes or no quarantines the row (DQ-IMP-004) |

The project's evaluation date decides who counts as active and which assignment is in effect. Set it to the date of the extracts when you create the project. It can later be moved forward, never back; Role Studio refuses an earlier date with "the evaluation date can only move forward".

## Checklist for the people who produce the extracts

1. Deliver one file per category, or one workbook with one category per sheet. File or sheet names that contain words such as `workers`, `jobinfo`, `jobcode`, `org`, `entitlement`, `account` or `membership` help Role Studio recognise the category.
2. Put the column names in the first row, once each, and no values outside named columns.
3. Write dates as `YYYY-MM-DD`. A date such as `03/04/2025` is read day first, as 3 April, without a warning, and a month-first date that cannot be read day first, such as `12/31/2025`, quarantines the row.
4. Write yes and no columns as `Y` and `N`.
5. Use the same person key in every HR file, and carry it into every account file through `match_value` or `alias_keys`.
6. Take all extracts on the same date, and record that date as the evaluation date.
7. Save text files as CSV UTF-8.
8. Include only the columns listed for the categories you deliver: no names, no salary, no free-text notes.
9. Mark every entitlement as privileged or not. The flag drives the sensitive-access view of role mining.

## Import order and re-imports

Role Studio accepts the files in any order and checks references again after each import. The cleanest first picture on Data quality comes from importing the HR catalogues first (job functions, job codes, organisation units, legal entities, locations), then workers and assignments, then applications, entitlements and the hierarchy, then accounts and account entitlements, then match overrides, and finally technical roles and SAP tables.

Role Studio treats each file name, together with its worksheet, as one source. Importing the same file and worksheet again updates what that source delivered before and removes the records it no longer contains; records from other files are kept. So give a corrected extract the same file name as the one it corrects. A corrected extract under a new file name is a second source: records it delivers with different values are set aside on Data quality (DQ-IMP-013), and the records of the old file stay. To make one worksheet the complete content of its data type, choose Replace on the worksheet screen and confirm it. Use a separate project for trials with a few rows. [Imports](../04-user-manual/imports.md) explains the import itself and the import history.

Related pages: [Import field reference](macos-import-field-reference.md), [HR extracts](hr-extracts.md), [Account correlation](account-correlation.md), [Data quality](../04-user-manual/data-quality.md), [Import your first HR and access data](../03-getting-started/import-your-first-data.md).
