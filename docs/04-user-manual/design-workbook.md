---
id: rs.04.design-workbook
title: Design Workbook (offline review and bulk edit)
part: 04-user-manual
edition: macos
status: accepted
acceptance: accepted
publish: true
doc_state: written
version: macOS 1.4.0
nav_order: 17
summary: Downloading the role design as an Excel workbook, editing it offline and applying it again.
---
# Design Workbook (offline review and bulk edit)

The Design Workbook is an Excel copy of the project's role design that you can review offline and edit in bulk. Ordinary authoring happens on the Role Studio pages. The workbook is for the occasions when a spreadsheet is simply the better tool: a workshop with business owners who want to see all roles of a domain side by side, or a change to many profile entitlements at once. You download the workbook, edit it in Excel and apply it again on the Imports page.

The Design Workbook panel is on [Imports](imports.md) and needs the Workbench operator access role, which the local operator holds on a Mac.

## Download

Choose Download Design Workbook. The link shows the current design revision, for example "Download Design Workbook (revision 16)". The revision is a counter that goes up with every change to the design, and the workbook records the revision it was downloaded at.

The workbook opens with a START_HERE sheet that explains how to use it. Sheets with a dark-blue header can be edited: Parties, Governance_Register, Roles, Role_Job_Functions, Eligibility_Rules, Access_Profiles, Profile_Entitlements, Role_Profiles, Map_Technical_Roles, SoD_Functions, SoD_Function_Members, SoD_Rules, SoD_Mitigations and Exceptions. Sheets whose names start with REF_ have a grey header. They are generated reference data, such as the job functions and organisation units of the project, and drop-down lists in the editable sheets use them. The Decisions, Candidate_Decisions and Recon_Decisions sheets let reviewers write down what they decided in a workshop. Those entries are kept as history only and never count as a gate decision: decisions are recorded in Role Studio itself, by the person who holds the authority.

## Edit and apply

1. Edit the dark-blue sheets in Excel. Keep the column headers as they are and do not merge cells.
2. Save the workbook as `.xlsx`.
3. On Imports, under Edited workbook, choose the file and choose Apply workbook.

Role Studio confirms with a message such as "Design Workbook NWA-design.xlsx applied: 12 row change(s), 0 load issue(s). Decisions in a workbook are history only - gate decisions are recorded in the workbench." The changes appear in the design straight away and in the design change history on [Audit trail](audit-trail.md).

The workbook is refused, and nothing is changed, in these cases:

- The design changed after you downloaded it. Role Studio reports "the design changed since revision" followed by the two revision numbers, and asks you to reload and reapply your changes. This protects colleagues' work from being overwritten. Download a new workbook and make your edits again.
- A read-only sheet was edited. The message says that edits to the read-only sheet are not imported. Undo them, or download a new workbook.
- The workbook contains a sheet that is not part of the Design Workbook, merged cells, a column name that appears twice, or a cell Role Studio cannot read, such as a formula that Excel has not calculated or rich text. The message names the sheet and the cell.

If Role Studio reports a formula without a calculated value, open the workbook in Excel, let it recalculate, save it and apply it again.

You can also edit the workbook in another spreadsheet application that saves Excel files, such as LibreOffice Calc. Save it in the Excel format (`.xlsx`), and keep that format if the application asks. A workbook that was only opened and saved there applies with no change to the design. Edits made there go through the same checks as edits made in Excel, so a formula that the application saved without a calculated value is refused in the same way.

A workbook downloaded from an earlier release that has no change detection for read-only sheets is still accepted. Role Studio then adds the notice "This Design Workbook predates read-only change detection; edits to read-only sheets are not imported." to the confirmation: edits on its grey sheets are ignored rather than refused, so make your changes on the dark-blue sheets only.

As an example, the Northwind Appliances role owner for finance wants to add an entitlement to three access profiles before a workshop. The operator downloads the workbook at revision 16, adds three rows to Profile_Entitlements, and applies the workbook the same afternoon. If someone had changed a role in the meantime, Role Studio would refuse the workbook, and the operator would download revision 17 and add the three rows again.

Related pages: [Imports](imports.md), [Business roles](business-roles.md), [Access profiles](access-profiles.md), [Responsibilities](responsibilities.md).
