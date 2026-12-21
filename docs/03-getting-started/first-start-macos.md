---
id: rs.03.first-start-macos
title: First start on a Mac
part: 03-getting-started
edition: macos
status: accepted
acceptance: accepted
publish: true
doc_state: written
version: 1.4.0
nav_order: 1
summary: What you see the first time Role Studio opens, the local operator sign-in and how to stop the app.
---
# First start on a Mac

When Role Studio opens, it starts a small service on your Mac that only the application window can talk to, and then shows the main window. There is no browser, no address bar and no sign-in dialog. You are signed in as the local operator: the person using this Mac account. That sign-in is a workstation sign-in and not a corporate identity, which is why the account menu at the top right says "Local operator". There is no Microsoft Entra ID or other single sign-on in the desktop edition, and Role Studio never signs in to Microsoft 365, also when it uses a folder that OneDrive synchronises on the Mac.

![Getting Started guide window from the Help menu, scrolled to the sections Review, approve and report, Stop, and If something goes wrong](../images/macos/getting-started-guide-review-and-stop.png)

*Figure: The Getting Started guide (Help menu).*

![Annotated screenshot of the Getting Started guide window, with 4 numbered callouts that the list below the figure explains](../images/macos/getting-started-guide-review-and-stop-annotated.png)

*Figure: The Getting Started guide, annotated.*

1. Getting Started guide: Help › Getting Started, F1, opens this one-page guide inside the application.
2. Review, approve and report: the first steps for decisions and reports.
3. Stop: choose Quit, Command-Q, or Stop Role Studio in the account menu.
4. If something goes wrong: what to do when the local service stops unexpectedly.

The guide sums up governance responsibility mapping in one line: only Confirmed assignments count. That line is about who may decide. Only a confirmed assignment gives a party the scope to decide, and a new decision from anyone else is refused. A decision already on record from a party whose assignment is proposed or disputed still counts, but only provisionally, and the role cannot become production-ready until that assignment is confirmed. The full rules are on [Responsibilities](../04-user-manual/responsibilities.md).

## The window

The sidebar on the left groups the pages by the kind of work they support. Home holds My Work and the Dashboard. Roles holds Business roles, Access profiles, Eligibility and Lifecycle simulation. Discovery holds Role mining and Technical roles. Assurance holds Access findings, Segregation of duties and Responsibilities. Data holds Imports and Data quality, and Outputs holds Reports & publishing, Reports for you and the Audit trail. The [navigation map](../09-technical-reference/navigation-map.md) describes every page and the few that are reached from elsewhere, such as Project & members from the project switcher.

The toolbar at the top shows the title of the current page, the project switcher, a search field for the current page and the notifications bell. The footer of the sidebar names the edition and version, for example "IG Role Studio · macOS · 1.4.0".

![Annotated screenshot of the main window, with the account menu open, with 8 numbered callouts that the list below the figure explains](../images/macos/account-menu-local-operator-annotated.png)

*Figure: The main window, with the account menu open.*

1. Sidebar: groups the pages by the kind of work they support.
2. Page title: the toolbar shows the title of the current page.
3. Project switcher: Project & members is reached from it.
4. Search field: searches the current page.
5. Notifications bell: opens Notifications.
6. Account menu: shows Local operator, a workstation sign-in and not a corporate identity.
7. Stop Role Studio: stops Role Studio; your work is saved as you make it.
8. Sidebar footer: names the edition and version.

The window can be made as small as 1024 by 640 pixels. Below a width of 1280 pixels, the side panel that opens when you select a row in a table overlays the page instead of sitting beside it. You can hide the sidebar with View › Hide Sidebar (Control-Command-S) and show it again with the same command.

The window has no separate title bar. Its close, minimise and zoom buttons sit at the top left, over the sidebar.

Role Studio follows the appearance of your Mac and has no appearance setting of its own. To change it, open System Settings › Appearance and choose Light, Dark or Auto. The window changes at once, without a restart, and your work is not affected.

## What to do first

A new installation opens on My Work, which is empty until there is work assigned to you. Two paths lead from here.

If you want to learn the product before touching real data, open the Dashboard and choose Load demonstration data. Role Studio fills a project with the fictional company Northwind Appliances in about half a minute. [Try Role Studio with demonstration data](demonstration-data.md) suggests a short tour.

If you are ready to work with your own extracts, [create a project](create-a-project.md) for them and then [import your first data](import-your-first-data.md). Keep real workforce data out of Role Studio until your organisation's security and privacy approvals are in place.

Help › Getting Started (F1) opens a one-page guide inside the application with the same first steps.

## Saving and stopping

Role Studio saves every change as you make it; there is no Save command for your work. To stop, choose Quit IG Role Studio (Command-Q) or Stop Role Studio in the account menu. The next time you open the application, your projects are there as you left them.

If the local service stops unexpectedly, Role Studio restarts it and tells you with the message "The workbench was restarted". Repeat the action you were doing if it did not complete. If a large analysis keeps the window busy, Role Studio shows the message "IntentGate Role Studio is not responding" with the choices Wait and Reload. Waiting is usually right; Reload keeps all saved work. Other start-up messages are explained in [Start-up and service messages on a Mac](../08-operations-and-troubleshooting/macos-start-up-messages.md).
