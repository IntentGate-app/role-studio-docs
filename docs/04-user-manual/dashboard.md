---
id: rs.04.dashboard
title: Dashboard
part: 04-user-manual
edition: macos
status: accepted
acceptance: accepted
publish: true
doc_state: written
version: macOS 1.4.0
nav_order: 2
summary: Screen reference for the dashboard.
---
# Dashboard

The Dashboard is the project's status page. Open it from the sidebar under Home, with Command-2, or with File › Home (Shift-Command-H). Every access role can see it, but not everyone sees the same page: people who run the programme see the whole project, and people who only decide on their own roles see their own scope.

![Enterprise dashboard of the fictional Northwind Appliances demonstration project after the demonstration data was loaded: nine items waiting for a decision, the role lifecycle with 0 of 38 roles production-ready, the warning that production publication fails closed, and the bars of What blocks production](../images/macos/dashboard-demonstration-data-loaded.png)

*Figure: The dashboard of the demonstration project.*

![Annotated screenshot of the Dashboard, with 6 numbered callouts that the list below the figure explains](../images/macos/dashboard-demonstration-data-loaded-annotated.png)

*Figure: The Dashboard, annotated.*

1. Enterprise dashboard: the page heading for operators, the IAM Product Owner, HR and management viewers.
2. Reports & publishing: the button operators get in the page heading.
3. Waiting for a decision: the decisions waiting in the project.
4. Role lifecycle: where the business roles stand in their lifecycle.
5. Publication fails closed: no role can become production-ready while no approved evidence system is connected.
6. What blocks production: the readiness checks and how many roles fail each one.

## Before you start

Nothing needs to be prepared. The Dashboard works on whatever the open project holds and fills in as data is imported, roles are designed and responsibilities are mapped. In a new project it shows the first steps instead, as described under An empty project.

## The enterprise view

Workbench operators, the IAM Product Owner, HR and management viewers see the page headed Enterprise dashboard. It shows, for the whole project, where the business roles stand in their lifecycle, the readiness checks that block production and how many roles fail each one, one panel for each of the four capabilities (role engineering, role mining, reconciliation and governance), a data strip with the size and confidence of the imported data, and the decisions waiting in the project. Operators also get a Reports & publishing button in the page heading. [Understand the dashboard](../03-getting-started/understanding-the-dashboard.md) explains every figure on this view and how to read it.

## The business view

People whose only access roles are Business Role Owner, Application Owner or Governance approver see a page headed with the number of decisions waiting for them, such as "3 decisions are waiting for you", or "Nothing is waiting for your decision". The note under the heading names the business domains their view is scoped to through the governance register. The page then shows:

- **Your decisions**, the same items as the decisions on My Work, with a link to View all in My Work. Each item opens the role or finding where you decide.
- **Roles in your scope**, with each role's status, its next step and who it is with. "You" marks the roles where the next step is yours.
- Three tiles: how many roles are governance-ready, how many segregation-of-duties findings are in your scope (for those who can see segregation of duties), and how many reports you may download.
- **Enterprise summary (aggregates)**, folded away, with the lifecycle, the four capability panels and the data strip for the whole project. It contains totals only, never person-level data.

On both views, when no approved evidence system is connected, the page states that no role can become production-ready yet because publication fails closed until verified approval evidence is possible.

## An empty project

In a project without imported data and without roles, the Dashboard shows the project name with "is empty" and the first steps instead: Import extracts, which needs the Workbench operator role, and Map responsibilities, which works without any HR or access data.

On a Mac, an operator also sees Load demonstration data; see [Try Role Studio with demonstration data](../03-getting-started/demonstration-data.md).

If the Dashboard reports that the project is empty although you imported data, check the project switcher: each project keeps its own data, and an import goes into the project that was open at the time.

Nothing on the Dashboard changes the project. Its links open the pages where work is done.

## What you should see

Until their data exists, the capability panels show a short note instead of figures: "No role design loaded yet." for role engineering, "No observed access imported yet." for role mining and "Needs intended and observed access." for reconciliation. The Data strip shows the number of identities, entitlements and account assignments, the data-quality blockers out of all data-quality findings, and the rows quarantined.

## Check it worked

Use the Data strip as a quick check after each import. The number of identities changes after an HR extract, and the entitlements and account assignments after an application extract. A blocker count above zero means that Data quality has Blocker issues, which the Data quality link in the strip opens.

## If it fails

If the Dashboard still reports that the project is empty after an import, see An empty project above. The Data quality link in the strip is shown only to people who may view HR data. Other messages are explained in [Common errors](../08-operations-and-troubleshooting/common-errors.md).

Related pages: [My Work](my-work.md), [Business roles](business-roles.md), [Reports and publishing](reports-and-publishing.md).
