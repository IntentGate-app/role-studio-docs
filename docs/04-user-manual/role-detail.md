---
id: rs.04.role-detail
title: Role page: definition, versions and gate decisions
part: 04-user-manual
edition: macos
status: accepted
acceptance: accepted
publish: true
doc_state: written
version: macOS 1.4.0
nav_order: 4
summary: Editing a role, creating a new version and recording gate decisions.
---
# Role page: definition, versions and gate decisions

Each business role has its own page. It holds the role's definition, the eligibility rules and access profiles that make it up, the people who would hold it, its approval path and the full history of every change and decision. Open it from Business roles by choosing a role id, or with Open full details (Command-Down Arrow) in the side panel. The page always shows one version of the role; the version list at the top switches between versions.

![Role page of the fictional Accounts Payable Clerk role in status Requested, with the approval path from Initiate to Publish, the Record a decision form with the message that the local operator cannot record decisions, the decision history and the production readiness checks](../images/macos/role-detail-approval-path.png)

*Figure: The role page with its approval path.*

![Annotated screenshot of a role page, with 9 numbered callouts that the list below the figure explains](../images/macos/role-detail-approval-path-annotated.png)

*Figure: The role page, annotated.*

1. Role name and id: the heading of the role page.
2. Tier, assignment, domain and status: shown under the role's name.
3. RBAC mapping of this role: a link for people who may see it.
4. Approval path: the six steps with their state.
5. Record a decision: the form is shown disabled to the local operator.
6. Reason: why the local operator cannot record decisions.
7. Decision history: every decision on this version and whether it counts.
8. Production readiness: the eight readiness checks with Pass or Fail.
9. Publish to production: stays disabled until every check passes.

## The heading

Under the role's name and id the page shows the business purpose, the tier with its label, the assignment method, the domain and the status, followed by the time limit and JIT setting for specialist roles. A role that was created from a mining candidate says so. A second line shows the lifecycle stage, when the periodic review of this version is due and on what basis, which version is in force if it is not this one, and the implementation evidence that has been recorded. Links lead to the access findings for this role and to its RBAC mapping, for people who may see them.

## Approval path and decisions (macOS)

On a Mac the page shows the approval summary directly under the heading. The approval path lists the six steps a role takes, Initiate, Discover, Design, Validate, Approve and Publish, each with its state: Passed or Returned by the last decision that counts, History only when decisions exist but none of them count, Not started, or Blocked for Publish while a readiness check fails. The seventh step, Review, follows once the role is in use.

Who decides each step is listed beside the path. In Role Studio's framework the Business Authority Owner decides Initiate, Approve and Review, the Role Owner decides Discover, Design and Publish, and the Risk and Compliance Owner decides Validate. Responsibilities links to the governance register, where those governance roles are bound to named people for each domain.

The Record a decision form has a gate, an outcome (Pass, Fail, Approved, Rejected, ReturnForRevision or Opened), an evidence reference from an approved system, such as an ITSM change number, the evidence's SHA-256, a package id for Publish, and notes. Role Studio decides whether a decision counts when you submit it, not the form. It checks that you are mapped to the governance party the register makes accountable for that gate in this domain, that the gates are taken in order, and that the person who designed this version is not the one validating or approving it.

The local operator of the macOS edition cannot record decisions. The form is shown disabled with the reason: on this computer you design and promote roles, but formal approval requires an authorized approver other than you. Until that approver decides, the role stays Requested and publishing stays closed. This is deliberate: a role model approved by its own designer would not be evidence of anything.

Decision history lists every decision on this version, newest first, with the gate, the outcome, the governance role it was recorded for, the date and whether it counts towards approval. A decision that does not count says why: imported without a signed-in decision maker, segregation of duties, out of order, not the accountable role, not authorised in the register, or design checks failing. Decisions that arrived in an imported Design Workbook are kept as history only. The link beside the heading reports whether the decision log's hash chain is intact and opens the audit trail.

Production readiness lists the eight readiness checks with Pass, Fail or Not applicable and the detail of each: approved through every gate, no blocking segregation-of-duties finding, reconciliation within tolerance, governance owners in place, validation and approval evidence verified, all entitlements in the catalogue, tier and assignment method consistent, and no blocking design issue. The Publish to production button stays disabled, with the number of failing checks, until every check passes. Approval is not production readiness.

An evidence reference and hash are recorded as pending verification. A production approval needs the evidence to be verified by an approved evidence system that your organisation has connected to Role Studio.

## Change the definition

A version can be edited while it is Requested, Draft, In Design or Rejected. Once a version has been submitted it is governed and immutable, and the page says so with a Create version button. To change a governed role:

1. Choose Create version n, where n is the next version number. Role Studio copies the role, its job functions, eligibility rules and profile links into the new version, in status Requested, and the gates start again.
2. Make your changes on the new version.

People who may edit the role (operators, and business role owners in their domain) can expand Edit role definition and change the name, tier, assignment, business purpose, description, justification for automatic assignment, time limit, JIT, risk and the review frequency in months. Choose Save. If someone else saved the role after you opened the page, your save is refused with a message that starts "Conflict - nothing was saved" and nothing is overwritten. Reload the page, check the other change and make yours again.

## Eligibility rules and access profiles

The eligibility table lists the rules of this version with their group, attribute, operator and value; [Eligibility](eligibility.md) explains how they are evaluated. While the version is editable you can add a rule (group, attribute, operator, value, then Add rule) and remove one with remove.

The access profiles list shows the profiles this version links. Link profile adds one from the profiles that exist, and unlink removes one. Above the lists, the five-level model shows how the role is built, from job functions through the role and its profiles to its entitlements and their fine-grained permissions, and the entitlement table lists each entitlement with the profile it comes from, whether it is mandatory and how many nested entitlements and permissions it expands to.

## Accountability, findings and history

Accountable actors lists the people the governance register resolves for this role's responsibilities, including the application owners concerned, and any responsibility that blocks production. Below it the page lists the role's gate history, the segregation-of-duties findings that involve it, its design issues, and the authenticated decision log with the party, the governance role acted as, the signed-in person, the time, the evidence reference and the record hash.

Version history shows every change to the role, its eligibility rules and job functions, its profile links and the profiles it uses, field by field, 50 changes to a page, with newer and older links. With more than one version, Compare versions shows the differences between any two versions, including the effective entitlements.

Holders lists the people who would hold the role and on what basis. Person-level holders are visible only to the role's owners, HR, the IAM Product Owner and operators.

Related pages: [Business roles](business-roles.md), [Approvals and publication readiness](approvals-and-publication.md), [Eligibility](eligibility.md), [Access profiles](access-profiles.md), [Responsibilities (governance register)](responsibilities.md).
