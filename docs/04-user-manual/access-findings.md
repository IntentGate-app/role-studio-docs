---
id: rs.04.access-findings
title: Access findings (reconciliation)
part: 04-user-manual
edition: macos
status: accepted
acceptance: accepted
publish: true
doc_state: written
version: macOS 1.4.0
nav_order: 12
summary: Intended versus observed access and recording how each finding is resolved.
---
# Access findings (reconciliation)

Access findings compares the access people should have with the access they have. The intended side comes from the role design and the HR data: who is eligible for which automatic role, and who holds an approved on-demand role. The observed side comes from the account and entitlement extracts of the applications. Each combination of a person and an entitlement is classified once, so every difference has exactly one finding and one person responsible for resolving it.

Nothing is revoked or provisioned from this page. Findings go to the responsible validator, who records how each one is resolved; the change in the application is then made by your IAM operations team outside Role Studio.

Open the page from the sidebar under Assurance, with Command-5, or from Go › Access Findings. Workbench operators and the IAM Product Owner see all findings. Business role owners see those of the roles in their domains and application owners those of their applications; for them the page says that it shows their scope only and that the totals are enterprise-wide. The page needs both intended access (a design and HR data) and observed access (application extracts); until both exist it says so. Role mining is not required.

![Access findings page with fictional demonstration data: figures for each class (4,780 expected and observed, 169 required but missing, 957 observed but not justified, 1 approved exception, 60 unresolved), 83.3% role model coverage and 99% data confidence, the filters and the findings table](../images/macos/access-findings-overview.png)

*Figure: Reconciliation of intended and observed access.*

![Annotated screenshot of the Access findings page, with 7 numbered callouts that the list below the figure explains](../images/macos/access-findings-overview-annotated.png)

*Figure: Access findings, annotated.*

1. Class figures: the number of findings in each class.
2. Coverage and confidence: the role model coverage and the data confidence.
3. Basis: Current design or Approved model.
4. Filter: applies the class, application, role and text filters.
5. Columns: the column chooser adds accounts, roles, profiles and more.
6. Table: each finding with person, entitlement, class, reason, validator and resolution.
7. Class: the class of the finding.

## Classes and figures

The figures at the top count the findings in each class:

| Class | Meaning |
|---|---|
| Expected and observed | The design grants it and the person has it. No action is needed |
| Required but missing | The design grants it but the person does not have it |
| Observed but not justified | The person has it but no role, approved assignment or exception explains it |
| Approved exception | The person has it under a recorded exception |
| Unresolved | The finding cannot be classified reliably: for example the account is not matched to a person, the person's HR data needed for eligibility is missing, a person who is no longer active still holds the access, an exception has expired, or the assignment row was quarantined |

The page also shows the role model coverage and the data confidence of the comparison.

## Choose the basis and filter

Basis decides which version of each role the comparison uses. Current design, the default, uses the latest version of each role that is not retired or rejected, including drafts. Approved model uses, for each role, the latest Approved, Published or Under Review version; roles without such a version are left out. Use the current design while you engineer roles and the approved model to see where the organisation stands against what has actually been approved. The reports on Reports and publishing let you choose the same basis.

The filters narrow the list by class, application, role and free text across person, entitlement and reason. Choose Filter to apply them.

The table lists, for each finding, the person, the entitlement, the class, the reason, the validator and the resolution. The column chooser adds the accounts, the roles with their version and status, the profiles, the validator role and whether the resolution is valid. Select a row to open the side panel, which links to the roles and profiles involved. By application, below the table, gives the totals per application, and the run history shows how the figures have changed between runs.

## Resolve the findings that are yours

If your governance party is the validator for findings, the page opens a section headed with the number of items where you are the validator. For each item:

1. Read the class, the reason, the person, the entitlement and the roles concerned.
2. Choose a resolution. The choices depend on the class:
   - Required but missing: ConfirmRequired, RemoveFromRole or MappingError.
   - Observed but not justified: AddToRole, RecordException, RemediateAccess or MappingError.
   - Approved exception: Renew, Expire or ConvertToRole.
   - Unresolved: FixSourceAndReimport or AcceptWithRationale.
3. Enter the rationale, which is required, and optionally the ticket number of the change.
4. Choose Record.

The decision is recorded with your name and your party, and Role Studio checks that you are the validator the register resolves for that application or domain. The section shows up to 150 items; filter the list to reach the others. Your open validations also appear on My Work.

As an example, the application owner of the SAP production system sees that a buyer who moved to quality assurance still holds a purchasing role. They choose RemediateAccess, write "Moved to QA on 1 December; purchasing access no longer needed" and enter the change number. IAM operations removes the role in SAP, and after the next import the finding disappears.

Related pages: [Segregation of duties](segregation-of-duties.md), [My Work](my-work.md), [Business roles](business-roles.md), [Data quality](data-quality.md).
