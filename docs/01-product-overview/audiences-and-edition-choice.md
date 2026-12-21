---
id: rs.01.audiences-and-edition-choice
title: Who Role Studio is for and which edition to choose
part: 01-product-overview
edition: macos
status: accepted
acceptance: accepted
publish: true
doc_state: written
version: macOS 1.4.0
nav_order: 18
summary: The intended audience and suitability of each edition, its business benefits, what it does and does not do, its limits and when to choose each edition.
topics: audience, suitability, benefits, editions, choose an edition, limitations
---
# Who Role Studio is for and which edition to choose

This page is for the people who decide whether Role Studio fits their work and which edition to use. It describes who Role Studio is for, the business benefits it offers, what it does and does not do, and where its limits lie. The functions themselves are described once, in the user manual, and this page links to them.

## Who Role Studio is for

Role Studio macOS is for the individual IAM consultant or architect. Consider a consultant who starts a new customer engagement with thousands of identities, hundreds of applications and complex access assignments. Instead of analysing the customer's Excel files by hand, the consultant imports the HR and access extracts into Role Studio and carries out the analysis, the role design and the customer deliverables on their own Mac.

The consultant does this independently. Role Studio macOS runs entirely on one Mac, signs its one user in automatically as the local operator, and takes its data from files that the user imports. There is no server to install, no account to administer and no connection to the customer's source systems, so the work can start as soon as the extracts arrive. The edition suits assessments, pilots and design work by a consultant, or by a small IAM team whose role engineering is done by one person.

Its value is that one person can carry out professional role engineering independently, from raw extracts to deliverables the customer can act on.

## Business benefits

The table lists the commercial benefits of Role Studio macOS for a consultant and how each follows from the way the product works.

| Benefit | How Role Studio macOS supports it |
|---|---|
| Reduced consulting effort | Role mining, access findings, segregation of duties analysis and data quality checks run on the imported extracts, so the consultant reviews results instead of building them in spreadsheets |
| Faster delivery | The work starts without infrastructure or connections to arrange. When the customer delivers a corrected or newer extract, it is imported over the previous one and the analyses run again against the same model |
| Improved productivity | One application covers the path from data to deliverables, and the dashboard shows which readiness checks still block each role |
| Consistent deliverables | Role Studio offers the same set of Excel reports on every engagement, most of them written for a stated audience, and a vendor-neutral IGA package. The consultant chooses which reports to generate. Role mining is deterministic, so the same data always gives the same candidates |
| Potentially higher profit margins | Less of each engagement is spent on manual analysis and report preparation |

The consultant's customer gains as well. The imported files are kept read-only with their checksums, so the data behind the results is preserved, and the IGA package is not tied to a single identity governance platform.

## What Role Studio does and does not do

Role Studio macOS imports HR, directory, application and SAP extracts from CSV and Excel files, with quarantine of untrusted rows and a preserved copy of every file. It reports data quality problems and mines role candidates, outliers and sensitive access.

It supports the design of business roles, access profiles, eligibility rules and birthright roles. It simulates joiners, movers, leavers and other lifecycle events, compares intended with observed access, checks segregation of duties, keeps the governance register and shows the readiness of each role. It produces Excel reports, the Design Workbook and a draft IGA package, and it records every change in an audit trail.

Role Studio macOS does not do the following:

| Not done by Role Studio macOS | What this means for the work |
|---|---|
| Connect to source systems or to the internet | Data enters through imported files and leaves through reports and packages that the user downloads or publishes |
| Support several users | There is one user, the local operator, on one Mac. People who review or approve the design do so outside the application, for example through the owner review packages |
| Record approvals with a single local operator | Gate decisions need a governance party that the register resolves, and an approver other than the designer. The local operator is normally not mapped to a governance party, so approvals are not recorded on the Mac. Prepare the design on the Mac and have it approved by the responsible people |
| Produce a production IGA package in this release | No approved evidence system is integrated, so IGA packages are always drafts and production publication stays closed |
| Pseudonymise data on import | Leave names and other details that the work does not need out of the extracts |
| Sign in to Microsoft 365 | If OneDrive synchronises a folder on the Mac, Role Studio uses that folder as an ordinary folder, for import and publication |
| Run on Intel-based Macs | It needs a Mac with Apple silicon and macOS 11 or later |

Advanced role mining is not part of this release. The full list, with what to do instead, is in [Known limitations](../10-release-documentation/known-limitations.md).

## Boundaries of Role Studio

Role Studio is a system of design, not a system of execution. It holds the intended access model with its versions, decisions and evidence, and it never provisions or revokes access. A finding goes to the person responsible for resolving it, and the change is made in the target systems by the IAM operations team.

A role mining candidate is a recommendation. It becomes a business role only as a draft that passes the approval gates. Role Studio never corrects a source value: problems in the data are reported to the people who own the source, and the next import brings the correction in, so the results are only as complete as the extracts. Segregation of duties analysis checks the rules defined for the project; without active rules there are no findings. An "approved" column in a spreadsheet is kept as history but never counts as an approval.

Related pages: [Practical use cases for IAM consultants](consultant-use-cases.md), [Purpose, value and operating lifecycle](purpose-value-and-lifecycle.md), [Architecture and supported environments](architecture.md), [Known limitations](../10-release-documentation/known-limitations.md).
