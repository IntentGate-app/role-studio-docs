---
id: rs.04.data-quality
title: Data quality
part: 04-user-manual
edition: macos
status: accepted
acceptance: accepted
publish: true
doc_state: written
version: macOS 1.4.0
nav_order: 18
summary: Reviewing validation issues and quarantined rows, with the meaning of every rule code.
---
# Data quality

Data quality lists everything in the imported data that Role Studio could not use as delivered. Use it after every import, and before you trust a role mining run or an access finding, because a missing job code or an unmatched account changes those results. Role Studio never corrects a source value. A problem is reported to the people who own the source, they correct it there, and the next import brings the correction in.

Open the page from the sidebar under Data. It needs an access role that may view HR data: Workbench operator, HR or IAM Product Owner. On a Mac the local operator has it.

Screenshot pending update: the screenshots of this page show the previous release, so they are not shown for Role Studio macOS. On a Mac the page shows, from top to bottom:

1. The heading Data quality and quarantine, with the line "Quarantined records are excluded from analysis and reported to the owning source. Nothing is silently corrected."
2. The filters Severity (all, Blocker, Major or Minor) and Area (all, HR data, Access data or Account matching), and the button Filter.
3. The issues table, with the columns severity, area, record, origin, problem, who corrects it and rule. The severity is shown as a coloured label.
4. The heading Rows quarantined at import, and a table with the columns data type, row, item, problem, severity and rule.
5. Under that table, when rows were set aside, Show the original rows. Choose it to open a table with the data type, the row number and the original row as it was delivered.

A table with nothing in it reads "No rows." Look first for Blocker issues, and use the who corrects it column to see whom to send each problem to.

## Before you start

Import the extracts first, on [Imports](imports.md). The page checks the data of the open project, so make sure that the project you imported into is the one that is open. You need an access role that may view HR data, as described above.

## The two lists on the page

The first table lists the issues found when Role Studio validates the project's data as a whole: references between HR tables, effective dates, ownership of applications, and the matching of accounts to people.

In Role Studio macOS each issue shows its severity, the area (HR data, Access data or Account matching), the record concerned, its origin, the problem, who corrects it, and the rule code as a reference. Origin is **source** when the record was delivered as such by an imported file, and **derived** when Role Studio made it from rows of another data type (for example job functions named in a job-code worksheet, with codes beginning `DERIVED-JF-`, or organisation units built from level columns). It is empty when the issue does not come from a source row. Correct a derived record in the rows it was derived from. Use the Severity and Area filters and choose Filter to narrow the list.

The second table, Rows quarantined at import, lists the rows that were set aside while a file was being imported.

In Role Studio macOS each row shows the data type, the row number in the file, the item, the problem, the severity and the rule code.

A quarantined row is not in the project's data at all. Because a re-import replaces what its own source delivered before, the earlier version of that record from the same source is removed too (see [Imports](imports.md)).

Choose Show the original rows, under the table, to see each row as it was delivered.

Severities mean the following. A Blocker excludes the record from analysis. A Major issue keeps the record but makes some result unreliable, for example an account that cannot be matched to a person. A Minor issue is worth fixing but does not change results.

## What the rule codes mean

