---
id: rs.04.segregation-of-duties
title: Segregation of duties
part: 04-user-manual
edition: macos
status: accepted
acceptance: accepted
publish: true
doc_state: written
version: macOS 1.4.0
nav_order: 13
summary: SoD rules and findings.
---
# Segregation of duties

Segregation of duties (SoD) rules say which combinations of access one person must not hold, such as creating a supplier and approving payments to it, or maintaining a material master and posting goods receipts against it. Role Studio checks these rules on the role design and on the access people hold today, so a conflict is found while a role is still a draft rather than after it has been rolled out.

Open the page from the sidebar under Assurance. Workbench operators, the IAM Product Owner and governance approvers see every finding; business role owners and application owners see the findings for the roles and applications in their scope, and the page says so.

![Segregation of duties page with fictional demonstration data: the Scope filter, a findings table with rule, severity, scope, subjects, detail, mitigated and blocking, most of them people who can both create and release a purchase order, and an empty Rule-set checks table](../images/macos/segregation-of-duties-findings.png)

*Figure: Segregation of duties findings.*

![Annotated screenshot of the Segregation of duties page, with 5 numbered callouts that the list below the figure explains](../images/macos/segregation-of-duties-findings-annotated.png)

*Figure: Segregation of duties, annotated.*

1. Scope and Filter: scope filters the list.
2. Table: each finding with rule, severity, scope, subjects and detail.
3. Scope: what holds both sides of the rule.
4. Blocking: whether the finding is blocking.
5. Rule-set checks: problems in the rules themselves.

## Before you start

The page checks rules that you load with the Design Workbook, so apply a workbook with at least the SoD_Functions, SoD_Function_Members and SoD_Rules sheets first. Findings on the access people hold today also need the application accounts and their entitlements to be imported, and findings on roles need a role design.

## Where the rules come from

An SoD rule is defined on functions. A function is a set of entitlements or, where authorisation detail has been imported, of permissions; a rule names two functions that conflict. Functions, their members, the rules and the mitigations are maintained in the SoD sheets of the Design Workbook (SoD_Functions, SoD_Function_Members, SoD_Rules and SoD_Mitigations) and applied with Apply workbook on Imports; see [Design Workbook (offline review and bulk edit)](design-workbook.md). Without active rules the page has no findings.

Checks are made on effective function sets. A business role is expanded to every entitlement it grants through its profiles, including nested groups and composite roles, and where permissions exist the check works at permission level.

## What is checked

Each finding has a scope that says what holds both sides of the rule:

| Scope | What it means |
|---|---|
| IntraRole | A single business role grants both sides |
| RoleCombination-structural | Two roles together grant both sides, and people are intended to hold both today |
| RoleCombination-potential | Two automatic roles together would grant both sides, but no one is eligible for both today |
| RoleCombination-request-time | An on-demand combination; the access approver must check the rule when the second role is requested |
| ObservedAccess | A person holds both sides today |
| ObservedAccount | An account that is not attributed to a person holds both sides |

Existing technical roles and composite roles are checked as well, so a conflict built into an SAP composite role is visible before you map it into a profile.

The table gives, for each finding, the rule, its severity, the scope, the subjects (roles, people or accounts), the detail, whether a mitigation applies and whether the finding is blocking. Scope filters the list. Operators and the IAM Product Owner also see the rule-set checks, which report problems in the rules themselves.

## Blocking findings and mitigations

A blocking finding on a business role stops that role from becoming production-ready, and it appears among the readiness checks on the role's page. A mitigation, recorded in the SoD_Mitigations sheet, removes the blocking effect only when it has an active owner, an evidence reference and a finite end date that has not passed; an open-ended mitigation does not count. Mitigations apply to a single on-demand role and to the access of a person or account. A role that grants both sides automatically, which means any birthright role and any automatic functional role, cannot be mitigated, and neither can a structural role combination: there the design has to change.

For a buyer and a quality inspector role in a manufacturing company that together let one person post a goods receipt and release the related quality inspection lot, the finding appears as RoleCombination-structural if anyone is eligible for both, and as RoleCombination-request-time if the inspector role is on demand. In the first case the design must change; in the second, the access approver checks the rule whenever someone requests the second role.

## What you should see

The table has one line per finding, with its rule, severity, scope, subjects, detail, whether it is mitigated and whether it is blocking. Operators, the IAM Product Owner and governance approvers also see the Rule-set checks table, which reads "No rows." when the rules themselves have no problem. People who see only their own scope get the note "Showing findings for roles in your scope only."

## Check it worked

For operators, the IAM Product Owner and governance approvers, who see every finding, the Scope list offers only the scopes that occur among the current findings. It shows at a glance which kinds of conflict exist: when ObservedAccess is missing from the list, no person holds both sides of an active rule today. After you change rules or mitigations in a workbook and apply it, open the page again and check that the finding and its Blocking value changed as you intended.

## If it fails

An empty table usually means that no rule is active: only rules with the status Active are checked, and a rule whose status is left blank counts as Active. Check the status column of the SoD_Rules sheet, apply the workbook again and open the page. When the workbook itself is refused, the Design Workbook messages in [Common errors](../08-operations-and-troubleshooting/common-errors.md) explain why.

Related pages: [Access findings (reconciliation)](access-findings.md), [Role page: definition, versions and gate decisions](role-detail.md), [Lifecycle simulation (joiner, mover, leaver)](lifecycle-simulation.md).
