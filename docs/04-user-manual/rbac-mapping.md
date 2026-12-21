---
id: rs.04.rbac-mapping
title: RBAC mapping
part: 04-user-manual
edition: macos
status: accepted
acceptance: accepted
publish: true
doc_state: written
version: macOS 1.4.0
nav_order: 25
summary: The read-only role to profile to entitlement mapping, with governance stage and implementation evidence.
---
# RBAC mapping

RBAC mapping shows the whole access model in one table: each current business role, its access profiles, the application of each profile and the entitlements it grants, together with the role's governance state, owners, next periodic review and the evidence that the role is implemented. Use it to answer questions such as "which roles grant this SAP role?" or "which business roles reach the payroll application?", and to find gaps in the chain from role to entitlement. The page is read-only. Roles and profiles are edited on their own pages.

Open it from Business roles with the RBAC mapping link at the top of the page. Workbench operators, the IAM Product Owner, business role owners and governance approvers see every row. Application owners see the rows of their applications. HR and management see the rows of the business roles in their domains, without person-level data. When the view is scoped, the page says which applications and domains it shows.

## Read the mapping

The figures at the top count the business roles, the access profiles, the links from role through profile to entitlement, and the chain gaps. A chain gap is a row where the chain is incomplete, for example a profile without entitlements or a role without profiles.

Filter by Business role (id or name), Application, Access profile, Entitlement (id or name), Role status, and Gaps, where unmapped / incomplete only shows only the broken chains. Choose Filter. The page shows 200 rows at a time, with previous and next links.

Each row shows the role id and version, the role name, the stage, the status, whether the role is governance-ready, the next review, the implementation evidence, the profile, the application, the profile owner, the entitlement with its name and owner, whether the entitlement is mandatory, and the gap. Role, profile and entitlement ids link to their pages.

If a role you expect is not in the table, clear the Role status and Gaps filters and choose Filter again, and check that the role has a current version. A chain gap is closed where the chain breaks: add entitlements to the profile on Access profiles, or link a profile on the role's page.

## Stage and implementation evidence

The stage tells you how far a role version has come. Proposed means it is not yet approved. Approved means it passed the approval gate, which is not the same as published. Published means its publication was recorded with a reference to a production IGA package that contains the version. Published (evidence incomplete) means a publication was recorded without that evidence. Implemented means it is published and the imported target extracts show it in the application.

Implementation evidence is derived from three facts: the version is in a production export package, a publication decision refers to that package, and the imported extracts show the access in the target system. Only when all three hold, with nothing required missing, is the role shown as present in the target system. The review column gives the next periodic review: the last completed approval, publication or review of the governed version plus its review frequency, evaluated on today's date. A role without a governed version reads "Not scheduled (no governed version)".

On a Mac with a single local operator, roles normally stay Proposed: recording an approval needs an approver other than the designer, mapped in the governance register. The mapping is still useful for checking the design before it goes to review.

Related pages: [Business roles](business-roles.md), [Access profiles](access-profiles.md), [Technical roles](technical-roles.md), [Approvals and publication](approvals-and-publication.md).
