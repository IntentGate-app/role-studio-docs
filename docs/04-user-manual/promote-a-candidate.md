---
id: rs.04.promote-a-candidate
title: Promote a mining candidate to a draft role
part: 04-user-manual
edition: macos
status: accepted
acceptance: accepted
publish: true
doc_state: written
version: macOS 1.4.0
nav_order: 10
summary: Turning a recommendation into a draft role, and the rules that refuse it.
---
# Promote a mining candidate to a draft role

A mining candidate shows a group of people who already share the same access. When that group is a sensible business role, you promote the candidate: Role Studio creates a new business role version in status Requested, with the candidate's evidence recorded as its provenance. Promotion is role engineering, not approval. The new role passes the approval gates like any other role, starting with Initiate by the Business Authority Owner of its domain.

## Before you start

Open the candidate from the current run on [Role mining](role-mining.md). Have a role id ready that starts with `ROLE-` and is not yet used in the project, together with a name and a business purpose: the form does not accept a promotion without them. The business domain must be one the project already knows; Promote the candidate, below, explains how a new project gets its first domain.

On a Mac the local operator promotes.

## The candidate page

Open a candidate from Role mining with Open full details, or by its candidate id. The page shows the candidate's rank, number of members and entitlements, coverage gain, attribute purity and over-provisioning, and then explains why it is recommended: the mining method, the suggested tier, the anchor and the size of the anchor population, the number of members, coverage, purity, over-provisioning, stability, the highest overlap with an existing role and with another candidate, any internal segregation-of-duties conflict, any sensitive entitlements and the score. Below that it lists the entitlements with their application, name, type and sensitivity, and the members. Person-level member data is shown only to operators, HR and the IAM Product Owner; others see the number of members.

Mining runs again whenever the data changes. If a candidate is no longer part of the current run, its page says so and points back to the list.

## Promote the candidate

Who may promote depends on the edition.

On a Mac, where there is one user, the local operator promotes candidates with the form Promote to a local design role (this computer), into one of the business domains the project already knows from its roles or its governance register. If the project knows no domain yet, the form is not offered, and the candidate page reads "Only the Business Role Owner of a domain can promote a candidate into that domain. Candidates remain recommendations until then." A new project knows no domain until it has a role or a register entry; a business unit in the HR data does not count here. To give the project its first domain, open Business roles, expand New business role (draft), type the domain under Business domain, for example `MFG`, fill in the other fields and choose Create draft role (see [Create a draft role](business-roles.md#create-a-draft-role)). Then open the candidate again: the form offers that domain.

1. On the candidate page, expand the promotion form.
2. Enter a role id that starts with `ROLE-`, such as `ROLE-T3-QA-INSPECTOR`, and a name, such as "Quality Inspector".
3. Choose the business domain.
4. Enter the business purpose.
5. Check the tier. It is preset to the tier the candidate suggests; change it if your design says otherwise.
6. Choose the assignment method. It is preset to OnDemand. For an automatic tier 3 role, enter the justification.
7. If the candidate overlaps an existing role and you have decided that a separate role is still right, set Acknowledge overlap to yes.
8. Choose Create draft role, or Create local design role on a Mac.

The new role starts in status Requested. Role Studio reuses an existing access profile when one already holds exactly the candidate's entitlements for an application, and otherwise creates the profiles the role needs. The role's page states that it came from the mined candidate.

A candidate from HR-driven mining (see [Role mining](role-mining.md#top-down-hr-driven-mining)) is different, because it proposes who could be eligible and says nothing about access. Promoting it creates a draft business role in status Requested with the proposed eligibility rule and no access profile, and its scope note begins with the label "HR-only proposal: eligibility criteria only, not validated access". Until validated access is designed for it, the role shows the design blocker DS-031, cannot reach production status, creates no intended assignments and is left out of every export.

On a Mac the confirmation reads "Local design role … created from the candidate (status Requested). This is not an approval: formal approval is pending and needs an authorized approver other than you, starting with Initiate by the Business Authority Owner". If the role was created but its promotion records could not all be written, Role Studio says so and asks you to repeat the same promotion with the same candidate, role id and domain, which completes the records without creating a second role.

## What you should see

After Create local design role, or Create draft role, the candidate page opens again with the confirmation at the top. Under Review, the review status line now reads "promoted to draft role" followed by the role id, which links to the new role.

## Check it worked

Choose the role id. The role's page shows the new version in status Requested, and the role is listed on [Business roles](business-roles.md). On a Mac the promotion is also in the audit trail: on [Audit trail](audit-trail.md), enter `candidate.promote` under Action starts with and choose Filter, and the newest event names the candidate. A second promotion of the same candidate is refused, with a message that names the role it was already promoted to.

## When promotion is refused

Role Studio checks the promotion before it writes anything. The message starts with "Refused:" and names each problem. A promotion is refused when the role id or another field is invalid in the same way as on Business roles, when the role id already exists, when the candidate combines conflicting functions and so cannot become a role definition as mined, when the candidate was already promoted (the message names the role), when an existing role already grants exactly the same entitlements, when the candidate overlaps an existing role and the overlap has not been acknowledged, and when an entitlement of the candidate is not in the imported catalogue. Sensitive entitlements do not stop a promotion; they are reported as a note. Messages that begin with "Not authorized:" or "Conflict - nothing was saved:" are explained in [Common errors](../08-operations-and-troubleshooting/common-errors.md).

Related pages: [Role mining](role-mining.md), [Business roles](business-roles.md), [Role page: definition, versions and gate decisions](role-detail.md), [Approvals and publication readiness](approvals-and-publication.md).
