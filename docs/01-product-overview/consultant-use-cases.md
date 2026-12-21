---
id: rs.01.consultant-use-cases
title: Practical use cases for IAM consultants
part: 01-product-overview
edition: macos
status: accepted
acceptance: accepted
publish: true
doc_state: written
version: 1.4.0
nav_order: 19
summary: How an IAM consultant uses Role Studio macOS on a customer engagement, with each use case mapped to the function and page that does it.
topics: use cases, consultant, engagement, deliverables
---
# Practical use cases for IAM consultants

An IAM consultant who starts a new customer engagement usually receives a set of extracts: HR data on thousands of people, account and entitlement lists from hundreds of applications, and SAP role exports. This page describes the work a consultant can carry out on that data with Role Studio macOS, on their own Mac and without installing infrastructure or connecting to the customer's systems. Each use case names the function that does the work and the page that explains it.

## The use cases

| Use case | What Role Studio macOS does | Where it is described |
|---|---|---|
| Analyse workforce and access data | Recognises what each CSV or Excel extract contains, checks every row, quarantines the rows it cannot trust and keeps the original file with its checksum. Matches accounts to people, and the dashboard summarises the size and confidence of the imported data | [Imports](../04-user-manual/imports.md), [Import your first HR and access data](../03-getting-started/import-your-first-data.md), [Matching accounts to people](../05-integration-guide/account-correlation.md), [Dashboard](../04-user-manual/dashboard.md) |
| Discover potential business roles through role mining | Finds groups of people who share access, anchored on an HR attribute such as job function or organisation unit, and explains every candidate. A candidate can be turned into a draft role | [Role mining](../04-user-manual/role-mining.md), [Run your first role analysis](../03-getting-started/first-role-analysis.md), [Promote a mining candidate to a draft role](../04-user-manual/promote-a-candidate.md) |
| Identify excessive and unjustified access | Lists access that people hold but that no role, approved assignment or exception explains, outliers whose privileged or potentially excessive access differs from their peers, and sensitive entitlements with how each should be treated | [Access findings](../04-user-manual/access-findings.md), [Role mining](../04-user-manual/role-mining.md) |
| Detect segregation of duties conflicts | Checks the project's segregation of duties rules on single roles, on combinations of roles, on the access people hold today and on accounts not attributed to a person | [Segregation of duties](../04-user-manual/segregation-of-duties.md) |
| Design and validate RBAC models | Supports business roles in four tiers, access profiles per application, eligibility rules and birthright roles, and maps SAP technical roles to access profiles. The RBAC mapping shows gaps in the chain from role to entitlement, and the readiness checks show what still blocks each role | [Business roles](../04-user-manual/business-roles.md), [Access profiles](../04-user-manual/access-profiles.md), [Eligibility](../04-user-manual/eligibility.md), [Birthright access](../04-user-manual/birthright-access.md), [Technical roles](../04-user-manual/technical-roles.md), [RBAC mapping](../04-user-manual/rbac-mapping.md) |
| Identify data quality problems | Reports each problem with its severity, rule code, the record concerned and the owner who should correct it, such as unknown managers, accounts that match no person and job codes that map to no job | [Data quality](../04-user-manual/data-quality.md) |
| Simulate workforce lifecycle changes | Replays a joiner, mover, leaver, rejoiner or change of legal entity, or the retirement or suspension of a role, against the design and lists what would be granted, kept or revoked, with any new segregation of duties conflict. Nothing is executed | [Lifecycle simulation](../04-user-manual/lifecycle-simulation.md), [Worked example: a joiner and a mover in a manufacturing company](../04-user-manual/example-joiner-and-mover.md) |
| Produce professional customer deliverables | Generates Excel reports for each audience, the Design Workbook for offline review with business owners, and a vendor-neutral IGA package for the implementation team | [Reports and publishing](../04-user-manual/reports-and-publishing.md), [Design Workbook](../04-user-manual/design-workbook.md), [Vendor-neutral IGA package](../05-integration-guide/iga-package.md) |

## What to expect from each result

Validation in Role Studio macOS means testing the design before anyone implements it: the RBAC mapping, the segregation of duties checks on draft roles, the lifecycle simulation and the comparison with observed access all work on the design as it stands.

Formal validation and approval are decisions for the customer's accountable people. Gate decisions need a governance party that the register resolves, and an approver other than the designer. The local operator is normally not mapped to a governance party, so approvals are not recorded on the Mac. Prepare the design in Role Studio and take it to the responsible people with the owner review packages.

The table shows a selection of the Excel reports with the people each one is addressed to. The Role mining report is also offered; it has no stated audience.

| Report | Intended for |
|---|---|
| Readiness dashboard | Programme sponsor and management, IAM Product Owner |
| Governance readiness | IAM Product Owner, risk and assurance |
| Reconciliation and SoD | IAM Product Owner, application owners, risk and assurance |
| Owner review packages | Business function owners, role owners and application owners |
| Role catalogue | Business function owners, role owners and the IGA implementation team |
| HR action list | HR |
| SAP technical roles | The IGA implementation team |

In this release the IGA package is always a draft, because no approved evidence system is integrated. It contains the roles with their versions and eligibility rules, the access profiles, the entitlements, the segregation of duties rules and the governance register, but it is not meant to configure production access.

Segregation of duties analysis checks the rules that the consultant enters for the project, usually agreed with the customer, in the segregation of duties sheets of the Design Workbook. Without active rules the page has no findings. Role mining needs only accounts and entitlements, but its candidates are far easier to interpret when HR data is present. Every result is only as complete as the extracts it was made from, which is why the data quality findings come first.

## A typical engagement

1. Create a project for the customer and import the HR, access and SAP extracts. Check each file before you import it. On [Imports](../04-user-manual/imports.md), choose Read worksheets, choose the column that holds each item of a worksheet, and choose Check all rows before Import this worksheet.
2. Review the data quality findings and send the HR action list to the people who own the source data. Import corrected extracts as they arrive.
3. Run role mining and review the candidates, the outliers and the sensitive access.
4. Design business roles, access profiles and eligibility rules, starting from the candidates you accept.
5. Compare the design with observed access, check segregation of duties and simulate the lifecycle events that matter to the customer.
6. Generate the reports and the draft IGA package, and take the owner review packages to the customer's role and application owners.

To rehearse an engagement or prepare a demonstration without customer data, use the fictional company in [Try Role Studio with demonstration data](../03-getting-started/demonstration-data.md). What Role Studio macOS does not do is listed in [Known limitations](../10-release-documentation/known-limitations.md).

Related pages: [Who Role Studio is for and which edition to choose](audiences-and-edition-choice.md), [Purpose, value and operating lifecycle](purpose-value-and-lifecycle.md), [Role Studio macOS](../macos.md).
