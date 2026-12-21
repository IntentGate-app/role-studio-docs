---
id: rs.04.notifications
title: Notifications
part: 04-user-manual
edition: macos
status: accepted
acceptance: accepted
publish: true
doc_state: written
version: macOS 1.4.0
nav_order: 24
summary: Assignments, decisions and changes in the open project that concern you.
---
# Notifications

Notifications tells you what has changed in the open project that concerns you: roles assigned to you, gate decisions on roles you are responsible for, and changes to the project and to your access. Each notification links to the object it is about. You act there, because nothing on this page records a decision.

Open the page with the bell at the top right. Every signed-in user can open it, and it always shows the signed-in person's own notifications in the open project.

![Notifications page in the fictional demonstration project, headed Unread with 0 notifications, with the message You are up to date, a link to My Work and Show all (0)](../images/macos/notifications-up-to-date.png)

*Figure: Notifications when you are up to date.*

![Annotated screenshot of the Notifications page, with 4 numbered callouts that the list below the figure explains](../images/macos/notifications-up-to-date-annotated.png)

*Figure: Notifications, annotated.*

1. Bell: opens the page.
2. Unread: the page opens on Unread, newest first.
3. Show all: includes notifications you have already read.
4. Up to date: when nothing is waiting, the page points to My Work.

## Before you start

Nothing needs to be set up. A notification appears when something happens in the open project that concerns you: a Role Engineer assignment, a gate decision, a new project member, a change to the project's status, or a change to how sign-ins are mapped to governance parties. On a Mac the local operator is not mapped to a governance party and records no gate decisions, so the list is often empty and the page reads "You are up to date."

## Read and clear notifications

The page opens on Unread, newest first. Each row says what happened, why you see it, when it happened, and has an Open link to the role, decision or project concerned. A New label marks unread items, and the second line of each item shows its kind: Assignment, Decision, Project or Access.

Choose Show all (n) to include notifications you have already read, and Show unread only (n) to go back; n is the number of notifications in each view. Choose Mark all as read when you have dealt with the list. Role Studio confirms "All notifications marked as read", or "You are up to date - nothing changed" if there was nothing unread. When nothing is waiting, the page says "You are up to date." and points to [My Work](my-work.md), which lists everything that needs your action.

## Where notifications come from

Notifications are derived from the project's audit trail each time you open the page. Only how far you have read is stored, and marking them as read is itself recorded in the audit trail. In an archived project, Mark all as read is refused like every other change.

## What you should see

The heading reads Unread followed by the number of unread notifications, or All notifications after Show all. The table has the columns What happened, Why you see it, When and Open, newest first.

## Check it worked

After Mark all as read, the confirmation "All notifications marked as read" appears, the unread view reads "You are up to date.", and Show all lists the same notifications without the New label. The [audit trail](audit-trail.md) records how far you have read: enter `notification.` under Action starts with to see it.

## If it fails

Mark all as read is shown only while something is unread. In an archived project it is refused with "project … is archived and read-only. Nothing was changed."; an operator or the IAM Product Owner can reactivate the project on [Project and members](project-and-members.md) if the work should continue. Other messages are explained in [Common errors](../08-operations-and-troubleshooting/common-errors.md).

Related pages: [My Work](my-work.md), [Audit trail](audit-trail.md).
