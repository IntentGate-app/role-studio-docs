---
id: rs.05.macos-import-field-reference
title: Import field reference
part: 05-integration-guide
edition: macos
status: accepted
acceptance: accepted
publish: true
doc_state: written
version: 1.4.0
nav_order: 12
summary: File types, encodings, dates and size limits Role Studio reads, the checks on every row, the messages a file can produce, and the fields of the HR catalogue and access categories.
---
# Import field reference

This reference gives the rules that every extract must meet, the checks applied to each row, and the fields of the HR catalogue and access categories, field by field. The tables come from the definitions in the release itself. The fields of workers and assignments are in [HR extracts](hr-extracts.md), and those of the SAP tables in [SAP role extracts](sap-role-extracts.md). [Prepare HR and access data for a Mac project](macos-data-preparation.md) says which categories a project needs.

## Files Role Studio reads

| Item | Rule |
|---|---|
| File types | Excel workbooks (`.xlsx`, `.xlsm`) and delimited text (`.csv`, `.txt`, `.tsv`). Any other type is refused with "unsupported file type" and the extension. |
| Excel | Every worksheet is read as its own table, so one workbook can hold several categories. |
| Delimiter | Taken from the first line of a text file: the most frequent of comma, semicolon, tab and vertical bar, or a comma when none occurs. |
| Quotes | Double quotes enclose a value, two double quotes stand for one, and a quoted value may contain line breaks. A quoted value that is never closed refuses the file. |
| Encoding | UTF-8, with or without a byte-order mark, or UTF-16 with a byte-order mark (Excel's Unicode Text). A file without valid UTF-8 is read as Windows-1252. A file that mixes UTF-8 with invalid bytes is refused: save it again as CSV UTF-8. |
| Column names | Each name may appear once, whatever its letter case. A value in a column without a name, or beyond the last named column, refuses the file, so nothing is dropped without notice. |
| Size | At most 3,000,000 data rows per sheet or file. Excel workbooks are also limited in the memory they need when opened; [Known limitations](../10-release-documentation/known-limitations.md) gives the figures. The message names the limit that was reached: split the extract or deliver it as CSV. |
| Dates | `YYYY-MM-DD`, also with a time after a `T`, which is ignored; `DD.MM.YYYY`, `YYYYMMDD`, `DD/MM/YYYY`, or a date cell in Excel. Empty, `00000000` and `0000-00-00` mean no date, and a date beginning with `9999` means open-ended. Any other value quarantines the row. Month-first dates are read day first. |
| Yes and no | `Y`, `YES`, `TRUE`, `1` and `X` mean yes; `N`, `NO`, `FALSE` and `0` mean no; empty means no value. Any other value quarantines the row. |
| Whole numbers | Decimals are cut to the whole number, and text quarantines the row. |

## Checks on every row

Rows that fail a check are quarantined: they are set aside with the reason and are not in the project's data. Role Studio never corrects a value. Correct it at the source and import the complete extract again. Quarantined rows are listed on [Data quality](../04-user-manual/data-quality.md).

| Rule | Severity | Meaning |
|---|---|---|
| DQ-IMP-001 | Blocker | A required field is empty in the row |
| DQ-IMP-002 | Blocker | The same key appears twice with different values |
| DQ-IMP-003 | Blocker | A date cannot be read |
| DQ-IMP-004 | Blocker | A value is not a number, or not a yes or no value, where one is required |
| DQ-IMP-005 | Minor | An exact duplicate row, collapsed to one |
| DQ-IMP-006 | Blocker or Minor | A mapped cell holds an Excel error, a formula without a saved result or an unreadable value. In a required field the row is set aside; in an optional field it is imported without that value |
| DQ-IMP-007 | Blocker or Minor | A date-formatted cell in a text field. For an identifier the row is set aside (format the column as Text and import again); otherwise the date is imported as text |
| DQ-IMP-008 | Minor | A job-code worksheet gives one job function code different names (that function is not taken from the worksheet), or uses one name for different codes (each code is taken as delivered) |
| DQ-IMP-009 | Blocker | Organisation hierarchy (one column per level): a gap between levels, or a level with a name but no code or a code but no name |
| DQ-IMP-010 | Minor | A record that Role Studio derived from this worksheet (a job function or an organisation unit) is already imported from another source with different values; that record is kept |
| DQ-IMP-011 | Minor | A job function code was derived from its name (`DERIVED-JF-...`), or could not be derived because of a conflict |
| DQ-IMP-012 | Minor | Merge: another file delivered the same record identically; it is kept once |
| DQ-IMP-013 | Blocker | Merge: another file delivered the same record with different values; the existing record is kept and this row is not imported |
| DQ-IMP-014 | Minor | Merge: a source no longer delivers a record that another source of the same data type may still deliver |

## When a file is not imported

| Message | What to do |
|---|---|
| "unsupported file type ... (CSV or XLSX expected)" | Save the extract as `.xlsx` or CSV |
| "... looks like a title, not column names" | Remove the title row or rows above the column names, so that the column names are the first row with values |
| "No worksheet with data could be read in this file ..." | Save the file again in Excel as `.xlsx`, or export each worksheet as CSV |
| "several schemas fit; choose the category explicitly" | On a Mac this message appears only for a file imported from the OneDrive-synchronised folder, where the data type is detected automatically. The worksheet screen does not show it. Import the file with Import a workbook instead, and choose the data type under What does the worksheet contain? |
| "no supported schema matched; map the columns (Source Mappings) or choose the category explicitly" | On a Mac this message appears only for a file imported from the OneDrive-synchronised folder, where the data type is detected automatically. The worksheet screen does not show it, and Source Mappings is not a panel on the Mac. Import the file with Import a workbook instead, choose the data type under What does the worksheet contain?, and choose the column for each item |
| "required fields not mapped:" followed by the fields | On a Mac this message appears only for a file imported from the OneDrive-synchronised folder. Rename the columns to a recognised name, or import the file with Import a workbook instead and choose the column for each listed item. On the worksheet screen, Check all rows names each missing item instead, as "Choose the column that holds the" followed by the item |
| "SAP extracts do not carry the system id: specify the system (e.g. SAP-PRD)" | Enter the SAP system id and import again |
| "column '...' appears twice" | Rename one of the two columns |
| "... row(s) have more values than there are named columns" | The delimiter or the quotes are wrong; export the file again as CSV UTF-8 |
| "a quoted value that starts on line ... is never closed" | Correct the quotes on that line |
| "the file mixes UTF-8 text with invalid bytes" | Save the file again as CSV UTF-8 |

Each category below lists its fields. Required fields must be present and filled in every row. Key fields together identify a record, and a re-import updates the record with the same key. The column names are the ones Role Studio recognises without help, whatever their letter case; for any other name, choose the column for the item on the worksheet screen on [Imports](../04-user-manual/imports.md).

## HR catalogue categories

**`hr_job_functions`.** The job-function catalogue. HR owns job functions, and most eligibility rules are written against them.

| Field | Required | Key | Column names recognised |
|---|---|---|---|
| `job_function_id` | yes | yes | `externalCode`, `jobFunction`, `JobFunctionCode`, `JOB_FUNCTION` |
| `name` | yes | no | `externalName`, `name_en_US`, `jobFunctionName`, `description` |
| `business_function` | no | no | `jobFunctionType`, `businessFunction` |
| `business_capability` | no | no | `capability` |

**`hr_job_codes`.** Job classifications, each mapped to a job function. When the extract names the job function but has no job function code, choose the job function name column: the job function code is then not required, and Role Studio makes a code beginning `DERIVED-JF-` from the exact name and reports it on Data quality (DQ-IMP-011). A row that has a code keeps it, and a code the source delivers later replaces the derived one.

| Field | Required | Key | Column names recognised |
|---|---|---|---|
| `job_code_id` | yes | yes | `externalCode`, `jobCode`, `JOB_CODE`, `jobKey`, `jobClassification`, `functiecode`, `STELL`, `stelle` |
| `name` | yes | no | `externalName`, `name_en_US`, `jobTitle`, `description` |
| `job_function_id` | yes | no | `jobFunction`, `cust_jobFunction`, `JOB_FUNCTION` |
| `job_function_name` | no | no | `functionName`, `jobFunctionDescription`, `jobFunctionText` |
| `grade_band` | no | no | `grade`, `payGrade`, `jobLevel` |

**`hr_positions`.** Positions. Used only as an eligibility attribute; Role Studio does not treat a position as a job.

| Field | Required | Key | Column names recognised |
|---|---|---|---|
| `position_id` | yes | yes | `code`, `position`, `positionCode`, `positionNumber`, `positionNo`, `positionNr`, `positie`, `positienummer`, `planstelle`, `PLANS` |
| `job_code_id` | no | no | `jobCode`, `jobKey`, `jobClassification`, `functiecode`, `STELL`, `stelle` |
| `org_unit_id` | no | no | `orgUnit`, `organisationUnitId`, `organizationUnitId`, `organisationalUnitId`, `organizationalUnitId`, `organisationUnit`, `organizationUnit`, `organisationalUnit`, `organizationalUnit`, `orgUnitCode`, `ORGEH`, `organisationseinheit`, `organisatieEenheid`, `department`, `afdeling`, `dept`, `departmentId`, `costCenter`, `costCentre`, `kostenplaats`, `kostenstelle`, `KOSTL` |
| `position_type` | no | no | `positionType`, `type` |

**`hr_org_units`.** The organisation hierarchy. The parent column builds the hierarchy that the operator `UNDER` uses. You may leave the level out: Role Studio then reports each unit's depth in the hierarchy on Data quality (DQ-HR-019) instead.

| Field | Required | Key | Column names recognised |
|---|---|---|---|
| `org_unit_id` | yes | yes | `orgUnit`, `organisationUnitId`, `organizationUnitId`, `organisationalUnitId`, `organizationalUnitId`, `organisationUnit`, `organizationUnit`, `organisationalUnit`, `organizationalUnit`, `orgUnitCode`, `ORGEH`, `organisationseinheit`, `organisatieEenheid`, `externalCode`, `department`, `afdeling`, `dept`, `departmentId`, `code`, `costCenter`, `costCentre`, `kostenplaats`, `kostenstelle`, `KOSTL` |
| `name` | yes | no | `externalName`, `name_en_US`, `description`, `orgUnitName`, `organisationUnitName`, `organizationUnitName`, `orgUnitDescription`, `departmentName`, `afdelingsnaam` |
| `level` | yes | no | `orgLevel`, `type`, `hierarchyLevel`, `niveau` |
| `parent_org_unit_id` | no | no | `parent`, `parentDepartment`, `parent_externalCode`, `parentCode`, `parentOrgUnit`, `parentId`, `parentOrganisationUnit`, `parentOrganizationUnit`, `parentOrgUnitCode`, `bovenliggendeEenheid` |
| `valid_from` | no | no | `startDate`, `effectiveStartDate` |
| `valid_to` | no | no | `endDate`, `effectiveEndDate` |

**`hr_org_hierarchy`.** An organisation hierarchy delivered with one column per level, for example business unit, division, department and team. Every filled level of a row becomes an organisation unit: its level is the name of the column it comes from and its parent is the unit one level up. When a code column is chosen for a level, the code identifies the unit; otherwise the unit is identified by the path of names, for example `Sales / North / Inside sales`, and a name that contains ` / ` is refused for that reason. A row with an empty level above a filled one, a name without a code (when a code column is chosen) or a code without a name gives no units and is set aside (DQ-IMP-009). Use this data type instead of `hr_org_units` when the HR extract has no parent column.

| Field | Required | Key | Column names recognised |
|---|---|---|---|
| `level_1_name` | yes | no | `businessUnit`, `businessUnitName`, `bu`, `buName` |
| `level_1_code` | no | no | `businessUnitCode`, `businessUnitId`, `buCode`, `buId` |
| `level_2_name` | no | no | `division`, `divisionName`, `divisie` |
| `level_2_code` | no | no | `divisionCode`, `divisionId` |
| `level_3_name` | no | no | `department`, `departmentName`, `afdeling`, `afdelingsnaam` |
| `level_3_code` | no | no | `departmentCode`, `departmentId`, `afdelingscode` |
| `level_4_name` | no | no | `team`, `teamName`, `section`, `sectionName` |
| `level_4_code` | no | no | `teamCode`, `teamId`, `sectionCode` |

**`hr_legal_entities`.** Legal entities (companies).

| Field | Required | Key | Column names recognised |
|---|---|---|---|
| `legal_entity_id` | yes | yes | `externalCode`, `company`, `companyCode` |
| `name` | yes | no | `externalName`, `name_en_US`, `description` |
| `country` | no | no | `country`, `countryCode` |

**`hr_locations`.** Locations (sites).

| Field | Required | Key | Column names recognised |
|---|---|---|---|
| `location_id` | yes | yes | `externalCode`, `location`, `locationCode` |
| `name` | yes | no | `externalName`, `name_en_US`, `description` |
| `country` | no | no | `country`, `countryCode` |

## Access categories

**`access_applications`.** Applications and directories, each with its owner.

| Field | Required | Key | Column names recognised |
|---|---|---|---|
| `app_id` | yes | yes | `application`, `applicationId`, `system` |
| `name` | yes | no | `applicationName`, `description` |
| `owner_ref` | yes | no | `owner`, `applicationOwner`, `appOwner` |
| `criticality` | no | no | `criticality`, `tier` |
| `in_scope` | no | no | `inScope` |

**`access_entitlements`.** The entitlement catalogue: groups, application roles, licences and similar.

| Field | Required | Key | Column names recognised |
|---|---|---|---|
| `app_id` | yes | yes | `application`, `system` |
| `entitlement_key` | yes | yes | `entitlement`, `groupId`, `objectGUID`, `roleName` |
| `name` | yes | no | `displayName`, `entitlementName`, `groupName` |
| `entitlement_type` | yes | no | `type`, `entitlementType` |
| `privileged` | yes | no | `isPrivileged`, `privilegedFlag` |
| `sensitivity` | no | no | `sensitivityLevel` |
| `description` | no | no | `desc` |
| `owner_ref` | no | no | `owner`, `entitlementOwner` |

**`access_entitlement_hierarchy`.** Nested groups and composite entitlements.

| Field | Required | Key | Column names recognised |
|---|---|---|---|
| `app_id` | yes | yes | `application`, `system` |
| `parent_key` | yes | yes | `parent`, `parentGroup` |
| `child_key` | yes | yes | `child`, `memberGroup` |
| `relation` | no | no | `relationType` |

**`access_permissions`.** Fine-grained permissions inside an application.

| Field | Required | Key | Column names recognised |
|---|---|---|---|
| `app_id` | yes | yes | `application`, `system` |
| `permission_key` | yes | yes | `permission` |
| `resource` | yes | no | `object` |
| `action` | yes | no | `operation` |
| `description` | no | no | `desc` |

**`access_entitlement_permissions`.** Which permissions each entitlement grants.

| Field | Required | Key | Column names recognised |
|---|---|---|---|
| `app_id` | yes | yes | `application`, `system` |
| `entitlement_key` | yes | yes | `entitlement` |
| `permission_key` | yes | yes | `permission` |

**`access_accounts`.** Application and directory accounts.

| Field | Required | Key | Column names recognised |
|---|---|---|---|
| `app_id` | yes | yes | `application`, `system` |
| `account_key` | yes | yes | `account`, `samAccountName`, `userName`, `login` |
| `account_type` | yes | no | `type`, `accountType` |
| `status` | yes | no | `accountStatus`, `enabled` |
| `match_value` | yes | no | `employeeId`, `employeeID`, `personKey`, `matchValue` |
| `last_activity` | no | no | `lastLogon`, `lastLogin`, `lastActivity` |

**`access_account_entitlements`.** Which account holds which entitlement (group memberships, role assignments).

| Field | Required | Key | Column names recognised |
|---|---|---|---|
| `app_id` | yes | yes | `application`, `system` |
| `account_key` | yes | yes | `account`, `member`, `userName` |
| `entitlement_key` | yes | yes | `entitlement`, `group`, `groupId` |
| `valid_from` | no | no | `assignedDate`, `assigned_date`, `startDate` |
| `valid_to` | no | no | `endDate` |
| `assignment_source` | no | no | `source`, `assignmentSource` |
| `via_key` | no | no | `via` |

**`access_match_overrides`.** Accounts that an application owner has matched to a person by hand.

| Field | Required | Key | Column names recognised |
|---|---|---|---|
| `app_id` | yes | yes | `application`, `system` |
| `account_key` | yes | yes | `account` |
| `person_key` | yes | no | `userId`, `employeeId` |

**`access_technical_roles`.** Existing technical roles from an identity governance platform or an application.

| Field | Required | Key | Column names recognised |
|---|---|---|---|
| `tech_role_key` | yes | yes | `roleKey`, `technicalRole`, `role` |
| `name` | yes | no | `roleName`, `description` |
| `source_system` | no | no | `system` |

**`access_technical_role_entitlements`.** The content of those technical roles.

| Field | Required | Key | Column names recognised |
|---|---|---|---|
| `tech_role_key` | yes | yes | `roleKey`, `technicalRole`, `role` |
| `app_id` | yes | yes | `application`, `system` |
| `entitlement_key` | yes | yes | `entitlement` |

**`access_role_assignments`.** Observed role assignments, as evidence of approved requests.

| Field | Required | Key | Column names recognised |
|---|---|---|---|
| `match_value` | yes | yes | `employeeId`, `personKey`, `userId` |
| `role_key` | yes | yes | `role`, `roleId` |
| `valid_from` | yes | yes | `startDate`, `assignedDate` |
| `valid_to` | no | no | `endDate` |
| `request_ref` | no | no | `requestId`, `ticket` |
| `approver_ref` | no | no | `approver`, `approvedBy` |

Related pages: [Prepare HR and access data for a Mac project](macos-data-preparation.md), [Import file formats](import-file-formats.md), [Imports](../04-user-manual/imports.md), [Data quality](../04-user-manual/data-quality.md), [Common errors in the application](../08-operations-and-troubleshooting/common-errors.md).
