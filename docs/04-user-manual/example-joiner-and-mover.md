---
id: rs.04.example-joiner-and-mover
title: Worked example: a joiner and a mover in a manufacturing company
part: 04-user-manual
edition: macos
status: accepted
acceptance: accepted
publish: true
doc_state: written
version: macOS 1.4.0
nav_order: 26
summary: End-to-end example from HR and SAP extracts to an approved role model, using synthetic data.
---
# Worked example: a joiner and a mover in a manufacturing company

This example follows one design question through Role Studio from start to finish: if the role design is implemented as it stands, what access will a new employee receive, and what will change for people who move to another job? It uses the demonstration data of the fictional appliance manufacturer Northwind Appliances, which has a finance function, purchasing, quality and manufacturing in operations, and an SAP system with the system id `SAP-PRD`. Every value below comes from that data, so you can repeat each step and compare what you see.

The people who normally take part are a role engineer, who prepares the design and runs the simulation (Workbench operator access role; on a Mac, the local operator), HR, who confirms the HR events and may run the simulation too, the Business Role Owners and Business Authority Owners of Finance and Operations, who own the roles concerned, an Access Approver, who decides on-demand access, and the Risk and Compliance Owner, who validates segregation of duties.

## Prepare the project

1. Create a project for the example and load the demonstration data, as described in [Try Role Studio with demonstration data](../03-getting-started/demonstration-data.md). The Dashboard then reports 15 loaded files and 38 roles.
2. Open Imports. The import history lists the HR extracts in SuccessFactors-style structure (legal entities, locations, departments, job functions, job codes, employments and job information), the access extracts of the directory and business applications with their accounts and entitlements, and the SAP role export, imported with the system id `SAP-PRD`. See [Imports](imports.md).
3. Open Business roles. The design has three layers of automatic roles: one general birthright role (tier 1, role id `ROLE-T1-CORP`) for every employee and contractor; one organisational birthright role (tier 2) per business unit, such as Finance Organization and Operations Organization; and one functional role (tier 3) per job function, such as Accounts Payable Clerk, Financial Controller, Buyer and Production Planner. Payment Approver is an on-demand role: Financial Controllers and Treasury Analysts may request it, but nobody receives it automatically.
4. Open Eligibility to see the same design as job functions against roles, and Access profiles to see what each role contains. The SAP accounts payable profile, for example, holds the SAP composite role `ZC_AP_CLERK`.

## Simulate the joiner and the movers

Open Lifecycle simulation under Roles. Without choosing an event, the page runs the sample scenarios of the demonstration data, all effective on 2026-12-01.

![Lifecycle simulation page with the summary of the seven fictional sample scenarios and the first grants of the joiner](../images/macos/lifecycle-simulation-sample-scenarios.png)

*Figure: The sample scenarios of the demonstration data on the Lifecycle simulation page.*

Read the summary line of each scenario first, then its detail lines.

| Scenario | Event | Person | Grants | Revocations | Review required | New segregation-of-duties conflict |
|---|---|---|---|---|---|---|
| SC-01 | JOINER | `PNEW001` | 10 | 0 | 0 | none |
| SC-02 | MOVER | `P00096` | 1 | 2 | 0 | none |
| SC-06 | MOVER | `P00071` | 2 | 2 | 1 | SOD-001 |
| SC-03 | LEAVER | `P00412` | 0 | 9 | 0 | none |

The joiner, `PNEW001`, starts as an accounts payable clerk in the accounts payable department of Northwind Appliances B.V. in Amsterdam. The detail lists ten grants from three roles. The general birthright role gives the all-staff and remote-access directory groups, the Microsoft 365 licence and the service portal. Finance Organization gives the Finance directory group and the Finance site. Accounts Payable Clerk gives read access to the finance data mart and three SAP roles: invoice entry, vendor master maintenance and finance display. The clerk does not receive the composite `ZC_AP_CLERK` as one line: Role Studio lists the SAP single roles it contains, because those are what the person can actually use.

The first mover, `P00096`, is a buyer who moves to production planning. Buyer is replaced by Production Planner: the SAP production planning role is granted, the SAP purchase order role and the product lifecycle viewer are revoked, and SAP materials display is kept because both roles contain it. The birthright and Operations organisation access is kept as well, so the detail shows it as Keep.

The second mover, `P00071`, is a financial controller who moves to accounts payable. The two SAP roles of a controller, period close and controlling reports, are revoked, and invoice entry and vendor master maintenance are granted. The controller also holds Payment Approver, which was requested and approved rather than derived from eligibility. Role Studio does not remove it automatically: the line reads ReviewRequired, with the Access Approver as the person to decide. Until that decision, the person would hold payment approval and vendor master maintenance together, so the granted lines name SOD-001, the rule "Vendor master vs payment approval".

The leaver, `P00412`, is a sales representative. All nine entitlements that the design gives a sales representative are revoked: the birthright access, the Sales & Marketing organisation access and the sales role.

Nothing is executed by a simulation. It tells HR, the business and the IGA team what the design will do, before anyone implements it. To try your own case, choose MOVER, enter `P00096` and a different job code and organisation unit, and choose Simulate. See [Lifecycle simulation](lifecycle-simulation.md).

## Act on the results

1. Open Segregation of duties to read SOD-001 and its severity, and agree with the Risk and Compliance Owner how the move is handled: the Access Approver ends the payment approval at the move, or the conflict is mitigated. See [Segregation of duties](segregation-of-duties.md).
2. Open Access findings to compare the intended access of these people with the access they hold today in the imported extracts. A simulation works on the design; access findings show where reality already differs. See [Access findings](access-findings.md).
3. Open Responsibilities. In the demonstration data the Business Authority Owner for Finance is confirmed, while the one for Operations is still proposed and awaiting confirmation. Decisions by a proposed owner count only provisionally and block production publication, so the Production Planner role cannot become production-ready until the Operations owner is confirmed. See [Responsibilities](responsibilities.md).
4. Open the role pages of Accounts Payable Clerk and Production Planner to see where each stands on the approval path and which readiness checks still fail. See [Approvals and publication readiness](approvals-and-publication.md).
5. On Reports & publishing, generate the reports for the role owners and build the IGA package with all current roles as a draft for the IGA team to review. A package of production-ready roles only contains no roles until every readiness check passes, including verified approval evidence. See [Reports and publishing](reports-and-publishing.md).

## Edition differences

On a Mac, the local operator runs every step above but does not record gate decisions: the decision form on a role page is shown with the reason it is not available.

Related pages: [Lifecycle simulation](lifecycle-simulation.md), [Eligibility](eligibility.md), [Birthright access](birthright-access.md), [Business roles](business-roles.md).
