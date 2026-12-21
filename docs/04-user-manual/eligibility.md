---
id: rs.04.eligibility
title: Eligibility
part: 04-user-manual
edition: macos
status: accepted
acceptance: accepted
publish: true
doc_state: written
version: macOS 1.4.0
nav_order: 6
summary: The eligibility matrix and eligibility rules.
---
# Eligibility

Eligibility answers the question every role model must answer before it can be automated: who should hold this role? In Role Studio the answer is written as eligibility rules on each business role, using the HR attributes your workforce data carries. The Eligibility page then shows the result for the whole design at once, as a matrix of job functions against roles.

![Eligibility matrix with fictional demonstration data: job functions such as Office Administrator, Accounts Payable Clerk and Buyer in rows, current roles in columns with the number of eligible people, and below it the non-human identities excluded from human business roles](../images/macos/eligibility-matrix-overview.png)

*Figure: The eligibility matrix.*

![Annotated screenshot of the Eligibility page, with 4 numbered callouts that the list below the figure explains](../images/macos/eligibility-matrix-overview-annotated.png)

*Figure: The eligibility matrix, annotated.*

1. Job function row: the job function's id, name and number of identities.
2. Role columns: one column per current business role.
3. Cell: the number of active people in that job function who hold the role.
4. Non-human identities: the identities that the rules would have matched, excluded from human business roles.

In Role Studio macOS the matrix also has an origin column after the job function name: **source** when the job function was delivered by an imported file, **derived** when Role Studio made it from a job-code worksheet that names the function without a code (its id begins `DERIVED-JF-`). The screenshots above were taken before this column was added. The same origin column is in the Eligibility_Matrix sheet of the role catalogue workbook.

## How eligibility rules work

A rule is a condition on one attribute: an attribute, an operator and a value. The attributes you can use are the job function, job code, position type, organisation unit, legal entity, location, country, employment class, worker type and identity type. These are static attributes from HR. Context that changes from request to request, such as the time of day or the device, is not part of eligibility; that belongs to runtime authorisation in the target systems.

The operators are:

| Operator | The rule holds when |
|---|---|
| EQ | the attribute equals the value |
| NE | the attribute does not equal the value |
| IN | the attribute is one of the values, separated by semicolons, such as `NL01;DE01` |
| NOT_IN | the attribute is none of the values |
| UNDER | the organisation unit is the value or lies anywhere below it in the organisation hierarchy |

Rules are combined in groups. All rules in one group must hold, and they must hold for the same employment: a person with two jobs does not become eligible by meeting one condition in each. A person is eligible when any one group holds. A production planner role in a manufacturing company might have group A with job function `EQ PRODUCTION-PLANNING` and organisation unit `UNDER PLANT-EINDHOVEN`, and group B with job function `EQ PRODUCTION-PLANNING` and location `IN EHV;VLD`. A planner in a department under the Eindhoven plant qualifies through group A; a planner at either site outside that hierarchy qualifies through group B.

Rules are evaluated on the project's evaluation date against the HR assignment in effect on that date. Only active people count.

What eligibility means depends on the role's assignment method. For an automatic role, every eligible person is an intended holder. For an on-demand role, eligibility only makes a person able to request the role; they become a holder when an approved assignment is imported as evidence. Someone who holds an on-demand role without being eligible is still listed, with that fact recorded, so it can be reviewed.

Rules are written on the role page, under eligibility: choose the group (A by default), the attribute and the operator, enter the value and choose Add rule. See [Role page: definition, versions and gate decisions](role-detail.md). Rules can be changed only while the role version is editable.

To delete a rule, choose remove in its row of the eligibility table on the role page. Role Studio confirms "Eligibility rule removed". If someone changed or removed the rule after you opened the page, the removal is refused and nothing is changed; reload the role page and check the rules again.

## The Eligibility page

Open it from the sidebar under Roles. Every access role can see it. It needs both HR data and a role design; until both exist, the page says "Needs HR data and a design."

The matrix has one row per job function, with the job function's id, name and the number of identities in it, and one column per current business role. Each cell gives the number of active people in that job function who hold the role through eligibility or an approved assignment. A cell such as "12 (+3 req)" means that twelve people hold the role and three more are eligible to request it. Up to 200 job functions are shown.

Read the matrix along both axes. Along a row, a job function with many roles may need a broader functional role; one with no role at all is a gap in the design. Down a column, a role held in many unrelated job functions may be too broad, or may really be a birthright role. Empty columns are roles whose rules match nobody, which often points to a value that does not exist in the HR data; the design issues on Business roles list those.

Below the matrix, Role Studio lists the non-human identities that the rules would have matched, such as service accounts or AI agents recorded in HR. Human business roles never apply to them, and the list makes the exclusion visible instead of silent.

Related pages: [Birthright access](birthright-access.md), [Business roles](business-roles.md), [Lifecycle simulation (joiner, mover, leaver)](lifecycle-simulation.md), [HR extracts](../05-integration-guide/hr-extracts.md).
