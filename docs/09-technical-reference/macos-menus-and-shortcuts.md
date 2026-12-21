---
id: rs.09.macos-menus-and-shortcuts
title: Menus and keyboard shortcuts on a Mac
part: 09-technical-reference
edition: macos
status: accepted
acceptance: accepted
publish: true
doc_state: written
version: 1.4.0
nav_order: 1
summary: Every menu command and keyboard shortcut of the macOS edition.
topics: keyboard, shortcuts, menu, go menu
---
# Menus and keyboard shortcuts on a Mac

Role Studio macOS uses the standard macOS menu bar. The application menu is named IG Role Studio. Commands that open a page load it in the main window; nothing in the menus sends data anywhere.

## Menu commands

| Menu | Command | Shortcut | What it does |
|---|---|---|---|
| IG Role Studio | About IG Role Studio |  | Shows the version with its build number |
| IG Role Studio | Settings… | Command-, | Opens Project & members |
| IG Role Studio | Hide IG Role Studio, Hide Others, Show All | Command-H, Option-Command-H | Standard macOS commands |
| IG Role Studio | Quit IG Role Studio | Command-Q | Stops the local service and quits; your work is already saved |
| File | Home | Shift-Command-H | Opens the Dashboard |
| File | Import Files… | Command-I | Opens Imports |
| File | Reports & Publishing | Command-E | Opens Reports & publishing |
| File | Switch Project… | Shift-Command-P | Opens Project & members, where you choose another project |
| File | Open Data Folder |  | Shows the Role Studio data folder in the Finder |
| File | Cancel Download |  | Cancels a report download in progress; available only while one is running |
| File | Open Reports Folder |  | Shows the `Documents/RBAC Workbench` folder in the Finder |
| File | Close Window | Command-W | Closes the window, which quits Role Studio |
| View | Back, Forward | Command-[, Command-] | Moves through the pages you visited |
| View | Hide Sidebar, Show Sidebar | Control-Command-S | Hides or shows the sidebar; the menu always names the action it will take |
| View | Reload | Command-R | Reloads the current page; saved work is kept |
| View | Actual Size, Zoom In, Zoom Out | Command-0, Command-+, Command-− | Changes the text size |
| View | Enter Full Screen | Control-Command-F | Standard macOS full screen |
| Go | My Work | Command-1 | Opens My Work |
| Go | Dashboard | Command-2 | Opens the Dashboard |
| Go | Business Roles | Command-3 | Opens Business Roles |
| Go | Role Mining | Command-4 | Opens Role Mining |
| Go | Access Findings | Command-5 | Opens Access Findings |
| Go | Imports | Command-6 | Opens Imports |
| Go | Reports & Publishing | Command-7 | Opens Reports & Publishing |

In the Edit menu, Undo, Redo, Cut, Copy, Paste and Select All work as in any macOS application. Find (Command-F) puts the cursor in the current page's own search field, or in the toolbar's search field when the page has none.

The Window menu has the standard macOS commands. Help › Getting Started (F1) opens a one-page guide to the first steps, and Help › Show Log File shows the current log file in the Finder; see [Log file and support information on a Mac](../08-operations-and-troubleshooting/macos-log-file.md).

## Find text on the current page

To find text on the current page with the toolbar's search field:

1. Type the word or phrase in the field and press Return. Role Studio highlights the first match and scrolls it into view.
2. Press Return again for the next match, or Shift-Return for the previous one. The field shows where you are, for example "2 of 5", or says that the text is not on this page.
3. Press Escape to clear the search and the highlight.

On a page with its own filter field, such as the tables on Business roles and Role mining, Command-F puts the cursor in that field instead, and typing there narrows the table to the matching rows.

## Keyboard use and accessibility

The tables on pages such as Business roles and Role mining can be used without a mouse. Up Arrow and Down Arrow move the selection, Return opens the side panel of the selected row, Command-Down Arrow opens the selected item on its own page, and Escape closes the side panel.

Role Studio follows the accessibility settings of the Mac. You turn them on in System Settings › Accessibility, and Role Studio applies them the next time its window becomes active or opens a page.

The control that has keyboard focus, and the focused row of a table, are outlined with a blue focus ring, so you can always see where you are.

Status labels carry a symbol and a word as well as a colour: a filled circle for a good result, a triangle for a warning, a square for a problem, a part-filled circle for information and an empty circle for a neutral state.

Text has a contrast ratio of at least 4.5:1 against its background, in the Light and the Dark appearance. To make borders and dividing lines stronger, turn on Display › Increase contrast. To switch off Role Studio's animations and transitions, turn on Display › Reduce motion.

VoiceOver reads the names of buttons, fields, tables and side panels, and table headings report how the table is sorted. Turn VoiceOver on with Command-F5 or in System Settings › Accessibility › VoiceOver.

To change the text size, choose View › Zoom In (Command-+), View › Zoom Out (Command-−) or View › Actual Size (Command-0). Role Studio keeps the size you chose the next time you open it. Pages use plain words instead of specification codes.

The current limitations, for example at 200 percent zoom, are listed under Accessibility in [Known limitations](../10-release-documentation/known-limitations.md).
