---
id: rs.04.responsibilities
title: Responsibilities (governance register)
part: 04-user-manual
edition: macos
status: accepted
acceptance: accepted
publish: true
doc_state: written
version: macOS 1.4.0
nav_order: 14
summary: Naming accountable owners per domain, application and role, and mapping sign-ins to governance parties.
---
# Responsibilities (governance register)

Responsibilities is where an organisation says who is accountable for what. Every approval gate, every validation of an access finding and every periodic review in Role Studio is decided by a governance role, such as the Business Authority Owner or the Application Owner, and the governance register on this page binds those governance roles to named parties for each business domain, application or role. Role Studio resolves every decision against this register. A person who is not named here cannot decide, whatever their job title.

This part of Role Studio works without any HR or access data. Many organisations start here, because a role model without confirmed owners cannot be approved, and naming owners usually takes longer than designing roles.

Open the page from the sidebar under Assurance. Every access role can see it. Workbench operators and the IAM Product Owner maintain the register, the parties and the mapping of sign-ins to parties.

![Governance responsibility mapping page with fictional demonstration data: accountability figures (76.4% role governance, 69.2% JMLR, 3 unassigned, 5 conflicting, 9 unconfirmed), the Activity coverage filters, and a table of activities with their governance role and resolution](../images/macos/responsibilities-governance-mapping.png)

*Figure: Governance responsibility mapping.*

![Annotated screenshot of the Responsibilities page, with 4 numbered callouts that the list below the figure explains](../images/macos/responsibilities-governance-mapping-annotated.png)

*Figure: Governance responsibility mapping, annotated.*

1. Accountability figures: calculated from the activity coverage table.
2. Activity coverage: one row per activity, governance role and scope.
3. Filter: by process, domain, responsibility space, actor and what to show.
4. Status: Confirmed, Proposed, Vacant, Disputed, Missing or in conflict.

## How the register works

The framework behind Role Studio defines the governance roles and the activities each one is responsible, accountable, consulted or informed for, in two processes: role governance (the approval gates of a business role) and the identity lifecycle (joiner, mover, leaver and rejoiner). Each governance role belongs to a responsibility space, such as the HR space, the business authority space or the access and entitlement space. These definitions are loaded unchanged; what you maintain is who fills each governance role.

A register entry binds a governance role to a party for a scope: the whole organisation, one business domain, one application or one role. Each entry has a status:

| Status | Counts for decisions? |
|---|---|
| Confirmed | Yes. Confirming needs an evidence reference, such as the minutes or ticket in which the person accepted the responsibility |
| Proposed | Provisionally. The decision counts, but it is marked provisional, and the role cannot become production-ready until the entry is confirmed |
| Vacant | No. Nobody holds the responsibility |
| Disputed | Provisionally, as for Proposed. The proposed party does not accept it, or two parties claim it |
| Retired | No. The entry is no longer in use |

If no current entry applies, the responsibility is missing, and if the register resolves two different parties for the same responsibility and scope, it is a conflict. Decisions do not count in either case. When you record a new gate decision in Role Studio, your entry must be confirmed, otherwise the decision is refused. A decision already on record whose decider resolves to a proposed or disputed entry counts provisionally, as described above.

Proposed, disputed, vacant, missing or conflicting accountability is shown on this page and on the Dashboard, and it blocks the roles concerned from becoming production-ready.

## How the accountability figures are calculated

The figures at the top of the page come from the activity coverage table. Each row of that table is one activity of the framework, one governance role that the framework makes responsible, accountable, consulted or informed for it, and one scope: the whole organisation or a business domain. For a governance role that is assigned per business domain, the organisation-wide row is not counted. Role-governance accountability takes the rows of the role governance process in which the governance role is accountable, and gives the percentage of them that the register resolves to a confirmed entry, rounded to one decimal. For the Application Owner, entries made per application also count. Identity lifecycle (JMLR) accountability is calculated the same way for the joiner, mover, leaver and rejoiner activities, over the organisation-wide level and the domains that have identity lifecycle entries. A proposed, disputed, vacant, missing or conflicting row lowers the figure. The figure is shown as a warning until it reaches 100%.

## Maintain the register

The page shows activity coverage (filtered by process, domain, responsibility space, actor and what to show), the outstanding decisions, the accountability resolved for each role by domain and application scope, and the current version of every register entry.

To add or change an entry:

1. In the register form, choose the governance role, the process and the activity.
2. Choose the scope and enter the domain, or the application or role id, that it applies to, such as `MFG` for the manufacturing domain.
3. Choose the party.
4. Choose the status. To confirm, enter the evidence reference.
5. Optionally enter the decision authority, limits, a substitute and the date until which the substitute may act, such as `2026-12-31`, and a note.
6. Choose Save as new version.

Every change is saved as a new version; the previous version stays in the history. If someone changed the entry after you opened the form, the save is refused as a conflict and nothing is overwritten.

## Governance parties

Parties are the people, teams and functions that can hold responsibilities. To add one, enter a party id such as `PTY-ROLE-OWNER-MFG`, a name, a type and optionally an external reference, and choose Add party. Add a party when a new owner, reviewer or team takes part.

A party is never deleted, because its decisions and history keep referring to it. When its responsibilities have moved to someone else, choose Deactivate. You cannot deactivate the party you are mapped to yourself.

## Map sign-ins to parties

A signed-in person exercises governance authority only through the party their sign-in is mapped to. Operators and the IAM Product Owner maintain the mapping under identity mapping: enter the sign-in subject and tenant exactly as they are shown on the person's My access page, choose the party, enter the approval evidence for the mapping and choose Map principal. Every mapping is audited.

Nobody can map their own sign-in. That would let a person give themselves decision rights, and Role Studio refuses it at the point of action. On a Mac this means the local operator stays unmapped, so gate decisions and validations are not listed for that sign-in on My Work.

The register integrity section reports problems in the register itself, such as conflicting entries, and the actors and responsibility spaces sections list who holds what.

As an example, at a manufacturer the IAM Product Owner proposes the head of production as Business Authority Owner for the domain `MFG`, records the meeting in which the head of production accepted the role as evidence and confirms the entry. The SAP basis lead becomes the Application Owner for the SAP production system.

Related pages: [My Work](my-work.md), [Approvals and publication readiness](approvals-and-publication.md), [Access findings (reconciliation)](access-findings.md), [My access](my-access.md).
