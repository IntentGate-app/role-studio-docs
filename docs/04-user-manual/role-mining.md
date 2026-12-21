---
id: rs.04.role-mining
title: Role mining
part: 04-user-manual
edition: macos
status: accepted
acceptance: accepted
publish: true
doc_state: written
version: macOS 1.4.0
nav_order: 9
summary: Screen reference for role mining: candidates, outliers, sensitive access and limitations.
---
# Role mining

Role mining looks at the access people actually hold and finds patterns that could become business roles. It is the bottom-up half of role engineering: the design work on Business roles says what access people should have, and mining shows what they have today and which groups share it. Bottom-up mining needs only application accounts and their entitlements; HR-driven mining, described under [Top-down: HR-driven mining](#top-down-hr-driven-mining), needs only HR data. Neither needs an approved role catalogue, although results are far easier to interpret when HR data is present, because every pattern is anchored on an HR attribute such as a job function or organisation unit.

The results are deterministic and explainable: the same data gives the same candidates, and every candidate states what it is based on. A candidate is always a recommendation. It becomes a business role only as a draft that then passes the approval gates.

Open the page from the sidebar under Discovery, with Command-4, or from Go › Role Mining. Workbench operators and the IAM Product Owner see the whole project; business role owners see the candidates for their own domains. If the project holds neither HR data nor access data yet, the page says "Import HR data or application accounts and entitlements first. Mining does not need an approved role catalogue." A first walk-through is in [Run your first role analysis](../03-getting-started/first-role-analysis.md).

![Role mining page of the fictional Northwind Appliances demonstration project: a population of 575, figures for 28 candidates and 947 outlier findings, a message that 10 accounts could not be matched to one person, and the Candidates tab with pattern, anchor, people, entitlements, coverage and review status](../images/macos/role-mining-candidates.png)

*Figure: Role mining candidates.*

![Role mining page with fictional demonstration data and one job-function candidate selected; the side panel shows its suggested tier, how many people hold it, bars for coverage gain, purity, over-provisioning and stability, the role it overlaps and its entitlement](../images/macos/role-mining-candidate-panel.png)

*Figure: A selected candidate with its measures.*

![Annotated screenshot of the Role mining page with a candidate selected, with 9 numbered callouts that the list below the figure explains](../images/macos/role-mining-candidate-panel-annotated.png)

*Figure: Role mining with a candidate selected, annotated.*

1. Run details: the population the run covered.
2. Figures: candidates, selected for review, outliers, sensitive entitlements and limitations.
3. Limitation message: links to Data quality.
4. Tabs: Candidates, Outliers, Sensitive access and Limitations.
5. Columns: the column chooser adds the rank, tier hint and other measures.
6. Side panel: the pattern and the suggested tier.
7. Open full details: opens the candidate's own page.
8. Measures: coverage gain, purity, over-provisioning and stability.
9. Propose as role draft: for business role owners. Anyone else, including the local operator on a Mac, sees it greyed out, with the reason directly below it, just under the edge of this figure; the local operator promotes on the candidate's page.

![Limitations tab of role mining in the fictional demonstration project, with one limitation about 10 accounts that could not be matched to one person and the peer groups by job function below it](../images/macos/role-mining-limitations-tab.png)

*Figure: The Limitations tab.*

## Before you start

For bottom-up mining, import the application accounts and the entitlements they hold. Bottom-up mining needs nothing else, but without HR data it groups accounts by their match value instead of by person, and the job-function peer groups, organisational birthright candidates and outlier peer analysis are not available. Before a run that you want to present, review the Account matching issues on [Data quality](data-quality.md), because accounts that cannot be matched to one person are left out. An application whose roles or entitlements were imported without any user assignments cannot contribute patterns either.

For HR-driven mining, import the HR structure: job codes with their job functions, and organisation units (as a list or as an organisation hierarchy with one column per level), plus either the people with their employments or, without named people, the positions. Choosing the mining method needs the Workbench operator or IAM Product Owner role; on a Mac the local operator has it.

## The figures at the top

The page runs the analysis when you open it, on the project's current data. The figures give the number of candidates, how many are selected for review, the outlier findings, the sensitive entitlements and the number of limitations. Run details shows the population the run covered and where it came from. Any limitation is also shown as a message above the tabs; the most common one says how many accounts are excluded because they could not be matched to one person, with a link to Data quality where you can review them.

## Candidates

The Candidates tab lists the patterns found. The visible columns are the candidate id, the pattern (described in plain words), the anchor (the HR attribute and value the group shares), the number of people, the number of entitlements, the coverage and the review status. The column chooser adds the rank, the date of the last decision, the tier hint, purity, over-provisioning, stability, overlaps with existing roles, internal segregation-of-duties conflicts and the relative score. Choose a column heading to sort.

The pattern names are plain words, such as "Job function" or "Often held together". The candidate's own page and the Role mining report generated on Reports & publishing keep the method code behind each name, so the evidence stays exact.

To narrow the list, use the Filter candidates field above the table:

1. Click in the field, or press Command-F.
2. Type one or more words, for example a job function or an entitlement. The table keeps the candidates that contain every word somewhere in the columns shown, and the line below the table says how many are shown, for example "4 of 27 shown".
3. To search a column that is hidden, add it with the column chooser first.
4. To see all candidates again, clear the field.

A selected candidate stays selected while you filter and sort.

Select a row to open the side panel. Its heading names the pattern and the suggested tier, and the line under it says how many of the population hold the pattern, for example "38 of 412 people hold all 6 entitlements". The panel shows four measures, each with its meaning:

| Measure | Meaning |
|---|---|
| Coverage gain | Share of all observed access that the pattern's members hold through it |
| Purity | Share of the members who belong to the anchoring group |
| Over-provisioning | Share of the access the anchoring group would receive but does not hold today |
| Stability | How much the pattern stays the same when the group is resampled (1.00 = unchanged; fixed at 1.00 for patterns that are not resampled) |

The panel also lists the business role the candidate overlaps most, if any, and its entitlements. Its action, Propose as role draft, is available to business role owners for their domains; people without that permission see the button greyed out (it cannot be used) and, directly below it, the message "Your access does not include promoting candidates." with a link to Show my access. On a Mac the local operator sees the greyed-out button and that message in the panel, and the promotion to a local design role is offered on the candidate's own page instead. Open full details opens the candidate's own page, where the evidence is listed in full and where promotion and review decisions are recorded; see [Promote a mining candidate to a draft role](promote-a-candidate.md).

A useful way to read the list is to start with high coverage and high purity, then check over-provisioning: a candidate that would give its anchor group a lot of access they do not use today is a poor basis for an automatic role. Role Studio sets no value above which a measure counts as high: high means high compared with the other candidates of the same run. The rank and the relative score compare each candidate with the others in the run. With the default settings coverage gain weighs 30%, purity 25%, stability 15%, low over-provisioning 15% and low overlap with existing roles and other candidates 15%, and a candidate with fewer than 5 people is not ranked. Candidates that overlap an existing role tell you either that the role already covers the pattern or that it has drifted from how people work.

## Outliers

The Outliers tab lists people whose access differs from the people they are compared with. It shows only privileged or potentially excessive access at first, because those need attention first; Show all lists every outlier finding and Show priority only returns to the shorter list. Each finding names who should review it. People who may not see person-level data see only the number of findings.

Outliers are findings for review, not errors and not decisions. Access that turns out to be justified often belongs in a specialist role or an approved exception; access that is not justified is reported to the application owner and removed in the application by your IAM operations team.

## Top-down: HR-driven mining

Screenshot pending update: there is no screenshot of the Mining method field or of an HR-driven run yet. The text in this section describes both.

HR-driven mining proposes eligibility criteria from the HR structure alone: job functions, clusters of job codes within a job function, and organisation subtrees. It is the top-down counterpart of the access patterns described above and runs on its own; it does not combine HR structure with access patterns. It works with or without imported application access.

Choose the method in the Mining method field at the top of the page and select Apply: automatic (bottom-up when access data exists, HR-driven when only HR data exists), bottom-up (access patterns) or top-down (HR-driven eligibility proposals). Workbench operators and the IAM Product Owner can change it; the choice applies to the whole project and is recorded in the audit log. Choosing top-down does not change the bottom-up results: switching back gives exactly the same candidates.

Every HR-driven candidate carries the label "HR-only proposal: eligibility criteria only, not validated access". The label appears in the Pattern and Review columns, in the side panel, at the start of the explanation, on the dashboard's Role mining tile and in the title of the Role mining report. It means what it says: the candidate proposes who could be eligible, based on HR attributes, and says nothing about the access those people hold or need. It has no entitlements and is never selected for review automatically.

The population is people when employee records with an employment in effect exist, and positions when only positions, job codes, job functions and organisation units were imported; the line under the heading says which. Each candidate shows its proposed eligibility rule (for example job_function_id IN a job function, or org_unit_id UNDER an organisation unit), the share of the population it covers, the HR records it is based on, and a consolidation recommendation when two candidates cover practically the same population (90% overlap or more). Source data problems, such as positions that reference an unknown job code or organisation unit, or an organisation tree that could not be imported, are listed on the Limitations tab with a count; they are reported, never corrected.

An HR-driven candidate is promoted like any other candidate (see [Promote a mining candidate to a draft role](promote-a-candidate.md); on a Mac the local operator promotes on the candidate's own page, into a business domain the project already knows from its roles or governance register). The result is a draft business role in status Requested with the eligibility rule and no access profile. Until validated access is designed for it, such a role cannot pass the design gate, creates no intended assignments for reconciliation or provisioning, and is left out of every export; each export that leaves one out records this in the audit log, naming the role. The HR-only status cannot be removed by editing the role or the Design Workbook: Role Studio refuses such a workbook and names the role.

## Sensitive access and limitations

Sensitive access lists privileged and sensitive entitlements with how each should be treated. They usually belong in specialist roles that are requested on demand rather than in automatic roles.

Limitations lists what the run could not take into account, or "No limitations." The same tab shows the peer groups that people were compared with and the role explosion indicators with their status.

## Run history

Below the tabs, the run history lists earlier runs with their population, number of candidates, selections, outliers, sensitive entitlements and limitations, so you can see how the picture changes as new extracts are imported.

## What you should see

The line under the heading gives the population of the run and its source, for example 575 (HR-matched human identities). Without HR data the source reads "account owners grouped by match value (no HR loaded: no peer-group analysis)", and the Limitations tab says that no HR data was loaded. The figures, the four tabs with their counts and the run history follow, as described above.

After an HR-driven run the heading reads "Role mining (top-down, HR-driven)", a message under it reads "HR-only proposal: eligibility criteria only, not validated access", and the line under the heading names the population unit: "HR people: active human identities with an employment in effect (population unit: people)" or "HR positions: ... (population unit: positions)". After a bottom-up run the heading reads "Role mining (bottom-up)". When you choose Apply, the message "Mining method:" followed by the method you chose confirms the change.

## Check it worked

Compare the population with what you imported. With HR data it counts the active human identities that hold matched access. If it is much lower than you expect, read the limitation about excluded accounts. Open the page a second time without importing anything: the same candidates come back under the same candidate ids, because a candidate's id is derived from its pattern, its anchor and its entitlements. After a new import, a candidate whose content changed gets a new id.

For HR-driven mining, check three things. Each candidate's explanation begins with the HR-only proposal label and states its eligibility rule and how many people or positions match it. No HR-driven candidate has entitlements or is selected for review. Switch the method back to bottom-up and Apply: the bottom-up candidates are the same as before you switched. The method change is recorded in the audit trail.

## If it fails

| What you see | What it means and what to do |
|---|---|
| Only "Import HR data or application accounts and entitlements first. Mining does not need an approved role catalogue." | The open project has neither HR structure nor access data. Import data on [Imports](imports.md), or check that the right project is open |
| "Bottom-up mining is selected but no valid application access data is loaded" on the Limitations tab | The method is bottom-up and there is no access data to mine. Import accounts and entitlements, or select HR-driven mining |
| "HR-only mining found no population" | An HR-driven run found neither people with an employment in effect nor positions. Import them |
| "HR-only mining proposed no candidate" | Every HR structure is too small or covers the whole population. Nothing is wrong with the run |
| A count of positions or people with a missing or unknown job code, job function or organisation unit on the Limitations tab | Those records are left out of the candidates. Correct them in the HR source and import again |
| An application never appears in a candidate | The Limitations tab names an application whose catalogue was imported without user assignments. Import its assignments |
| A candidate page says the candidate is not part of the current mining run | The candidate belongs to an earlier run. Open the list again |

Other messages are explained in [Common errors](../08-operations-and-troubleshooting/common-errors.md).

Related pages: [Promote a mining candidate to a draft role](promote-a-candidate.md), [Technical roles](technical-roles.md), [Business roles](business-roles.md), [Data quality](data-quality.md).
