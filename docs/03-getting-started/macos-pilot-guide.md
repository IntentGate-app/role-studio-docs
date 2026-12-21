---
id: rs.03.macos-pilot-guide
title: Run a role engineering pilot on a Mac
part: 03-getting-started
edition: macos
status: accepted
acceptance: accepted
publish: true
doc_state: written
version: 1.4.0
nav_order: 7
summary: The complete course of a role engineering pilot with Role Studio macOS, from the first start to the deletion of the data at the end, with what the pilot can and cannot deliver on one Mac.
---
# Run a role engineering pilot on a Mac

A pilot shows an organisation, on its own data, what a role model for its people would look like and how far its current access is from it. With Role Studio macOS one consultant or role engineer runs the pilot on one Mac: the organisation delivers HR and access extracts, the role engineer analyses them and designs the roles, and the organisation's role owners review the result. This page gives the whole course of such a pilot and points to the page that explains each step in detail. The people involved are the role engineer, who works in Role Studio as its local operator, and on the organisation's side the HR and application owners who deliver the data and the role owners who review the design.

## Before the pilot starts

Agree with the organisation which extracts it delivers, on which date, and through which channel. [Prepare HR and access data for a Mac project](../05-integration-guide/macos-data-preparation.md) gives the minimum data set and a checklist to send to the people who produce the extracts. Agree as well which deliverables the pilot ends with; [Deliverables of Role Studio on a Mac](../01-product-overview/macos-deliverables.md) lists them.

Before you import the organisation's real data, put in place what [Security and privacy on a Mac](../07-security-and-privacy/macos-security-and-privacy.md) describes, and create one folder for the extracts outside every synchronised location. The Imports page reminds you of this with the line "Synthetic data only until security and privacy approval for real data exists."

## Start, stop and where the work is kept

Open IntentGate Role Studio from the Applications folder. It signs you in as the local operator of the Mac and opens on My Work; [First start on a Mac](first-start-macos.md) describes the first start. To stop, choose Stop Role Studio in the account menu at the top right, or Quit IG Role Studio (Command-Q) in the application menu. Everything you did is saved as you work, so stopping loses nothing, and the next start opens the project you opened last.

All projects, imported originals, results and the log are kept in the data folder `~/Library/Application Support/RBAC Workbench`, which File › Open Data Folder opens. Published reports go to `~/Documents/RBAC Workbench`, and downloads to your Downloads folder. [Data folder and backup on a Mac](../06-administration/macos-data-folder-and-backup.md) explains the folder and how to back it up; back it up at the end of each pilot day.

## The course of the pilot

1. **Create a project** for the pilot on Project & members, with the organisation's code and, as as-of date, the date of the extracts, so that the evaluation date matches the data. Use another project for any trial import. See [Create a project](create-a-project.md).
2. **Import the extracts** on Imports. Choose a file and Read worksheets. For each worksheet, confirm what it contains and which column holds each item, choose Check all rows, and import when the check shows no problems. Import the HR catalogues first, then workers and assignments, then the access data. The three sub-steps, Read worksheets, the column for each item (column mapping) and Check all rows, are described step by step on [Imports](../04-user-manual/imports.md). See [Import your first HR and access data](import-your-first-data.md) and [Import field reference](../05-integration-guide/macos-import-field-reference.md).
3. **Check data quality.** Resolve blockers with the data's owners, and look at unmatched accounts before you mine, because role mining leaves them out. Corrected extracts are imported again as complete files. See [Data quality](../04-user-manual/data-quality.md).
4. **Mine for candidates** on Role mining. Read each candidate's measures and the limitations of the run, and promote the candidates you want to work with to local design roles. A promoted role starts in status Requested, which is not an approval. See [Run your first role analysis](first-role-analysis.md) and [Promote a candidate](../04-user-manual/promote-a-candidate.md).
5. **Design the roles** on Business roles, Access profiles and Technical roles: eligibility rules, linked access profiles, tiers and owners. Map responsibilities on Responsibilities so that the deliverables name the organisation's owners. See [Business roles](../04-user-manual/business-roles.md) and [Responsibilities (governance register)](../04-user-manual/responsibilities.md).
6. **Validate the design** until the numbers settle: no open design issue of severity Blocker or Major, the access findings reviewed on the basis Current design, no blocking segregation-of-duties finding inside a role, and the Eligibility page showing each job function on the roles you intend. Run joiners, movers and leavers on Lifecycle simulation for people in the main job functions. See [Access findings](../04-user-manual/access-findings.md) and [Lifecycle simulation](../04-user-manual/lifecycle-simulation.md).
7. **Review with the organisation.** Generate the owner review packages, or download the Design Workbook for a workshop. Apply agreed changes in Role Studio, or through the workbook in one sitting.
8. **Produce the deliverables** on Reports and publishing: the Excel reports on the basis Current design, the IGA package with the scope all current roles (draft), and the Design Workbook if agreed. Publish to This computer, never to a synchronised target unless agreed, and hand the files over through the agreed channel. See [Reports and publishing](../04-user-manual/reports-and-publishing.md).

[Worked example: a joiner and a mover](../04-user-manual/example-joiner-and-mover.md) follows one person through steps 5 and 6 in the demonstration data, which is a safe way to rehearse the pilot first.

## What a pilot on one Mac can and cannot deliver

A pilot on a Mac delivers a reviewed role design, not approved roles. The local operator is not mapped to a governance party, and gate decisions need the party that the register makes accountable and an approver other than the designer, so no approval is recorded on the Mac. For the same reason, and because no approved evidence system is connected, the IGA package is always marked "DRAFT - not for production configuration". The organisation's own approvers decide on the design afterwards. Nothing is changed in the organisation's systems: access findings, simulations and the package are records and files only.

Plan around these points as well:

- There is no action that deletes a single project; projects can only be archived.
- If OneDrive synchronises a folder on the Mac, Reports and publishing lists a OneDrive target first and selects it. Change the target before you publish.
- Accounts are matched to people by person key, alias and override only. Deliver other identifiers as aliases.
- Role Studio macOS does not pseudonymise data on import, and advanced role mining is not part of this release.

[Known limitations](../10-release-documentation/known-limitations.md) lists the rest.

## Upgrade during a pilot, and the end of the pilot

If a new release arrives during the pilot, back up the data folder first and follow [Upgrade Role Studio on a Mac](../02-installation-and-deployment/macos-upgrade.md); the projects are kept. If Role Studio does not start, or stops while you work, [Start-up and service messages on a Mac](../08-operations-and-troubleshooting/macos-start-up-messages.md) explains each message, and [Common errors in the application](../08-operations-and-troubleshooting/common-errors.md) the messages on the pages.

At the end of the pilot, hand over or delete the data as agreed with the organisation. Archive the project first if the agreement requires you to keep the evidence for a time. To delete, quit Role Studio and delete the RBAC Workbench data folder, the project's folder under `~/Documents/RBAC Workbench`, the extracts folder, the reports in Downloads and every backup copy, including Time Machine backups that contain them. Because there is no deletion of a single project, delete the data folder only when no other project in it is still needed. Role Studio creates a new, empty data folder the next time it starts. Record what you deleted and when, if the agreement asks for it.

Related pages: [Data folder and backup on a Mac](../06-administration/macos-data-folder-and-backup.md), [Deliverables of Role Studio on a Mac](../01-product-overview/macos-deliverables.md), [Known limitations](../10-release-documentation/known-limitations.md), [Consultant use cases](../01-product-overview/consultant-use-cases.md).
