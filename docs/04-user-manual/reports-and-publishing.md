---
id: rs.04.reports-and-publishing
title: Reports and publishing
part: 04-user-manual
edition: macos
status: accepted
acceptance: accepted
publish: true
doc_state: written
version: macOS 1.4.0
nav_order: 19
summary: Generating Excel reports and the IGA package, verifying evidence, downloading and publishing.
---
# Reports and publishing

Reports and publishing is where the results of the role engineering work leave Role Studio. Generate Excel reports for the people who must review or act on the role model, export the vendor-neutral IGA package for the team that will implement the roles in your identity governance platform, check recorded approval evidence, and publish a set of reports to a folder for distribution.

Open it from the sidebar under Outputs, with Command-7, from Go › Reports & Publishing, or with File › Reports & Publishing (Command-E). Generating reports and packages needs the Workbench operator access role. Other users receive their reports on [Reports for you](reports-for-you.md). On a Mac the local operator does everything on this page.

![Reports and publishing page in the fictional demonstration project: the Excel deliverables with six reports selected, the Reconciliation basis, the vendor-neutral IGA package with its scope, Verify approval evidence, an empty Packages table and the publication target This computer - Documents/RBAC Workbench](../images/macos/reports-and-publishing.png)

*Figure: Reports & publishing.*

![Annotated screenshot of the Reports & publishing page, with 8 numbered callouts that the list below the figure explains](../images/macos/reports-and-publishing-annotated.png)

*Figure: Reports & publishing, annotated.*

1. Which report for whom?: a table of audiences and their reports.
2. Generate Excel deliverables: select the reports you need.
3. Reconciliation basis: Current design or Approved model.
4. Generate: generates the selected reports.
5. Scope and Export package: exports the vendor-neutral IGA package.
6. Verify evidence: checks recorded evidence references.
7. Packages: every package with its id and status.
8. Deliverables you may download: every generated file, with the publication target below it.

## Before you start

The reports describe the open project as it is when you choose Generate, so import the data and design the roles first. The Readiness checks table at the bottom of the page appears only when the project has business roles. Generating reports and packages needs the Workbench operator access role, as described above.

## Which report for whom

Open Which report for whom? at the top of the page for a table of audiences and the reports that answer their questions. In short:

| Audience | Reports |
|---|---|
| Programme sponsor and management | Readiness dashboard |
| IAM Product Owner | Readiness dashboard, Governance readiness, Reconciliation and SoD |
| Business function owners and role owners | Owner review packages, Role catalogue |
| Application owners | Owner review packages, Reconciliation and SoD |
| HR | HR action list |
| Risk and assurance | Reconciliation and SoD, Governance readiness |
| IGA implementation team | Vendor-neutral IGA package, Role catalogue, SAP technical roles |

**Source or derived.** The sheets that list job functions or data-quality findings carry an origin column: Data_Quality and Eligibility_Matrix in the role catalogue, HR_Data_Quality and Job_Functions_No_Role in the HR action list. It reads **source** for a record an imported file delivered as such, **derived** for one Role Studio made from rows of another data type (for example job functions with ids beginning `DERIVED-JF-`, or organisation units built from level columns), and is empty for a finding that does not come from a source row. HR corrects a derived record in the rows it was derived from.

## Generate the Excel reports

1. Under Generate Excel deliverables, select the reports you need. All are selected except Owner review packages and SAP technical roles, which you select when you need them.
2. Choose the Reconciliation basis. Current design, the default, compares access with the latest version of each role, including drafts. Approved model uses only versions that have been approved. The basis applies to the reconciliation workbook, the owner review packages, the HR action list and the readiness dashboard, and is written into each of them.
3. Choose Generate.

Role Studio confirms with "Generated 6 workbook(s):" followed by the file names, for example `RBW_Role_Catalogue_FY27-PILOT_v1.xlsx`. Generating again never overwrites a file: the next set is saved as v2, and so on. Owner review packages are generated per owner, so each business role owner and application owner receives a workbook with only their roles and applications.

## Export the IGA package

The vendor-neutral IGA package is a JSON file with the role definitions, eligibility rules, access profiles, entitlements and SoD rules of the project. It is the hand-over to the team that configures roles in an identity governance platform. [IGA package](../05-integration-guide/iga-package.md) describes its content.

Under Scope, choose all current roles (draft) or production-ready roles only, and choose Export package. Role Studio reports, for example, "Package PKG-73446CD0E77A written (DRAFT)". A package is marked production only when every role in it passes all readiness checks: gate decisions, segregation of duties, access findings, confirmed owners, verified approval evidence, references, tier and design. Otherwise it is a draft, and a draft must not be used to configure production access. The Packages table lists every package with its id, status, checksum, creation time and creator. Choose the package id to download the file.

The Readiness checks table at the bottom of the page lists, for every role, each check with its result and the reason, so you can see why a package is a draft.

## Verify approval evidence

Verify evidence checks every evidence reference recorded with an approval against the approved evidence systems that are integrated with Role Studio. The result reads, for example, "Evidence checked for 12 decision(s): 0 verified, 0 rejected, 12 pending". When no evidence system is integrated, as in the current release, the message adds that production stays blocked. Production publication fails closed until approvals can be verified.

## Download and publish

Deliverables you may download lists every generated file with its type, audience, creation time and checksum. Choose a file name to download it. On a Mac the file is saved in your Downloads folder and Role Studio confirms "Saved to Downloads:" with the file name, with a Show in Finder button. A file of the same name already in Downloads is never changed: the new download is saved under a new name and the message says so. To stop a download that is running, choose File › Cancel Download. If a download does not finish, Role Studio reports "The download was not saved:" with the reason, and no existing file in Downloads is changed. Every download and every publication is recorded in the [audit trail](audit-trail.md), with who did it and which file or target it concerned.

To publish several reports at once, select them in the list, check the Publication target and the Folder, and choose Publish selected. On a Mac the target This computer - Documents/RBAC Workbench writes to that folder on your Mac, and the folder defaults to the project name. Role Studio confirms "Published 3 file(s) to" the target "with manifest", and the manifest lists the files and their checksums. Existing documents are never overwritten. If nothing is selected, Role Studio reports "select at least one deliverable to publish - nothing was published".

If OneDrive synchronises a folder on your Mac, Role Studio lists a OneDrive target first and selects it. Anything published there is copied to Microsoft's cloud by OneDrive. Before you choose Publish selected, check the target and choose This computer unless your organisation, and for client data your client, has agreed to that storage.

## Check it worked

The [audit trail](audit-trail.md) records an event for every generated file, with an action that starts with `output.` and the file as its object, and one for every package, with an action that starts with `export.` and the outcome production or draft. Filter on these starts to confirm what was produced and by whom. On a Mac you can also confirm that a downloaded or published file is unchanged: in Terminal, run `shasum -a 256` on the file and compare the first 12 characters with the checksum in the list.

## If it fails

The messages of this page are listed under Reports and publishing in [Common errors](../08-operations-and-troubleshooting/common-errors.md): a package limited to production-ready roles when no role is ready, a publication with nothing selected, a report file that changed after it was generated, and a conflict after Generate that follows a partial restore of the data folder.

Related pages: [Reports for you](reports-for-you.md), [IGA package](../05-integration-guide/iga-package.md), [Approvals and publication](approvals-and-publication.md), [Access findings](access-findings.md), [Data handling](../07-security-and-privacy/data-handling.md).
