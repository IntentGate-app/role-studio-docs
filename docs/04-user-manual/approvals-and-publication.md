---
id: rs.04.approvals-and-publication
title: Approvals and publication readiness
part: 04-user-manual
edition: macos
status: accepted
acceptance: accepted
publish: true
doc_state: written
version: macOS 1.4.0
nav_order: 15
summary: The gate path from request to publication, who may decide each gate and why typed approvals do not count.
---
# Approvals and publication readiness

Every business role in Role Studio passes a fixed approval path before it can be published, and every decision on that path is recorded with who made it, in which governance role, on which evidence. This page explains the path, who may decide each step, which decisions count, and why approval alone does not make a role production-ready. The decisions themselves are recorded on each role's page; see [Role page: definition, versions and gate decisions](role-detail.md).

## The approval path

| Step | Decided by | Positive outcome | Role status afterwards |
|---|---|---|---|
| Initiate | Business Authority Owner | Approved | Draft |
| Discover | Role Owner | Pass | In Design |
| Design | Role Owner | Pass | Submitted |
| Validate | Risk and Compliance Owner | Pass | Validated |
| Approve | Business Authority Owner | Approved | Approved |
| Publish | Role Owner | Pass | Published |
| Review | Business Authority Owner | Pass or Opened | Under Review |

A new role, or a new version of a role, starts in status Requested. The steps are taken in order. Negative outcomes are Fail, Rejected and ReturnForRevision. The Business Authority Owner also decides whether a published role is suspended, reinstated or retired.

Who fills each governance role is not set in the role itself. Role Studio resolves it from the governance register for the role's business domain, so the Role Owner of a finance role and of a manufacturing role can be different people. See [Responsibilities (governance register)](responsibilities.md).

## Which decisions count

Role Studio counts a decision only when all of these hold. The decision was recorded by a signed-in person. That person's sign-in is mapped to a governance party, and the register resolves that party as accountable for this step in this domain, or as its named substitute within the substitution period. The steps before it have been passed. The person did not design this version of the role, for the Validate and Approve steps. The design checks the step depends on pass.

A decision that does not meet these conditions is still kept, as history, with the reason it does not count: imported without a signed-in decision maker, segregation of duties, out of order, not the accountable role, not authorised in the register, or design checks failing. Approvals typed into a Design Workbook, or arriving in an imported spreadsheet, are kept as history only. An "approved" column in Excel never approves a role.

If a gate stays open although a decision was recorded, open the role page: it lists the decision with the reason it does not count, such as out of order or not the accountable role, and it shows who decides the step.

A decision by a party whose register entry is still proposed rather than confirmed counts provisionally. Provisional decisions block production publication until the owner is confirmed.

Every recorded decision goes into an append-only decision log in which each record is chained to the previous one by its hash. The role page and the audit trail report whether the chain is intact, so a record that was altered, removed or reordered afterwards is detected.

## Evidence

A decision can carry an evidence reference from an approved system, such as the number of a change in your ITSM system, and the SHA-256 of that evidence. When it is recorded, the evidence is pending verification. For a production approval the evidence has to be verified by an approved evidence system that your organisation has connected to Role Studio. Operators and the IAM Product Owner run the verification with Verify evidence on Reports and publishing.

As long as no approved evidence system is connected, no evidence can be verified and production publication fails closed: the Dashboard and the role pages say so, and no role becomes production-ready. Design, ownership, validation and approval work continue in the meantime; only the last check stays open.

## Production readiness and publication

A role becomes production-ready only when it passes every readiness check, not just the gates. The checks are: approved through every gate; no blocking segregation-of-duties finding; reconciliation within tolerance; governance owners in place; validation and approval evidence verified; all entitlements in the catalogue; tier and assignment method consistent; and no blocking design issue. Each role page lists the checks with Pass, Fail or Not applicable, and the Dashboard counts the roles failing each one.

Publication means handing the roles to the identity governance platform that will provision them. On Reports and publishing, an operator builds the vendor-neutral IGA package with either all current roles, as a draft package for review, or production-ready roles only. Only roles that pass every readiness check can be in a production package. The Publish step is then recorded on each role, with the package id, by its Role Owner. See [Reports and publishing](reports-and-publishing.md).

Each governed role version has a review frequency in months, set on the role page (12 by default). Role Studio derives when the next review is due from the last completed approval, publication or review of that version, and shows due and overdue reviews on My Work. Due dates are evaluated on today's date. The review is recorded as the Review step on the role page by the Business Authority Owner.

## Decisions on a Mac

On a Mac the local operator designs roles and promotes candidates but does not record gate decisions: the sign-in is not mapped to a governance party, and it cannot map itself. The role page shows the approval path, the readiness checks and who decides each step, with the decision form disabled and the reason stated. Decisions present in a Design Workbook that is applied on the Mac are kept as history only and do not count.

Related pages: [Role page: definition, versions and gate decisions](role-detail.md), [Responsibilities (governance register)](responsibilities.md), [My Work](my-work.md), [Audit trail](audit-trail.md).
