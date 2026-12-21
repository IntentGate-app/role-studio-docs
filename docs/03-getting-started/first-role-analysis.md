---
id: rs.03.first-role-analysis
title: Run your first role analysis
part: 03-getting-started
edition: macos
status: accepted
acceptance: accepted
publish: true
doc_state: written
version: macOS 1.4.0
nav_order: 5
summary: Using role mining on imported access and reading the first candidates and outliers.
---
# Run your first role analysis

Role mining is usually the first analysis people run, because it needs nothing more than the access your applications already grant. It does not need a role catalogue, approved owners or even HR data, although HR attributes make the results much easier to interpret. As soon as a project contains application accounts and their entitlements, Role mining can show you which groups of people hold the same access and where individual access stands out.

The analysis is deterministic and explainable. The same data always gives the same candidates, and each candidate states which group of people it is anchored on, how many of them hold the access and what that access is. Role mining recommends; it never creates or approves a role.

## Open the analysis

Open Role mining from the sidebar under Discovery, or with Command-4. If the page says "Import HR data or application accounts and entitlements first", the project does not yet contain HR or access data; see [Import your first HR and access data](import-your-first-data.md). Role mining is available to the Workbench operator and the IAM Product Owner, and to business role owners for their own domains.

Role Studio runs the analysis when you open the page. The figures at the top give the number of candidates, how many are selected for review, the outlier findings, the sensitive entitlements and the limitations of this run. Run details shows the population the analysis covered.

## Read the candidates

The Candidates tab lists the patterns Role Studio found. Each row names the pattern in plain words, the anchor (the HR attribute and value the group shares, such as a job function or department), the number of people, the number of entitlements, the coverage and whether the candidate is selected for review. The column chooser adds rank, purity, over-provisioning, stability, overlaps with existing roles and internal segregation-of-duties conflicts.

Select a row to open its side panel. The panel explains four measures in the product's own words:

| Measure | What it tells you |
|---|---|
| Coverage gain | The share of all observed access that the pattern's members hold through it. A high value means a role built on this pattern would explain a lot of existing access. |
| Purity | The share of the members who belong to the anchoring group. Low purity means the pattern mixes people from different groups and may not be a natural role. |
| Over-provisioning | The share of the access the anchoring group would receive but does not hold today. A high value means a role built on this pattern would grant more than people use now. |
| Stability | How much the pattern stays the same when the group is resampled. 1.00 means unchanged; patterns that are not resampled show 1.00. |

The panel also tells you when a candidate overlaps a business role that already exists, which is often the most useful finding: it suggests the existing role either already covers this access or should be compared with the pattern. Open full details shows the complete candidate on its own page.

As an example, in a manufacturing company a candidate anchored on the job function "Production Planner" that covers several SAP planning roles and a shared plant-scheduling group, with high purity and low over-provisioning, is a strong basis for a functional business role. A candidate anchored on a department with low purity is more likely a mix of jobs and is better split before anyone designs a role from it.

## Outliers, sensitive access and limitations

The Outliers tab lists people whose access differs from the people they are compared with. By default it shows only privileged or potentially excessive access, because those need attention first; Show all lists every outlier finding. Outliers are findings for review by the responsible application owner, not errors.

Sensitive access lists privileged or sensitive entitlements and how they should be treated. They usually belong in specialist roles that are requested on demand rather than granted automatically.

Limitations says what the analysis could not take into account. A common one is that accounts which could not be matched to exactly one person are excluded from mining; the message links to Data quality, where you can review the unmatched and ambiguous accounts. The same tab shows the peer groups used for comparison and the role explosion indicators, each with its status.

## What comes next

A candidate becomes a business role only as a draft that then passes the approval gates. [Promote a mining candidate to a draft role](../04-user-manual/promote-a-candidate.md) describes who may do that in each edition. [Role mining](../04-user-manual/role-mining.md) in the user manual describes every column and control of the page.
