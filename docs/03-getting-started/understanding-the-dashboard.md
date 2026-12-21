---
id: rs.03.understanding-the-dashboard
title: Understand the dashboard
part: 03-getting-started
edition: macos
status: accepted
acceptance: accepted
publish: true
doc_state: written
version: macOS 1.4.0
nav_order: 6
summary: How the dashboard reports progress on the four capabilities and what blocks production publication.
---
# Understand the dashboard

The Dashboard answers one question for the whole project: how far is the role model, and what stands between it and production? Open it from the sidebar under Home or with Command-2. In an empty project it shows the first steps instead; see [Try Role Studio with demonstration data](demonstration-data.md).

![Dashboard of a new project headed Northwind Appliances demo is empty, before any data was imported, with step 1 Import extracts, step 2 Map responsibilities and the button to load the fictional demonstration data](../images/macos/dashboard-empty-project.png)

*Figure: The dashboard of a new project. Every figure is empty until the first import.*

## Role lifecycle and what blocks production

The top of the page counts the business roles by where they stand. The groups are, in the product's own words: draft or requested; awaiting review (submitted for validation or validated, awaiting approval); approved, could not verify (the approval evidence has not been verified by an approved evidence system); approved, not production-ready (verified evidence, but other production checks still fail); production-ready (passes every production readiness check); and rejected, suspended or retired.

The distinction between approved and production-ready matters. A role can have every approval it needs and still not be ready for an identity governance platform, for example because its owners are not confirmed or because people hold access that the role cannot explain. What blocks production lists the readiness checks with the number of roles that fail each one. A role can fail several. The checks are:

| Check | A role fails it when |
|---|---|
| Governance gates | its approval gates are not yet complete |
| Segregation of duties | it has a blocking segregation-of-duties conflict |
| Reconciliation | open access differences remain |
| Owners | its accountable owners are not confirmed |
| Evidence | its approval evidence has not been verified |
| References | entitlements it uses are missing from the catalogue |
| Tier | its tier and assignment rules are not met |
| Design | it has blocking design issues |

Unverified evidence is shown in red because it is not a modelling issue: it needs an approved evidence system, an external prerequisite that your organisation provides. Until such a system is connected, production publication fails closed, and the Dashboard says so: no role can be published as production-ready while its approval evidence cannot be verified. Design, ownership and reconciliation work can and should continue in the meantime.

## The four capabilities

Below the lifecycle, one panel per capability shows its own state, and each panel works on its own.

Role engineering shows the number of business roles, how many people are covered by roles, how many hold two or more, the number of intended assignments and the design blockers. Role mining shows the candidates (recommendations only), how many are selected for review, the population analysed, the outlier findings and the limitations. Reconciliation shows the role-model coverage and splits observed access into expected and observed, observed but not justified, and required but missing, with the number still unresolved. It needs both intended and observed access. Governance shows role-governance accountability and identity lifecycle (joiner, mover, leaver) accountability, the number of roles that are governance-ready, and the responsibilities that are unassigned, conflicting or unconfirmed.

A data strip summarises the identities, entitlements and account assignments in the project, the data confidence and the number of quarantined rows, with a link to Data quality.

## Decisions and reports for you

If decisions are waiting for you, or for the governance register as a whole, the Dashboard lists them with a link to the object where the decision is recorded. An item on the Dashboard never records a decision itself; you decide on the role or finding it opens. My Work shows the same items in full; see [My Work](../04-user-manual/my-work.md).

The detailed readiness of each role is on [Business roles](../04-user-manual/business-roles.md) and on each role's page. For management reporting, the readiness dashboard workbook on [Reports and publishing](../04-user-manual/reports-and-publishing.md) contains the same figures.
