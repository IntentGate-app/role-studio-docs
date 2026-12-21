---
id: rs.06.access-roles
title: Access roles and permissions
part: 06-administration
edition: macos
status: accepted
acceptance: accepted
publish: true
doc_state: written
version: macOS 1.4.0
nav_order: 1
summary: The access roles of Role Studio and what each may do, generated from the product's policy.
---
# Access roles and permissions

An access role decides what a person may do in Role Studio: which pages they can open, which data they see, and which changes they may make. Access roles are about using Role Studio. They are separate from the business roles you design for your organisation, and separate from governance authority. Who may approve a business role is decided by the governance register, not by an access role alone.

## Access roles on a Mac

On a Mac, Role Studio signs you in automatically as the local operator of the computer. The local operator holds two access roles: Workbench operator (role engineering), which covers all role engineering, imports and reports, and Local role design on this computer (no approval authority), which lets you promote a role mining candidate to a draft role on this Mac. Neither gives approval authority. The account menu and [My access](../04-user-manual/my-access.md) show your access roles and the reason for every permission.

## What each access role may do

The table lists every permission and which access role holds it. "Yes" means everywhere in the project. "Own domains" and "Own applications" mean only for the business domains or applications that the governance register assigns to the person's governance party. "Addressed or shared" means reports addressed to the person's party and shared reports meant for that access role. A permission that is not granted is refused, and the refusal is recorded in the audit trail.

| What the person may do | Workbench operator | IAM Product Owner | Business Role Owner | Application Owner | Governance approver | HR | Management viewer | Local role design |
|---|---|---|---|---|---|---|---|---|
| View the dashboard and My Work | Yes | Yes | Yes | Yes | Yes | Yes | Yes |  |
| View the governance register | Yes | Yes | Yes | Yes | Yes | Yes | Yes |  |
| View business roles | Yes | Yes | Yes | Yes | Yes | Yes | Yes |  |
| View people and their access | Yes | Yes | Own domains | Own applications |  | Yes |  |  |
| View HR data and data quality | Yes | Yes |  |  |  | Yes |  |  |
| View role mining | Yes | Yes | Own domains |  |  |  |  |  |
| View technical roles and entitlements | Yes | Yes | Yes | Own applications | Yes |  |  |  |
| View the RBAC mapping | Yes | Yes | Yes | Own applications | Yes | Own domains | Own domains |  |
| View access findings | Yes | Yes | Own domains | Own applications |  |  |  |  |
| View segregation of duties | Yes | Yes | Own domains | Own applications | Yes |  |  |  |
| Run lifecycle simulations | Yes | Yes |  |  |  | Yes |  |  |
| View the audit trail | Yes | Yes |  |  |  |  |  |  |
| Open Reports and publishing | Yes | Yes |  |  |  |  |  |  |
| Import data and apply a Design Workbook | Yes |  |  |  |  |  |  |  |
| Create projects and manage members, lifecycle and evaluation date | Yes | Yes |  |  |  |  |  |  |
| Save column mapping overrides | Yes |  |  |  |  |  |  |  |
| Edit business roles and eligibility | Yes |  | Own domains |  |  |  |  |  |
| Edit access profiles | Yes |  |  | Own applications |  |  |  |  |
| Edit technical role mappings | Yes |  |  | Own applications |  |  |  |  |
| Edit the governance register | Yes | Yes |  |  |  |  |  |  |
| Assign a role engineer to a role version | Yes | Yes |  |  |  |  |  |  |
| Map a signed-in person to a governance party | Yes | Yes |  |  |  |  |  |  |
| Record gate decisions (subject to the register) | Yes | Yes | Yes | Yes | Yes |  |  |  |
| Resolve access findings | Yes |  | Own domains | Own applications |  |  |  |  |
| Promote a mining candidate as a role owner |  |  | Own domains |  |  |  |  |  |
| Promote a mining candidate to a local design role |  |  |  |  |  |  |  | Yes |
| Configure role mining | Yes | Yes |  |  |  |  |  |  |
| Generate Excel reports | Yes |  |  |  |  |  |  |  |
| Export the IGA package | Yes |  |  |  |  |  |  |  |
| Publish reports to a target | Yes |  |  |  |  |  |  |  |
| Verify approval evidence | Yes | Yes |  |  |  |  |  |  |
| Download reports | Yes | Yes | Addressed or shared | Addressed or shared | Addressed or shared | Addressed or shared | Addressed or shared |  |
| Download IGA packages | Yes | Yes |  |  |  |  |  |  |

A permission to record decisions is not the same as authority to decide. When someone records a gate decision, Role Studio also checks that the governance register resolves that person's party as the accountable or approving party for the role and the gate, and that the person did not design the role. On a Mac, with a single local operator who is not mapped to a governance party, approvals are therefore not recorded. The role design is prepared on the Mac and approved by the responsible people.

Related pages: [My access](../04-user-manual/my-access.md), [Responsibilities](../04-user-manual/responsibilities.md), [Approvals and publication](../04-user-manual/approvals-and-publication.md).