| Code | What Role Studio found | Usual owner |
|---|---|---|
| DQ-IMP-001 | A required field is empty in the row | Source of the file |
| DQ-IMP-002 | The same key appears twice with different values | Source of the file |
| DQ-IMP-003 | A date cannot be read, for example `12/31/2025` in month-first order | Source of the file |
| DQ-IMP-004 | A value is not a number, or not a yes or no value, where one is required | Source of the file |
| DQ-IMP-005 | An exact duplicate row, collapsed to one | Source of the file |
| DQ-IMP-006 | Role Studio macOS: a cell holds an Excel error, a formula without a saved result or an unreadable value | Source of the file |
| DQ-IMP-007 | Role Studio macOS: a date-formatted cell in a text field, for example an employee number that Excel shows as a date | Source of the file |
| DQ-IMP-008 | Role Studio macOS: a job-code worksheet gives one job function code different names, or one name to different codes | HR |
| DQ-IMP-009 | Role Studio macOS: a row of an organisation hierarchy (one column per level) has a gap between levels, or a name without a code, or a code without a name | HR |
| DQ-IMP-010 | Role Studio macOS: a job function or organisation unit derived from a worksheet is already imported from another source with different values; the existing record is kept | HR |
| DQ-IMP-011 | Role Studio macOS: a job function code was derived from the job function name (`DERIVED-JF-...`), or could not be derived because of a conflict | HR |
| DQ-IMP-012 | Role Studio macOS: two files deliver the same record identically; it is kept once | Source of the file |
| DQ-IMP-013 | Role Studio macOS: another file already delivered the same record with different values; the existing record is kept and this row is not imported | Source of the file |
| DQ-IMP-014 | Role Studio macOS: a file no longer delivers a record, and another file of the same data type may still deliver it | Source of the file |
| DQ-HR-002 | A job code or position refers to an unknown job function or job code | HR |
| DQ-HR-003 | An assignment refers to an organisation unit, legal entity or location that does not exist | HR |
| DQ-HR-004 | A person has overlapping effective-dated employment records | HR |
| DQ-HR-005 | There is a gap between a person's effective-dated employment records | HR |
| DQ-HR-006 | An organisation unit has an unknown parent, is part of a cycle, or sits below a quarantined unit | HR |
| DQ-HR-007 | A manager in an assignment is unknown | HR |
| DQ-HR-009 | An end date lies before a start date | HR |
| DQ-HR-011 | An assignment belongs to an unknown or quarantined person | HR |
| DQ-HR-012 | An employment status is not recognised | HR |
| DQ-HR-013 | An identity type is not recognised | HR |
| DQ-HR-014 | The worker type of a person is missing | HR |
| DQ-HR-015 | An active worker has no valid assignment on the evaluation date, so eligibility cannot be evaluated | HR |
| DQ-HR-016 | Role Studio macOS: an organisation unit names itself as its parent. By default it is set aside with its subtree; see [Project & members](project-and-members.md#recognise-a-self-parent-organisational-root) | HR |
| DQ-HR-017 | Role Studio macOS: an assignment without its own job code or organisation unit takes it from its position; nothing is stored | HR |
| DQ-HR-018 | Role Studio macOS: an assignment's job code or organisation unit differs from its position's; the assignment's own value is used | HR |
| DQ-HR-019 | Role Studio macOS: an organisation unit has no hierarchy level in the source; its depth in the hierarchy is reported instead | HR |
| DQ-HR-020 | An email address or account name given for matching is not usable, for example a sAMAccountName without its domain | Application owner or IAM operations |
| DQ-HR-021 | The same matching value is delivered for several people, so accounts that carry it stay unresolved | Application owner or IAM operations |
| DQ-AC-001 | An assignment, hierarchy, authorisation or technical role refers to an account or entitlement that is not in the catalogue | Application owner |
| DQ-AC-002 | An account is not matched to any person | Application owner or IAM operations |
| DQ-AC-003 | An account matches more than one person | Application owner or IAM operations |
| DQ-AC-004 | An account is active but its person is not active on the evaluation date | IAM operations |
| DQ-AC-005 | The entitlement hierarchy contains a cycle | Application owner |
| DQ-AC-010 | An observed role assignment belongs to an unknown person | IAM operations |
| DQ-AC-011 | The owner of an application is unknown | IAM governance |
| DQ-AC-012 | An entitlement or account belongs to an unknown application | Application owner |
| DQ-AC-013 | An assignment ends before it starts | Application owner |
| DQ-AC-014 | Accounts have no type or status because no user master was imported; they are treated as personal accounts | Application owner |
| DQ-AC-020 | The identifiers of one account point to different people, so it is left unresolved | Application owner or IAM operations |

## Working through the issues

1. Filter on Blocker first. Blockers remove records from every analysis.
2. Group the issues by suggested owner and send each owner their list. The HR action list on [Reports and publishing](reports-and-publishing.md) packages the HR issues for HR.
3. When a corrected extract arrives, import the complete file of that category again. Issues that are fixed disappear, and the quarantine list shows only what is still wrong.

If an issue is still listed after a corrected extract arrived, check that the complete file was imported into the same project and under the same category, and look at the import history on Imports for rows that were quarantined again.

Unmatched accounts (DQ-AC-002) deserve particular attention before role mining. Role mining only uses access that belongs to a known person, and the role mining page reports how many accounts it had to exclude, with a link back to this page. [Account correlation](../05-integration-guide/account-correlation.md) explains how accounts are matched and which fields improve the match.

## What you should see

The issues table lists the problems found in the project's data as a whole, and Rows quarantined at import lists the rows that an import set aside, each with its row number in the file. A table with nothing to report reads "No rows." Every line carries a severity, Blocker, Major or Minor, and a rule code that the table above explains.

## Check it worked

The Import history on [Imports](imports.md) shows, for each import, how many rows were quarantined. Each of those rows is listed here with its data type and its row number, so you can find it in the source file and send it to the person who corrects it.

Before you run role mining, review the account-matching issues. Among them are the accounts that could not be matched to exactly one person (DQ-AC-002, DQ-AC-003 and DQ-AC-020). Role mining leaves those accounts out and reports how many in a limitation, with a link that opens this page showing only the account-matching issues.

## If it fails

If the page reads "Not authorized", your access role does not include viewing HR data; see [My access](my-access.md). When rows you expected to find in quarantine are missing, look at the result of the import. A file that cannot be read at all is refused as a whole with "File not imported - nothing was changed:", and nothing from it is quarantined: correct the file and import it again. Other messages are explained in [Common errors](../08-operations-and-troubleshooting/common-errors.md).

Related pages: [Imports](imports.md), [Import file formats](../05-integration-guide/import-file-formats.md), [Role mining](role-mining.md), [Access findings](access-findings.md).
