---
id: rs.05.hr-extracts
title: HR extracts
part: 05-integration-guide
edition: macos
status: accepted
acceptance: accepted
publish: true
doc_state: written
version: macOS 1.4.0
nav_order: 3
summary: Preparing workforce extracts in the SuccessFactors-style structure Role Studio expects.
topics: hr, successfactors, empjob, job function
---
# HR extracts

HR data gives Role Studio the structure that business roles and eligibility rules are written against: who works where, in which job and for which legal entity. Role Studio expects the shape that SAP SuccessFactors uses, with separate extracts for the foundation objects and an effective-dated job history, but any HR system that can export the same information in CSV or Excel works. The column names below are the ones Role Studio recognises without help; for any other name, you tell Role Studio once which column holds the field when you import it.

## The extracts and how they fit together

The foundation objects come first. `hr_job_functions` is the catalogue of job functions, which is the attribute most eligibility rules use, and `hr_job_codes` lists the job classifications, each mapped to a job function. `hr_org_units` holds the organisation hierarchy with each unit's level, and `hr_legal_entities` and `hr_locations` list the companies and sites. `hr_positions` is optional and is used only as an eligibility attribute: HR owns job functions, and Role Studio does not treat a position as a job.

`hr_workers` has one row per person, with the person's key and start date. `hr_assignments` is the effective-dated job history, the equivalent of SuccessFactors EmpJob: one row per change, each saying from which date a person held which job code in which organisation unit, location and legal entity, and with which employment status. Role Studio evaluates eligibility on the project's evaluation date, using the assignment in effect on that date, so a complete history lets you advance the evaluation date later without importing again.

When you import a newer or corrected HR extract, Role Studio matches each record to the earlier import by its key, such as the person key in `hr_workers`. Changed records are updated and nothing is duplicated.

On a Mac a re-import replaces only what the same file and worksheet delivered before: people and assignments missing from the new file are removed, and records from other files are kept. Use the same file name for a corrected extract, or Replace to make one worksheet the complete content of its data type; [Imports](../04-user-manual/imports.md#merge-or-replace) explains both.

In a manufacturing company with several plants, for example, a buyer who moved from the purchasing department in one plant to quality assurance in another has two assignment rows: the old job code and organisation unit until the day before the move, and the new ones from the day of the move. Role Studio sees the move, and lifecycle simulation can show which roles the person would lose and gain.

## Workers

| Field | Required | Column names recognised |
|---|---|---|
| `person_key` | yes | `userId`, `personIdExternal`, `employeeId`, `PERNR` |
| `worker_type` | no | `workerType`, `isContingentWorker`, `employeeType` |
| `identity_type` | no | `identityType` |
| `start_date` | yes | `startDate`, `hireDate`, `originalStartDate` |
| `end_date` | no | `endDate`, `terminationDate` |
| `alias_keys` | no | `aliases`, `alternateIds`, `loginNames` |
| `email` | no | `mail`, `emailAddress`, `workEmail`, `businessEmail` |
| `upn` | no | `userPrincipalName`, `user_principal_name` |
| `sam_account_name` | no | `sAMAccountName`, `samAccount`, `domainAccount` |
| `sam_domain` | no | `netbiosDomain`, `adDomain`, `samDomain`, `domainNetBIOS` |

The four directory identifiers (`email`, `upn`, `sam_account_name` and `sam_domain`) are optional. They are stored exactly as delivered and are used to match application accounts to people only for the applications where matching on them is configured; see [Matching accounts to people](account-correlation.md). Several values in one cell can be separated with a semicolon.

## Workforce assignments

| Field | Required | Column names recognised |
|---|---|---|
| `person_key` | yes | `userId`, `personIdExternal`, `employeeId`, `PERNR` |
| `employment_id` | no | `employmentId`, `assignmentId` |
| `valid_from` | yes | `startDate`, `effectiveStartDate` |
| `valid_to` | no | `endDate`, `effectiveEndDate` |
| `seq_no` | no | `seqNumber`, `sequence` |
| `legal_entity_id` | yes | `company`, `companyCode` |
| `org_unit_id` | yes | `department`, `orgUnit`, `division`, `businessUnit` |
| `location_id` | yes | `location` |
| `job_code_id` | yes | `jobCode` |
| `position_id` | no | `position` |
| `manager_key` | no | `managerId` |
| `employment_class` | no | `employeeClass`, `employmentType` |
| `status` | yes | `emplStatus`, `employmentStatus` |
| `is_primary` | no | `isPrimary`, `primaryEmployment` |
| `event` | no | `event`, `eventReason` |

The required fields of the other HR categories are listed in [Import file formats](import-file-formats.md). Rows that miss a required value are quarantined and listed on Data quality with the original row; fix them in the HR system and import the extract again.
