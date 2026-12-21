---
id: rs.04.project-and-members
title: Project and members
part: 04-user-manual
edition: macos
status: accepted
acceptance: accepted
publish: true
doc_state: written
version: macOS 1.4.0
nav_order: 22
summary: Opening, creating and archiving projects, managing members and moving the evaluation date.
---
# Project and members

A project is a self-contained piece of role engineering work: its own imported files, role design, governance register, decisions, history, audit trail and results. Nothing is shared between projects. Use a separate project for each organisation or scope you work on, and a separate one again for trials, so that test imports never touch real work.

Project & members is where you open, create, archive and reactivate projects, manage who may open a project, and move a project's evaluation date. Open it with Settings (Command-comma) from the application menu, or with File › Switch Project (Shift-Command-P). Every user sees the projects they may open. Creating projects and changing members, the lifecycle and the evaluation date need the Workbench operator or IAM Product Owner access role. On a Mac the local operator has them.

## Open a project

Your projects lists each project with its status, its members, when it was created and the actions you may take. Choose Open next to a project to make it the open project. The open project's name appears in the header of every page, and everything you do from then on happens in that project. An archived project opens read-only.

On a Mac, Role Studio remembers the project you opened last and opens it again the next time you start Role Studio. If that project can no longer be opened, the primary project opens instead.

The primary project, called LOCAL on a Mac, is open to every user of the installation. It has no member list and no lifecycle actions.

## Members and lifecycle

Below the project list, the open project's section shows its status, its number of members, its evaluation date and the date of the last import, followed by its members. Members may open the project. What they may see and decide still depends on their access role and on the governance register, and membership never gives decision authority.

To add someone, open Add a member, choose the person under Person known to the workbench and choose Add member. To end a membership, choose Remove next to the person. You cannot end your own membership. Ended memberships are kept under Former members as history and never give access, and every change is recorded in the project's audit trail. On a Mac there is normally one member: the person signed in as the local operator.

The list under Person known to the workbench holds the people who have signed in or are mapped in the identity mapping; nobody is looked up outside Role Studio. Someone who is not listed can be added by sign-in subject: enter the Sign-in subject as My access shows it, optionally the Tenant id, and choose Add by sign-in subject.

When a project's work is finished, archive it under Project lifecycle. Archiving makes the project read-only: its members can still open it to inspect its data, results, membership history and audit evidence, but nothing can be changed. Any change is refused with a message such as "project Northwind pilot is archived and read-only. Nothing was changed." Choose Reactivate to make it editable again.

Role Studio has no action that deletes a project. When the data of a finished engagement must be deleted, delete the whole data folder as described in [Data folder and backup on a Mac](../06-administration/macos-data-folder-and-backup.md).

## Move the evaluation date

Eligibility, exceptions, the validity of the governance register, readiness and access findings are all evaluated on the project's evaluation date. It is set when the project is created and is today's date if you leave the As-of date empty.

The evaluation date only moves forward, and never beyond today. To move it, enter the New evaluation date and a Reason, for example "New HR and access extracts imported", and choose Advance evaluation date. Before the date moves, Role Studio records the evaluation at the current date, so earlier results stay explainable. The confirmation reads, for example, "Evaluation date of Northwind pilot advanced from 2026-11-30 to 2026-12-14; the evaluation at 2026-11-30 is recorded in the history." Decisions and evidence never change. Periodic review due dates are always evaluated on today's date, whatever the evaluation date is.

If the evaluation date is already today, no later date can be chosen and Advance evaluation date stays unavailable. That is expected: move the date when new data arrives on a later day.

## Recognise a self-parent organisational root

Some HR systems mark the top of the organisation by letting that unit name itself as its parent. By default Role Studio reports such a unit on [Data quality](data-quality.md) (DQ-HR-016, Blocker) and sets it aside with every unit below it, because a unit that is its own parent can also be a data error.

Screenshot pending update: there is no screenshot of the HR import panel yet. The steps below describe it.

If that unit really is the root of your organisation, switch the setting on:

1. Open Project & members. The HR import panel shows whether the self-parent root is recognised and when, by whom and why it was last changed, or "Never changed: off."
2. Tick Recognise a valid self-parent organisational root.
3. Enter a Reason of at least five characters, for example "unit 1000 is the group root in the HR extract". The reason is kept with the setting.
4. Choose Save HR import setting.

Role Studio confirms that the setting "Recognise a valid self-parent organisational root" is now on for the project, and that the change is in the audit trail. The unit is then read as the root and is still listed on Data quality, now as a Minor finding that names who switched the setting on. The imported data is not changed. The setting recognises exactly one root: when several units name themselves as parent, all of them stay set aside, and a circular hierarchy is always reported. Only the Workbench operator and the IAM Product Owner can change the setting; on a Mac the local operator can. The change is in the audit trail as the action hr_import.settings, with the value before and after.

## Create a project

Open New project at the bottom of the page. The form asks for a Project id of 2 to 31 letters, digits, hyphens or underscores (for example `FY27-PILOT`), a Name, an Organisation code of 2 to 20 such characters (for example `NWA`) and an optional As-of date. Choose Create project. The step-by-step procedure, with the choices to make, is in [Create a project](../03-getting-started/create-a-project.md).

Related pages: [Create a project](../03-getting-started/create-a-project.md), [Access roles](../06-administration/access-roles.md), [Audit trail](audit-trail.md).
