---
id: rs.04.my-access
title: My access
part: 04-user-manual
edition: macos
status: accepted
acceptance: accepted
publish: true
doc_state: written
version: macOS 1.4.0
nav_order: 23
summary: Your identity, access roles, governance party and permissions, with the reason for each.
---
# My access

My access shows who Role Studio thinks you are and what you may do. Use it when a page refuses an action and you want to know why, or when you set up access for someone and want to check the result.

Open it from the account menu at the top right with My access and permissions. Every signed-in user can open it.

The first table shows your name, your sign-in, the subject and tenant of the sign-in, the sign-in mode, your access roles, the governance party you are mapped to, and the business domains, applications and roles that the governance register gives that party. A line below the table explains where your access roles come from.

The Permissions table lists every permission in Role Studio with Yes or No, and a note that gives the reason. The reason is exactly what Role Studio checks when you act. "granted" means the permission is yours without restriction. A scoped grant reads, for example, "scoped listing (results filtered to your domains)". A refusal names the permission and your access roles, for example "candidate.promote is not granted to operator, local_designer".

A permission marked Yes, such as `decision.record`, only lets you use the function. It is not approval authority. When you record a gate decision, Role Studio also checks that the governance register resolves your governance party as accountable for that role and gate, and, for the validation and approval gates, that you did not design the role. See [Access roles](../06-administration/access-roles.md) and [Responsibilities](responsibilities.md).

If an action is refused, find the permission that the refusal names in the Permissions table. Its note gives the reason, and the reason is the same check that refused the action.

On a Mac you are signed in automatically as the local operator of the computer. The sign-in mode is local, and your access roles are Workbench operator (role engineering) and Local role design on this computer (no approval authority). The governance party normally reads "(not mapped)". That is why, on a Mac, you can prepare a complete role design but cannot record approvals: gate decisions need a governance party that the register resolves for the role, and an approver other than the designer. [Access roles](../06-administration/access-roles.md) lists what each access role may do.

![Account menu of the local operator, open over the Notifications page, showing the workstation sign-in, the access roles Workbench operator and Local role design, No governance party mapped, My access and permissions, and Stop Role Studio](../images/macos/account-menu-local-operator.png)

*Figure: The account menu.*

![Permissions table of the local operator listing each permission with Yes or No and a note: promoting a candidate locally, importing data and generating outputs are granted, recording candidate and outlier decisions are not](../images/macos/my-access-permissions-table.png)

*Figure: Part of the permissions table on My access.*

![Annotated screenshot of the Permissions table on My access, with 4 numbered callouts that the list below the figure explains](../images/macos/my-access-permissions-table-annotated.png)

*Figure: Part of the Permissions table, annotated.*

1. Permissions: every permission in Role Studio.
2. Yes or No: whether the permission is granted.
3. Refusal: names the permission and your access roles.
4. granted: the permission is yours without restriction.

Related pages: [Access roles](../06-administration/access-roles.md), [Responsibilities](responsibilities.md), [Approvals and publication](approvals-and-publication.md).
