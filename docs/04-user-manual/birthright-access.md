---
id: rs.04.birthright-access
title: Birthright access
part: 04-user-manual
edition: macos
status: accepted
acceptance: accepted
publish: true
doc_state: written
version: macOS 1.4.0
nav_order: 7
summary: How tier 1 and tier 2 birthright roles are granted automatically through eligibility rules.
---
# Birthright access

Birthright access is the access a person receives simply because they work for the organisation, or because of where they work, without asking for it. Getting it right removes most of the routine access requests on a person's first day and most of the routine revocations when they move or leave. In Role Studio birthright access is modelled as business roles in the two birthright tiers, granted automatically through eligibility rules.

**General birthright (tier 1)** roles hold the access everyone in scope receives: e-mail, the intranet, the expense tool. Their eligibility rules are usually broad, such as worker type `IN Employee;Contractor`, or identity type `EQ Human` combined with a legal entity.

**Organisational birthright (tier 2)** roles hold access that follows from where a person works: their organisation unit, legal entity, location or country. A plant's shift-planning tool, the shared drive of a division, or the payroll portal of one country are typical examples. Tier 2 rules use those organisational attributes, often with the operator `UNDER`, so that one rule on a division covers every department below it.

Both tiers are automatic only. Role Studio refuses a tier 1 or tier 2 role with any other assignment method, so a birthright role can never turn into something people have to request. Access that depends on the job rather than the location belongs in a functional role (tier 3); access that is sensitive or needed only for a while belongs in a specialist role (tier 4).

## Model birthright roles

Birthright roles are business roles, so creating and changing them needs the same access role: Workbench operators can do it in any business domain, and business role owners in the domains the governance register gives them. On a Mac the local operator is a Workbench operator.

A practical order of work in a company with several plants and countries:

1. Import the HR reference data and the workforce data, so that organisation units, legal entities, locations and countries are known. See [HR extracts](../05-integration-guide/hr-extracts.md).
2. Run role mining. Candidates anchored on an organisation unit or location with very high coverage are often birthright patterns; the candidate's tier hint points the same way. See [Run your first role analysis](../03-getting-started/first-role-analysis.md).
3. On Business roles, create one tier 1 role for the access everyone shares, and one tier 2 role for each organisational scope that has its own common access, such as "Eindhoven plant, base access". Choose the assignment method Automatic.
4. On each role's page, add the eligibility rules that describe its population, and link the access profiles that hold the access.
5. Open Eligibility and check the columns of the new roles: each should cover the population you intended and nobody else.
6. Use [Lifecycle simulation](lifecycle-simulation.md) to check a joiner at that plant receives the birthright roles, and that a mover to another country loses the old country's tier 2 role and gains the new one.

## Check the result

Access findings shows how the birthright design compares with the access people hold today. Access that the design grants but nobody has yet appears as required but missing; access people hold that no role explains appears as observed but not justified. Both are worth reviewing before a birthright role is approved, because a birthright role is granted to many people at once.

Segregation of duties applies to birthright roles like any other role. A birthright role that would give everyone in a legal entity a conflicting combination appears among the role's segregation-of-duties findings, and a blocking finding stops the role from becoming production-ready.

If a birthright role shows a design issue on Business roles, check its eligibility rules first. A tier 2 role must use organisational attributes only (DS-009), and every value in a rule must exist in the imported HR data (DS-010); a missing organisation unit or location usually means the HR extract is incomplete.

Role Studio designs and validates birthright roles; it does not grant them. Once a birthright role is approved and published, the IGA package carries it, with its eligibility rules, to the identity governance platform that provisions the access.

Related pages: [Eligibility](eligibility.md), [Business roles](business-roles.md), [Lifecycle simulation (joiner, mover, leaver)](lifecycle-simulation.md), [Access findings (reconciliation)](access-findings.md).
