---
id: rs.04.my-work
title: My Work
part: 04-user-manual
edition: macos
status: accepted
acceptance: accepted
publish: true
doc_state: written
version: macOS 1.4.0
nav_order: 1
summary: Your outstanding decisions, validations and assignments.
---
# My Work

My Work is the inbox of Role Studio. It lists the decisions, validations and responsibilities that are yours in the current project, together with the role versions you have been assigned to work on. It never records a decision itself: each item opens the role, finding or register entry where the decision is made, and where Role Studio checks your authority before it records anything. The list is worked out again from the project's records every time you open the page, so it cannot fall out of date.

Open it from the sidebar under Home or with Command-1. On a Mac, Role Studio opens on My Work when it starts. Everyone who can sign in to a project sees the page, but each person sees only their own items.

![My Work page of the local operator in the fictional demonstration project: the note that the sign-in is not mapped to a governance party, tiles with 0 decisions due, 0 validations, 9 responsibility items and 0 assigned, and the list of register items such as vacancies to fill and ownerships to confirm](../images/macos/my-work-overview.png)

*Figure: My Work: what is waiting for you in the open project.*

![Annotated screenshot of the My Work page, with 4 numbered callouts that the list below the figure explains](../images/macos/my-work-overview-annotated.png)

*Figure: My Work, annotated.*

1. Whose items: the note at the top says whose items you are looking at.
2. Sign-in not mapped: on a Mac the local operator is not mapped to a governance party, so no decisions are listed; this is expected and needs no action.
3. Tiles: count your items by kind; choose a tile to show only that kind.
4. Open: each item opens the place where the decision is made.

## Before you start

Decision items come from the approval gates of business roles and from the governance register, and validations from the access findings, so the page fills only once the project has roles, register entries or imported access to compare. Decisions and validations are listed only when your sign-in is mapped to a governance party, as explained below.

## Whose work is shown

The note at the top of the page says whose items you are looking at: your governance party, and the business domains and applications that the governance register gives you. Gate decisions, validations and register items belong to a governance party, not to a sign-in, so they appear only when your sign-in is mapped to a party.

If your sign-in is not mapped, the page says "Your sign-in is not mapped to a governance party" and lists no decisions for you. The IAM Product Owner or an operator maps sign-ins to parties on Responsibilities. You cannot map your own sign-in; that would let you grant yourself decision rights. On a Mac the local operator is not mapped to a party, which is why the decision part of My Work stays empty there. The message also says to ask the IAM Product Owner to map your sign-in. On a Mac that advice does not apply: the local operator is the only sign-in, and the app does not let anyone map their own sign-in, so in the app the message is expected and you do not need to do anything about it. The desktop edition is for designing roles, and the formal decisions are taken by the accountable people, as described in [Role page: definition, versions and gate decisions](role-detail.md).

## The four kinds of item

The tiles at the top count your items by kind. Choose a tile to show only that kind, and choose it again, or Show all, to see everything. The filter only narrows your own list; it can never show someone else's work.

**Decisions due** are approval gates that your party is accountable for on a business role, sorted in gate order. Each item says what is needed, why it is yours (the accountable governance role, the domain and the register entry that resolves to you) and the role's current status. If you designed the role, the item says that you may not decide that gate: validation and approval must come from someone other than the designer.

**Validations** are access findings that you are the responsible validator for, grouped by application and kind of difference, such as "4 observed but not justified access differences". The item opens Access findings, where you record a resolution with a rationale.

**Responsibility items** are entries in the governance register that name your party, or that you maintain, and that still need action: a vacant responsibility needs an accountable party, a disputed one needs the dispute resolved, and a proposed one needs to be confirmed with evidence or disputed.

**Assigned to you** lists the role versions a Role Engineer assignment gives you. These are working notes about who is engineering a role. They grant no approval, governance or production authority. For an operator, the item names the readiness checks the role still fails, so you know what to work on next.

## Periodic reviews due

When the role versions in force are due or overdue for their periodic review, a separate list shows them with the date the review was due and how that date was derived: from the last completed approval, publication or review of the governed version and the review frequency approved with it. Due dates are evaluated on today's date, not on the project's evaluation date. The list is shown to the party accountable for the review and, for the whole project, to operators and the IAM Product Owner. The review itself is recorded on the role page by the accountable party.

## Role Engineer assignments

Operators and the IAM Product Owner see a table of every current role version with the engineer assigned to it. To assign or change the engineer:

1. Find the role in the Role Engineer assignments table.
2. Choose the engineer's governance party in the Engineer list.
3. Choose Assign. To remove the assignment, choose Clear.

The change is written to the audit trail. An assignment never adds or removes a decision item: the register alone decides who may decide a gate.

## What you should see

The note at the top starts with "Showing items for:" and names your governance party, or "your sign-in (not mapped to a governance party)", followed by your domains and applications. The four tiles give the counts, and the list below them is headed All your work with the number of items. When nothing is waiting, it reads "Nothing is waiting for you in" followed by the project name.

## Check it worked

After Assign in Role Engineer assignments, the page confirms "Engineer assigned to" with the role id and version, and the count in the table heading, for example "3 of 38 assigned", goes up by one. Clear confirms "Assignment cleared for" the role version, and an Assign that changes nothing reads "No change".

## If it fails

An Assign that reports "choose a role version" did not receive a valid role version; reload the page and assign again. When decisions you expect are missing, read the note at the top: an unmapped sign-in lists none, as explained under Whose work is shown. Other messages are explained in [Common errors](../08-operations-and-troubleshooting/common-errors.md).

Related pages: [Dashboard](dashboard.md), [Responsibilities (governance register)](responsibilities.md), [Approvals and publication readiness](approvals-and-publication.md), [Access findings (reconciliation)](access-findings.md).
