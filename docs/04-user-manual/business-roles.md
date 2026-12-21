---
id: rs.04.business-roles
title: Business roles
part: 04-user-manual
edition: macos
status: accepted
acceptance: accepted
publish: true
doc_state: written
version: macOS 1.4.0
nav_order: 3
summary: The business role catalogue: browsing, filtering and creating draft roles.
---
# Business roles

Business roles is the catalogue of the roles you are designing: what each role is for, who should hold it, how it is granted and where it stands on its way to approval. It is the page role engineers spend most of their time on, and the page business owners use to see the roles in their domain. Open it from the sidebar under Roles or with Command-3. Every access role can see it.

A business role in Role Studio is defined in business terms and grants access only through the access profiles linked to it. Each role belongs to one business domain, such as finance or manufacturing, because the accountable owners are resolved per domain in the governance register. Each role also has a tier and an assignment method, which together say how people receive it:

| Tier | Meaning | Assignment |
|---|---|---|
| T1 General Birthright | Access everyone in scope receives, such as e-mail and the intranet | Automatic only |
| T2 Organizational Birthright | Access derived from where a person works: organisation unit, legal entity, location or country | Automatic only |
| T3 Functional Business Role | Access tied to a job, usually through the job function | Automatic, with a written justification, or on demand |
| T4 Specialist Role | Specialist or sensitive access | On demand only, with a time limit (TTL) or just-in-time (JIT) |

Tiers classify roles; they do not decide which access wins when a person holds several roles. [Birthright access](birthright-access.md) explains how T1 and T2 roles are granted, and [Eligibility](eligibility.md) how eligibility rules decide who holds a role.

![Business role catalogue of the fictional demonstration project, with search, tier and domain filters and 38 roles listed with tier, domain, assignment, risk, holders and the status Requested](../images/macos/business-roles-catalogue.png)

*Figure: The business roles catalogue.*

![Business role catalogue with the fictional Accounts Payable Clerk role selected; the side panel shows its tier, domain, assignment, holders, review frequency, two access profiles and its gate history](../images/macos/business-roles-side-panel.png)

*Figure: A selected role opens a summary panel on the right.*

![Annotated screenshot of the Business roles page with a role selected, with 9 numbered callouts that the list below the figure explains](../images/macos/business-roles-side-panel-annotated.png)

*Figure: Business roles with a role selected, annotated.*

1. Search: finds roles by role id, name or job function.
2. Tier and Domain: narrow the list.
3. Filter: applies Tier and Domain.
4. RBAC mapping: follows every role through its profiles and applications to the entitlements.
5. Columns: the column chooser adds more columns to the table.
6. Selected row: opens the side panel.
7. Side panel: the role's name, purpose, status, profiles and gate history.
8. Open full details: opens the role's own page.
9. New business role: expand it to create a draft role.

## Find a role

The search field finds roles by role id, name or job function. Tier and Domain narrow the list; choose Filter to apply them. The table shows, for each role, its role id, name, tier, domain, assignment method, risk, the number of intended holders and its status. The column chooser adds the lifecycle stage, whether the role is governance-ready, who may request it, its profiles, the number of entitlements, what is blocking it, its periodic review and its implementation evidence. Columns can be sorted by choosing their heading.

A role is governance-ready when the governance register resolves a confirmed owner for each of the three accountabilities it requires, for the role's business domain or the role itself on today's date: Business Role Owner, Business Authority Owner and Risk & Compliance. If any of them is proposed, disputed, vacant, missing or in conflict, the role is not governance-ready and the Blocking column names which. Governance-ready is about ownership only; it is not approval and not production readiness. The Dashboard and [Responsibilities](responsibilities.md) count how many roles are governance-ready.

Select a row to open the side panel: the role's name and business purpose, its status and whether it is governance-ready, its tier, domain, assignment, holders, risk and review frequency, the access profiles it links and its gate history. Open full details opens the role's own page, described in [Role page: definition, versions and gate decisions](role-detail.md). The table can be used from the keyboard: the arrow keys move the selection, Return opens the side panel, Command-Down Arrow opens the role page and Escape closes the panel.

Status is never typed in. Role Studio derives it from the authenticated gate decisions recorded for the role version: Requested, Draft, In Design, Submitted, Validated, Approved, Published or Under Review, and Rejected, Suspended or Retired when a role leaves that path. Holders are worked out too: for an automatic role, from its eligibility rules and the HR data on the project's evaluation date; for an on-demand role, from the imported evidence of approved assignments.

People who may see the RBAC mapping get a link above the table to RBAC mapping, which follows every role through its profiles and applications to the entitlements. See [RBAC mapping](rbac-mapping.md).

## Create a draft role

Workbench operators can create roles in any domain, and business role owners in the domains the register gives them. Role engineering often starts from a mining candidate instead, which is described in [Promote a mining candidate to a draft role](promote-a-candidate.md).

1. Expand New business role (draft) below the table.
2. Enter a role id that starts with `ROLE-`, such as `ROLE-T3-PROD-PLANNER`. Role Studio stores it in capitals; letters, digits and hyphens are allowed.
3. Enter a name, such as "Production Planner".
4. Choose the tier and the assignment method. The form refuses combinations the tier does not allow.
5. Enter the business domain, such as `MFG`. Operators can type a new domain or pick one the project already knows; role owners choose from their own domains.
6. Enter the business purpose in a sentence a business owner would recognise, such as "Plan production orders and capacity for one plant".
7. For an automatic T3 role, enter the justification for granting it automatically. For a T4 role, enter a time limit in days, set JIT to yes, or both.
8. Choose the risk (Low, Medium or High).
9. Choose Create draft role.

A new role starts in status Requested. The next step, Initiate, is decided by the Business Authority Owner of the domain. Until the role passes its gates it is a design, and nothing about it reaches any target system.

If a field is wrong, nothing is saved and the message at the top of the page starts with "Refused:" and names each problem, for example "role id must look like ROLE-XXX (upper case, digits, dashes)", "T2 allows Automatic assignment only", "business domain is required (owners are resolved per domain)", "T4 roles need a TTL or JIT" or "automatic T3 assignment needs a justification".

## Design issues and governance findings

After every import, Role Studio checks the design against the new data. When the import history links to the design issues, the page lists them below the table: eligibility values or job functions that no longer exist in the HR reference data, entitlements missing from the catalogue or held in quarantine, and owners that no longer resolve in the register. Each issue links to the role or profile concerned.

Governance findings on decisions lists recorded decisions that Role Studio did not count, with the reason, such as a decision taken out of order, by someone who is not the accountable party, or by the role's designer.

Related pages: [Role page: definition, versions and gate decisions](role-detail.md), [Access profiles](access-profiles.md), [Eligibility](eligibility.md), [Approvals and publication readiness](approvals-and-publication.md).
