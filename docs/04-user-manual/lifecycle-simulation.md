---
id: rs.04.lifecycle-simulation
title: Lifecycle simulation (joiner, mover, leaver)
part: 04-user-manual
edition: macos
status: accepted
acceptance: accepted
publish: true
doc_state: written
version: macOS 1.4.0
nav_order: 8
summary: Simulating role assignments for joiner, mover, leaver, rejoiner, legal-entity change and role retirement.
---
# Lifecycle simulation (joiner, mover, leaver)

Lifecycle simulation shows what the role design would do to a person's access when something happens to them: they join, move to another job, leave, come back, change legal entity, or when a role is retired or suspended. It replays the event against the current design and the HR data and lists every role and entitlement that would be granted, kept or revoked, together with the approvals that would be needed and any new segregation-of-duties conflict. Nothing is executed. The simulation is how you test a design before anyone implements it, and how you explain to HR and the business what a reorganisation will mean for access.

Open the page from the sidebar under Roles. Workbench operators, HR and the IAM Product Owner can use it. It needs HR data and a role design; until both exist, the page says "Needs HR data and a design."

![Lifecycle simulation page with the fictional sample scenarios: the event and person fields, a summary of seven scenarios (a joiner, two movers, a leaver, a rejoiner, a role retirement and a legal-entity change) with their grants and revocations, and the first Grant lines of the detail](../images/macos/lifecycle-simulation-sample-scenarios.png)

*Figure: Lifecycle simulation with the sample scenarios of the demonstration data.*

![Annotated screenshot of the Lifecycle simulation page, with 9 numbered callouts that the list below the figure explains](../images/macos/lifecycle-simulation-sample-scenarios-annotated.png)

*Figure: Lifecycle simulation, annotated.*

1. Event: choose the event, such as JOINER, MOVER or LEAVER.
2. Person key: the person key from the HR data.
3. What changes: new job code, organisation unit, legal entity and location.
4. Role: for ROLE_RETIRE or ROLE_SUSPEND, the role id.
5. Effective date: optional; without one the evaluation date is used.
6. Simulate: runs the simulation.
7. Summary: one line per scenario.
8. Detail: one line per role or entitlement with the change.
9. Change: Grant, Keep, Revoke and the other changes.

## Before you start

The project needs imported HR data and at least one business role; without both the page shows "Needs HR data and a design." Look up the person key in the HR data first. Enter the new job code, organisation unit, legal entity and location as the codes used in your HR extract, not as their names. For a role event, have the role id ready.

## Run a simulation

1. Choose the event: JOINER, MOVER, LEAVER, REJOINER, LE_CHANGE (change of legal entity), ROLE_RETIRE or ROLE_SUSPEND.
2. For an event about a person, enter the person key from the HR data. For a joiner, enter the key the new person will have.
3. Enter what changes. For a joiner, mover or rejoiner, enter the new job code, organisation unit, legal entity and location as far as they change; anything you leave empty keeps the person's current value. For ROLE_RETIRE or ROLE_SUSPEND, enter the role id instead.
4. Optionally enter the effective date. Without one, the project's evaluation date is used.
5. Choose Simulate.

If the page is opened without choosing an event, it runs the sample scenarios from the most recent demonstration data loaded into the data folder, in whichever project that was, also when you work in another project. If demonstration data has never been loaded into the data folder, it says that no sample scenarios are available and asks you to choose an event.

## Read the result

The summary gives one line per scenario with the number of grants and revocations, the number of items that need review, the roles the person may request, the on-demand roles that are not restored, any new segregation-of-duties conflicts and the number of people affected.

The detail gives one line per role or entitlement with the change:

| Change | Meaning |
|---|---|
| Grant | The person gains this entitlement through an automatic role |
| Keep | The person keeps it, before and after the event |
| Revoke | The person loses it. A note flags an entitlement that is privileged and no longer covered by any role. Where a transition period for movers is configured, the change reads Revoke after the number of days |
| Keep (covered by another role) | For a retired or suspended role: the entitlement stays because another role still grants it |
| Requestable | The person becomes eligible for an on-demand role. It is not granted automatically; an access approver decides, with a time limit or JIT for specialist roles |
| ReviewRequired | A mover or legal-entity change keeps an on-demand role that was not granted through eligibility. It is flagged for review by an access approver instead of being revoked automatically |
| NotRestored | A rejoiner held this on-demand role before. It is not restored; it must be requested again |
| Error | The person key was not found in the HR data |

The new SoD column names segregation-of-duties rules that the person would newly violate through the granted access.

These rules follow a deliberate principle: on-demand access is never granted, restored or revoked silently. Only automatic roles change by themselves; everything a person had to request stays a decision for a person.

## An example

In a manufacturing company, a buyer in the purchasing department of the Eindhoven plant moves to quality assurance at the same plant. Simulate MOVER with the buyer's person key, the quality assurance job code and organisation unit, and the date of the move. The detail shows the purchasing roles' SAP entitlements as Revoke, the quality roles' entitlements as Grant, and the plant's birthright access as Keep. If the buyer also held an on-demand role for approving supplier invoices, it appears as ReviewRequired rather than being removed. If the new combination would let one person both create and approve a quality notification, the new SoD column names the rule.

## What you should see

Simulate shows two tables, Summary and Detail. An event you enter appears in the summary as scenario WEB-1, with the person key you entered, or the role id for a role event, and the detail lists its lines under the same scenario id. When the person key is not found, the summary has no line for WEB-1 and only the detail shows it, with the change Error. Without an event, both tables show the sample scenarios instead.

## Check it worked

Check that the summary shows the person key you meant and that the detail has no line with the change Error. The Effective date field shows the project's evaluation date as a hint. A simulation without a date runs on that date, so enter the date of the event when it is a different one. Simulating changes nothing in the project, so you can repeat a simulation with other values as often as you need.

## If it fails

A line with the change Error and the note "person not found in HR data" means that the person key is not in the imported HR data of the open project. Check the key, or import the HR extract that contains the person. For a joiner the key does not have to exist yet. If the page says that no sample scenarios are available, choose an event as described under Run a simulation. Other messages are explained in [Common errors](../08-operations-and-troubleshooting/common-errors.md).

Related pages: [Eligibility](eligibility.md), [Birthright access](birthright-access.md), [Segregation of duties](segregation-of-duties.md), [Worked example: a joiner and a mover in a manufacturing company](example-joiner-and-mover.md).
