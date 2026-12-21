---
id: rs.03.create-a-project
title: Create a project
part: 03-getting-started
edition: macos
status: accepted
acceptance: accepted
publish: true
doc_state: written
version: macOS 1.4.0
nav_order: 3
summary: Projects, their isolation, and how to create and open one.
---
# Create a project

A project is a self-contained piece of work. It keeps its own imported sources, role design, governance register, decisions, history, audit trail and results, and nothing in one project can see or change another. Use a separate project for each organisation you assess, for each clearly separate scope within an organisation, and for training with the demonstration data. Role Studio always has a primary project, which is where you start after installation.

Projects are created and managed on the Project & members page. On a Mac you reach it from the project switcher in the toolbar (All projects and members), with Settings (Command-comma) in the application menu, or with File › Switch Project (Shift-Command-P). Creating a project needs the Workbench operator or IAM Product Owner access role; the local operator of the macOS edition is a Workbench operator.

## Create the project

1. Open Project & members and expand New project at the bottom of the page.
2. Enter a project id. It must be 2 to 31 characters long, start with a letter or digit, and may contain letters, digits, hyphens and underscores; Role Studio stores it in capitals. Choose something you will recognise in reports, such as `FY27-PILOT` or `NWA-ASSESSMENT`. The id cannot be changed later.
3. Enter a name, such as "Fiscal year 2027 pilot". The name is what the project switcher and the reports show.
4. Optionally enter an organisation code of 2 to 20 characters, such as `NWA`, under the same character rules. If you leave it empty, the project id is used, so a project id of more than 20 characters needs an organisation code of its own. The organisation code appears in the names of generated files.
5. Optionally enter an as-of date in the form `2026-11-30`. It becomes the project's first evaluation date. If you leave it empty, today's date is used. A date that does not exist, such as `2026-02-30`, is refused with "as-of date: enter a real date in the form YYYY-MM-DD" and no project is created.
   In Role Studio macOS the field already holds today's date. Choose Calendar to pick another date, or type it in the form `2026-11-30`.
6. Choose Create project. Role Studio confirms with "Project … created - open it to import data", and the project appears in the list.
7. Open the new project with the project switcher. Its Dashboard reports that the project is empty and offers the first steps.

If the id is already in use, Role Studio refuses with "project … already exists" and creates nothing. An id or organisation code that does not meet the length and character rules is refused with a message that states the rule.

## The evaluation date

Eligibility, exceptions, the validity of governance responsibilities, readiness and reconciliation are all evaluated on the project's evaluation date rather than on the computer's date. That keeps results stable while you work through one set of extracts. When you import newer HR and access extracts, advance the evaluation date on Project & members and record why, for example "November HR and access extracts imported". The date only moves forward, and before it moves Role Studio records the evaluation at the current date, so earlier results stay explainable. Periodic review due dates are the exception: they are always evaluated on today's date.

## Archive a project

When the work in a project is finished, archive it on Project & members. An archived project is read-only: you can still open it to inspect its data, results, membership history and audit evidence, but nothing can be changed until it is reactivated. Archiving keeps the record of an assessment intact without the risk of an accidental change.

