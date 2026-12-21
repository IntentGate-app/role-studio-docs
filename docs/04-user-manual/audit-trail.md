---
id: rs.04.audit-trail
title: Audit trail
part: 04-user-manual
edition: macos
status: accepted
acceptance: accepted
publish: true
doc_state: written
version: macOS 1.4.0
nav_order: 21
summary: The append-only, hash-chained record of events, decisions and design changes, and how to search it.
---
# Audit trail

The audit trail is the project's permanent record of what happened and who did it: every sign-in, refused action, change to the design, gate decision, evidence check, download and publication. Use it to answer an auditor's question about a role ("who changed this profile, and when?"), to confirm what an import changed, or to prove that the records have not been altered since they were written.

Open it from the sidebar under Outputs. It needs the Workbench operator or IAM Product Owner access role. On a Mac the local operator has it.

![Top of the Audit trail page in the fictional demonstration project: Decision log 0 records - chain intact, Audit log 18 events - chain intact, and the filters Action starts with and Object starts with](../images/macos/audit-trail-chain-status-and-filters.png)

*Figure: Chain status of the two logs. The event table below is not shown.*

![Annotated screenshot of the Audit trail page, with 5 numbered callouts that the list below the figure explains](../images/macos/audit-trail-chain-status-and-filters-annotated.png)

*Figure: Chain status and filters, annotated.*

1. Decision log: its chain status.
2. Audit log: its chain status.
3. Action starts with: matches the action name.
4. Object starts with: matches the object id.
5. Filter: applies the two filters.

## Before you start

The page shows the records of the open project, so open the project you want to examine first. Both filters match the start of a name, so note the action name or the object id you are looking for: a role id, a profile id, a package id or the name of an imported file.

## Check that the records are intact

The two figures at the top report on the decision log and the audit log, for example "1,284 events - chain intact". Both logs are append-only, and each record carries a hash that covers the record before it. A record that was modified, deleted or put in a different order breaks the chain, and the figure then reads "BROKEN at" followed by the position of the first broken record. A broken chain means the project's records can no longer be relied on as evidence. Stop work in the project and restore it from a backup (see [Data folder and backup on a Mac](../06-administration/macos-data-folder-and-backup.md)).

## Find events

The events table lists the latest 500 events with their sequence number, time, actor, action, outcome, object, detail and request id. Narrow it with the two filters and choose Filter:

- Action starts with matches the action name, for example `governance.` for gate decisions, `authz.` for authorisation refusals or `auth.login` for sign-ins.
- Object starts with matches the object id, for example `ROLE-T3-AP` for one role, `AP-` for access profiles or `PKG-` for IGA packages.

If an event you expect is not listed, remember that the table shows only the latest 500 events, and that both filters match the start of the name or id. Narrow the table with a longer prefix.

The object filter also narrows the two tables below.

## Decisions and design history

The governance decision log lists every gate decision with its sequence number, decision id, the role and version, the gate, the outcome, the governance party, the role the decision was taken in, the person who signed in, the time, the evidence reference and the first characters of the record hash.

Design change history lists the latest 300 changes to the role design: the design revision, the time, who made the change, the table and record changed, the operation, the record version, the fields that changed with their old and new values, and the reason given. Imports, edits on the Role Studio pages and applied Design Workbooks all appear here.

As an example, an auditor asks who added the entitlement for vendor maintenance to the accounts payable profile. Enter the profile id in Object starts with and choose Filter. The design change history shows the change, the person, the time, and the design revision at which it was made.

## What you should see

In a project whose records are intact, both figures at the top read "chain intact". Under the filters, the events table lists the latest events, newest first, followed by the Governance decision log and the Design change history.

## Check it worked

Use the audit trail to confirm that an action was recorded. Enter the start of its action name under Action starts with and choose Filter; the newest event is at the top, with its outcome and its object. Useful starts are:

- imports: `data.`, with the file name as the object and the outcome success, partial or nothing; an import that was refused names the file by its checksum (`sha256:` followed by the digest) instead of its name;
- generated reports: `output.`, one event for each file;
- IGA packages: `export.`, with the outcome production or draft;
- Mark all as read on Notifications: `notification.`;
- every attempt that an access role did not permit, whether to open a page or to act: `authz.`.

## If it fails

If the page reads "Not authorized", your access role does not include the audit trail; it needs the Workbench operator or IAM Product Owner role. A figure that reads "BROKEN at" is explained under Check that the records are intact. Other messages are explained in [Common errors](../08-operations-and-troubleshooting/common-errors.md).

Related pages: [Approvals and publication](approvals-and-publication.md), [Design Workbook](design-workbook.md), [Imports](imports.md), [Notifications](notifications.md).
