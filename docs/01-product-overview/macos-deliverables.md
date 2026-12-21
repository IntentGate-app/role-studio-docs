---
id: rs.01.macos-deliverables
title: Deliverables of Role Studio on a Mac
part: 01-product-overview
edition: macos
status: accepted
acceptance: accepted
publish: true
doc_state: written
version: 1.4.0
nav_order: 20
summary: Every file Role Studio macOS produces for a role engineering engagement, what each contains, who it is for, and how to export and publish it safely.
---
# Deliverables of Role Studio on a Mac

A role engineering engagement ends with files that the organisation keeps: the role design, the evidence behind it, and the lists of what its people must decide or correct. This page lists every file Role Studio macOS produces, what it contains and who it is for, so that you can agree the deliverables at the start of an engagement and hand them over at its end. All of them are produced on [Reports and publishing](../04-user-manual/reports-and-publishing.md) or, for the Design Workbook, on [Imports](../04-user-manual/imports.md), by the local operator.

## The Excel reports

Each report is an Excel workbook whose first sheet states the organisation code, the evaluation date and, where it applies, the reconciliation basis. File names start with `RBW_` and the report, mostly followed by the organisation code of the project, and end with a version number, for example `RBW_Role_Catalogue_NWA_v1.xlsx`. Generating a report again adds a new version and never overwrites the earlier file.

| Report | For | What it contains |
|---|---|---|
| Readiness dashboard | Programme sponsor and management, IAM Product Owner | Summary figures (data-quality blockers, roles defined, identities with roles, production-ready roles, accountability coverage, unjustified and unresolved access) and, per role, the readiness checks it fails |
| Role catalogue | Role owners, the team that implements the roles | Every business role with its definition (sheet Role_Catalogue), the eligibility matrix of job functions against roles, the roles each identity would receive, the lineage from role to entitlement, accountability per role, design issues, the identities left out because they are not human, and the data-quality issues |
| Role mining | Role engineering | The candidates with their measures, entitlements and members, peer groups, outliers, sensitive access, role-explosion indicators and a template for candidate decisions |
| Reconciliation and SoD | Application owners, risk and assurance | Every access finding with its class, findings per application and per role, segregation-of-duties findings and rule set, the exception register and the readiness check results. It is generated only when access data has been imported |
| Governance readiness (RACI) | IAM Product Owner, risk and assurance | Accountability coverage per activity, the gaps, accountability per role, the people and teams in the register, outstanding decisions and the register's history and integrity checks |
| HR action list | HR | HR data-quality issues, people for whom eligibility cannot be decided, and job functions that no role covers yet |
| Owner review packages | Each business role owner and application owner | One workbook per owner with their roles, the access in their applications to validate, and the technical role mappings to check. File names start with `Review_` and the owner's name. A package named Unassigned collects what has no confirmed owner yet |
| SAP technical roles | The team that implements the roles, SAP role owners | The imported technical roles with their users and content, unassigned roles, duplicates and overlaps, the mappings to access profiles, and the limitations of the analysis |

The reconciliation basis, Current design or Approved model, applies to the readiness dashboard, the reconciliation report, the owner review packages and the HR action list, and is written into each of them; files on the Approved model basis carry `ApprovedModel` in their name. On a Mac roles are not approved (see [Approvals and publication](../04-user-manual/approvals-and-publication.md)), so use Current design for the hand-over of a design.

## The IGA package and the Design Workbook

The **IGA package** is a vendor-neutral JSON file with the role definitions, eligibility rules, access profiles, entitlements and segregation-of-duties rules of the project, for the team that configures roles in an identity governance platform. Choose the scope all current roles (draft) for a design hand-over. A package is marked production only when every role in it passes all readiness checks; otherwise it carries the note "DRAFT - not for production configuration", which is always the case on a Mac. [IGA package](../05-integration-guide/iga-package.md) describes its structure.

The **Design Workbook** is an Excel copy of the role design for offline review and bulk editing, downloaded from Imports. It is the natural deliverable for a workshop with the organisation's role owners, and its sheets are described in [Design Workbook sheets](../09-technical-reference/design-workbook-sheets.md). Decisions written into it are kept as history only.

## Export and publish safely

1. Generate the reports you need, export the package, and download the Design Workbook if the hand-over includes one.
2. Download each file by choosing its name. It is saved in your Downloads folder, and a file of the same name already there is never replaced.
3. To publish a set, select the files, check the Publication target and the Folder, and choose Publish selected. On a Mac the target This computer - Documents/RBAC Workbench writes to `~/Documents/RBAC Workbench`, in a folder named after the project unless you change it. Role Studio writes a manifest with the files and their SHA-256 checksums and never overwrites an existing file.
4. Hand the files to the organisation only through the channel agreed with it.

Choose a publication target that is not synchronised to a cloud service unless the data's owner has agreed to that storage. If OneDrive synchronises a folder on the Mac, Role Studio lists a OneDrive target first and selects it, so change the target to This computer before you publish. If your Documents folder is synchronised with iCloud Drive, `~/Documents/RBAC Workbench` is synchronised too; then download the files instead and keep them in a folder that is not synchronised.

Every download and publication is recorded in the [audit trail](../04-user-manual/audit-trail.md). Role Studio keeps the checksum of every generated file and refuses to publish a file that has changed since it was generated.

Related pages: [Reports and publishing](../04-user-manual/reports-and-publishing.md), [IGA package](../05-integration-guide/iga-package.md), [Design Workbook](../04-user-manual/design-workbook.md), [Run a role engineering pilot on a Mac](../03-getting-started/macos-pilot-guide.md).
