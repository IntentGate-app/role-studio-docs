---
id: rs.08.common-errors
title: Common errors in the application
part: 08-operations-and-troubleshooting
edition: macos
status: accepted
acceptance: accepted
publish: true
doc_state: written
version: macOS 1.4.0
nav_order: 3
summary: How to read Role Studio's messages, and the messages you are most likely to meet with what to do.
---
# Common errors in the application

When Role Studio cannot do what you asked, it says why and leaves your data unchanged. This page explains how to read its messages and lists the ones you are most likely to meet, with what to do. Start-up messages on a Mac are on [Start-up and service messages on a Mac](macos-start-up-messages.md), and data quality rule codes on [Data quality](../04-user-manual/data-quality.md).

## How to read a message

Every message about a failed action begins with one of five openings. The opening tells you what kind of problem it is.

| Message begins with | What happened | What to do |
|---|---|---|
| "Not authorized:" | Your access role or your scope does not include the action. The rest of the message names the permission | Check [My access](../04-user-manual/my-access.md). Ask whoever manages access in your organisation if you need the permission |
| "Refused:" | The action breaks a rule of the product, for example a separation of duties rule or a format rule. The rest of the message names the rule | Correct the input, or have the action done by the right person |
| "Conflict - nothing was saved:" | Someone, or another window, changed the same item after you opened it, or the item already exists | Reload the page, check the current state and make your change again |
| "File not imported - nothing was changed:" | The file cannot be read as delivered | Correct the file as the message says and import again (see [Imports](../04-user-manual/imports.md)) |
| "Something went wrong and nothing was changed." | An unexpected problem. The message ends with a reference | Try again. If it happens again, send the reference and the log file to support (see [Log file on a Mac](macos-log-file.md)) |

## Messages you are likely to meet

| Message | Where | Meaning and action |
|---|---|---|
| "Choose a CSV or XLSX file." | Imports | No file was chosen |
| "SAP extracts do not carry the system id: specify the system (e.g. SAP-PRD)" | Imports | Enter the SAP system id and import again |
| "column '…' appears twice (columns … and …)" | Imports, Design Workbook | Rename one of the columns in the header |
| "unsupported file type ... (CSV or XLSX expected)" | Imports | Save the extract as CSV or `.xlsx` |
| "the design changed since revision … (now …); reload and reapply your changes" | Design Workbook | Download a new workbook and make the edits again |
| "edits to read-only sheet … are not imported" | Design Workbook | Undo the edits on the grey sheets, or download a new workbook |
| "the Design Workbook changes governed content - nothing was applied" | Design Workbook | The workbook changes a role version that is no longer editable. Create a new role version in Role Studio instead |
| "project id: 2-31 characters, letters, digits, - or _" | Project & members | Choose a project id of that form, for example `FY27-PILOT` |
| "organisation code: 2-20 characters, letters, digits, - or _" | Project & members | Choose an organisation code of that form, for example `NWA` |
| "project … already exists" | Project & members | Choose another project id. Ids are never reused |
| "project … is archived and read-only. Nothing was changed." | Every page | Reactivate the project on Project & members, if the work should continue |
| "you cannot end your own membership - ask another Operator or the IAM Product Owner" | Project & members | Another operator must remove you |
| "the evaluation date was not changed" | Project & members | The new date must be later than the current evaluation date and not later than today |
| "… already exists (v…); use "new version" to create a further version" | Business roles | Create a new version of the existing role instead of a new role |
| "profile id must look like AP-XXX" | Access profiles | Use an id that starts with `AP-` |
| "entitlements must exist and belong to … (a profile is single-application…)" | Access profiles | An access profile holds the entitlements of one application only |
| "profile … is used by governed role versions …" | Access profiles | Approved access cannot change underneath an approved role. Create a new profile and link it to a new role version |
| "attribute … is not a static eligibility attribute" | Eligibility | Use one of the eligibility attributes listed on [Eligibility](../04-user-manual/eligibility.md) |
| "a rationale is required" | Access findings, decisions | Enter the reason for the decision |
| "only the resolved validator (…) can decide this item" | Access findings | The finding belongs to another validator |
| "your sign-in is not mapped to a governance party" | Decisions | Recording a decision needs a governance party. On a Mac the local operator is not mapped, so decisions are recorded by the responsible approvers |
| "you cannot map your own account (separation of duties)" | Responsibilities | Another register editor must map your account |
| "you cannot assign a governance responsibility to yourself (separation of duties); another register editor must record it" | Responsibilities | Ask another register editor |
| "no production-ready roles: production export fails closed until … evidence is verified, owners are confirmed and reconciliation is clean" | Reports and publishing | Export the package with all current roles as a draft, or complete the readiness checks first |
| "select at least one deliverable to publish - nothing was published" | Reports and publishing | Select the files to publish |
| "… changed since it was generated - refusing to publish" | Reports and publishing | A report file no longer matches its checksum. Generate it again and publish the new version |
| "Conflict - nothing was saved: this item already exists" after Generate | Reports and publishing | Known inaccuracy: the database and the files in the data folder disagree, typically after only part of the data folder was restored. One report file may have been written although the message says nothing was saved. Quit Role Studio, restore the whole data folder from one backup, and generate again; if the message returns, send the log file to support |
| "The download was not saved: …" | Downloads on a Mac | The download was cancelled, interrupted or could not be written. No existing file in Downloads was changed. On an exFAT or FAT volume a download is saved directly and is visible while it is written; see [Known limitations](../10-release-documentation/known-limitations.md) |

Related pages: [Start-up and service messages on a Mac](macos-start-up-messages.md), [Data quality](../04-user-manual/data-quality.md), [Known limitations](../10-release-documentation/known-limitations.md).
