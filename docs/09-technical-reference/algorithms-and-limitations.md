---
id: rs.09.algorithms-and-limitations
title: Role mining methods and their limits
part: 09-technical-reference
edition: macos
status: accepted
acceptance: accepted
publish: true
doc_state: written
version: macOS 1.4.0
nav_order: 5
summary: How role mining, access comparison and simulation behave, and what limits their results.
---
# Role mining methods and their limits

This page describes how Role Studio's analyses behave and where their limits are, so that you can judge their results. It describes behaviour, not the internal algorithms. How to use each analysis is described on its page in the user manual.

## Role mining

Role mining looks at the access people actually have and proposes candidates: groups of entitlements that a recognisable group of people holds in common. It looks for three kinds of pattern:

- access that almost everyone holds, which suggests a general birthright role (tier 1);
- access that almost everyone in an organisation unit, legal entity, location or country holds and few others do, which suggests an organisational birthright role (tier 2);
- the core access of the people in a job function, which suggests a functional business role (tier 3). This is the main source of candidates.

Privileged entitlements are not proposed as birthright access. A candidate needs a group of at least five people. Role mining is deterministic: the same data always gives the same candidates, in the same order, with the same identifiers, so a result can be reproduced and explained.

Each candidate carries measures that help you judge it. Coverage gain is the share of all observed access that the pattern explains. Attribute purity is the share of members who belong to the anchoring group. Over-provisioning is the share of the pattern that the anchoring group would receive without holding it today. Stability shows whether the pattern holds across subsets of the data. Overlaps with existing roles and with other candidates are shown, and so are SoD conflicts inside a candidate.

Candidates are recommendations for business review, never approved roles. A statistical pattern shows what people have, not what they should have. Role mining also reports outliers, people whose access differs from their peers, and sensitive access, for review.

## What limits the results

Role mining reports its own limitations on its Limitations tab. The most common are these:

- Accounts that cannot be matched to exactly one person are excluded. The page says how many.
- Without HR data, there are no job-function peer groups, no organisational birthright candidates and no peer comparison for outliers.
- An application whose catalogue was imported without user assignments cannot contribute to patterns.
- For SAP, without authorisation details (the role authorisation and transaction extracts), permission-level SoD and content overlap cannot be evaluated.

The figures on the role explosion indicators show whether the selected candidates would create too many roles for the population.

## Access comparison, SoD and simulation

Access findings compare each person's intended access, from the role design and the HR data on the evaluation date, with their observed access from the extracts. Every combination of a person and an entitlement is classified once, so a difference never appears twice. A finding that cannot be classified reliably, for example because the account is not matched, is reported as unresolved rather than guessed.

Segregation of duties rules are evaluated on the access people hold, and on the access a role design would give them. A rule can only find conflicts in the data that was imported: access that is not in an extract is not seen.

Lifecycle simulation shows what Role Studio's design would grant or remove for a joiner, mover, leaver or rejoiner, a change of legal entity, or when a role is suspended or retired, based on the eligibility rules and the HR data. It changes nothing in Role Studio or in any application.

Related pages: [Role mining](../04-user-manual/role-mining.md), [Access findings](../04-user-manual/access-findings.md), [Segregation of duties](../04-user-manual/segregation-of-duties.md), [Lifecycle simulation](../04-user-manual/lifecycle-simulation.md), [Known limitations](../10-release-documentation/known-limitations.md).
