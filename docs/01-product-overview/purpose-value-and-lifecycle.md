---
id: rs.01.purpose-value-and-lifecycle
title: Purpose, value and operating lifecycle
part: 01-product-overview
edition: macos
status: accepted
acceptance: accepted
publish: true
doc_state: written
version: macOS 1.4.0
nav_order: 5
summary: What Role Studio is for: the problems it addresses, the work it supports and the recurring cycle it fits into.
---
# Purpose, value and operating lifecycle

Role Studio is where an organisation designs, tests and documents who should have which access, and why. This page explains what that is for: the problems it addresses, the work it supports, and how it fits into the recurring cycle of identity and access management rather than a one-off project. Every capability named here is described on its own page.

## Role engineering as a system of design

Most organisations grant access one request at a time, and over the years the result becomes hard to explain: people hold access nobody can justify, and nobody can say who should approve what. Role engineering replaces that with a designed model. Business roles describe what groups of people need, access profiles bundle the access of one application, and eligibility rules say who receives an automatic role. Role Studio provides the four-tier structure for this model (general and organisational birthright, functional business roles, specialist roles), the pages to build it, and the checks that keep it consistent.

Role Studio is a system of design, not a system of execution. It holds the intended access model with its versions, decisions and evidence, while the identity governance platform and the applications keep doing the provisioning. The model is handed over as a vendor-neutral IGA package, and every change is recorded in an append-only audit trail. Because the design lives in one place, it can be reviewed, approved and compared with reality before anything changes in production.

## Readiness and independent assessment

Before an identity governance platform is introduced or extended, Role Studio shows whether the organisation is ready for it. Data quality checks expose HR data that cannot support eligibility and accounts that cannot be matched to people. The governance register shows which roles and applications have no accountable owner. The readiness checks show, role by role, what still blocks production: missing approvals, unverified evidence, open access differences or conflicts.

Consultants and internal audit teams use Role Studio to assess an organisation's access without changing anything in its systems. Extracts are imported read-only and kept with their checksums, so every finding can be traced to the data it came from. Role mining shows the access patterns that exist, access findings show where actual access departs from the intended model, and segregation of duties analysis shows conflicting access. The Excel reports present the results to the people who must act on them.

## Optimisation, transformation and integration

A role model is never finished. People move, applications change, and roles drift from what people need. Each new extract is imported over the previous one, and the access comparison, role mining and conflict analysis are run again against the same model. Periodic review dates are tracked for every approved role, and a role is changed by creating a new version that goes through the approval gates again.

When an organisation replaces its identity governance platform, consolidates applications or reorganises, Role Studio is the place to prepare the new model. Lifecycle simulation shows what the design would grant or remove for joiners, movers, leavers and organisational changes before anything is configured, and the IGA package gives the implementation team a complete, versioned definition to build from.

Role Studio does not depend on one identity platform or one HR system. It reads HR, directory, application and SAP extracts in documented formats, and it writes Excel reports and a vendor-neutral JSON package. SAP roles, Microsoft Entra ID groups and application entitlements are handled in the same model.

## Recurring activities and measurable value

Role Studio supports a recurring cycle:

1. Import the latest HR and access extracts and resolve data quality issues with their owners.
2. Run role mining and the access comparison, and review candidates, outliers and findings.
3. Adjust roles, profiles and eligibility rules, and simulate their effect.
4. Collect decisions from the accountable owners and record the evidence.
5. Hand over the approved model and generate the reports for each audience.
6. Repeat on the next extract, and at each role's periodic review date.

The value can be measured in Role Studio itself: the share of observed access that the model explains, the number of findings and conflicts and how they change between runs, the number of roles with confirmed owners, and how many roles pass the readiness checks.

Related pages: [What Role Studio is](what-is-role-studio.md), [Run your first role analysis](../03-getting-started/first-role-analysis.md), [Known limitations](../10-release-documentation/known-limitations.md).
