---
id: rs.03.demonstration-data
title: Try Role Studio with demonstration data
part: 03-getting-started
edition: macos
status: accepted
acceptance: accepted
publish: true
doc_state: written
version: 1.4.0
nav_order: 2
summary: Loading the fictional Northwind Appliances company to learn the product without real data.
---
# Try Role Studio with demonstration data

The quickest way to understand Role Studio is to see it working on a complete set of data. The desktop edition includes a generator for a fictional company, Northwind Appliances, with HR records, applications, accounts, entitlements and SAP roles. None of it describes a real person or system, so you can explore, change and delete it freely, and you can use it in training sessions and demonstrations.

![Dashboard of the fictional Northwind Appliances demonstration project after the demonstration data was loaded, with the confirmation that 15 files and 38 roles were loaded](../images/macos/dashboard-demonstration-data-loaded.png)

*Figure: The dashboard after loading the demonstration data (15 files, 38 roles).*

## Load the data

The Load demonstration data button appears on the Dashboard of a project that is still empty, under the heading "Try it with fictional data". It loads into the project you are in, so give the demonstration its own project and keep your real extracts in another.

1. Create a project for the demonstration, for example with the project id `DEMO` and the name "Northwind demonstration". [Create a project](create-a-project.md) explains how.
2. Open that project from the project switcher in the toolbar.
3. Open the Dashboard. Because the project is empty, the page shows the starting steps and, below them, the Load demonstration data button.
4. Choose Load demonstration data. After about half a minute Role Studio reports how many files and roles it loaded and reminds you that the data is fictional.

From then on the toolbar marks the project as containing synthetic data, so it cannot be mistaken for a project with real extracts.

The button is shown only to people who may import data and only in an empty project.

## A short tour

With the demonstration loaded, the Dashboard shows all four capabilities at once, which is the best way to see how they relate. A useful first pass takes about twenty minutes.

Start on the Dashboard and look at What blocks production. It counts, for each readiness check, how many roles fail it, which tells you at a glance whether the gaps are in design, ownership or evidence. Then open Business roles and select a role to read its side panel, then open the role's page to see its eligibility rule, the access profiles it links and where it stands on the approval path. Eligibility shows the same design from the other direction, as job functions against roles.

Next, open Role mining. The candidates there were found in the observed access of the fictional workforce, independently of the role design you just looked at. Select a candidate and compare its coverage and purity with the roles that already exist; the panel tells you when a candidate overlaps an existing role. Access findings then shows where intended and observed access disagree, and Segregation of duties shows the conflicts.

Finally, open Responsibilities to see who is accountable for each domain and application, and Reports & publishing to generate one of the Excel reports. The page explains which report is meant for which audience.

[Understand the dashboard](understanding-the-dashboard.md) explains each part of the Dashboard in more detail.
