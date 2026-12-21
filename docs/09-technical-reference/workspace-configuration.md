---
id: rs.09.workspace-configuration
title: Configuration reference
part: 09-technical-reference
edition: macos
status: accepted
acceptance: accepted
publish: true
doc_state: written
version: macOS 1.4.0
nav_order: 4
summary: What can be configured in Role Studio macOS, in the application and by IT administrators.
---
# Configuration reference

This page says what can be configured in Role Studio macOS and where. Most of the product's behaviour is fixed by design, so that results are the same on every Mac and can be explained later.

## Settings you change in the application

Each project has an organisation code, set when the project is created, and an evaluation date, which you move forward on [Project and members](../04-user-manual/project-and-members.md). The column choices that teach Role Studio the column names of your extracts are saved per project on [Imports](../04-user-manual/imports.md). Everything else that shapes the results is data you import or design: the HR data, the governance register, roles, profiles, eligibility rules and SoD rules.

The thresholds that role mining and the readiness checks use, and the rules for matching accounts to people, are product defaults in Role Studio macOS 1.4.0. They are not editable in the application. [Algorithms and limitations](algorithms-and-limitations.md) describes how role mining behaves, and [Account correlation](../05-integration-guide/account-correlation.md) how accounts are matched.

Do not edit or add files in the data folder. Role Studio checks the integrity of what it stores, and a file changed outside the application can make a project unusable.

## Settings for IT administrators

The packaged application reads `RBW_STANDALONE_HOME` itself when it starts. Its local service accepts only three `RBW_` settings, and ignores every other `RBW_` setting and every value that is not valid; the log names each ignored setting, without its value:

| Setting | Effect |
|---|---|
| `RBW_STANDALONE_HOME` | Uses another folder as the data folder. It must be an absolute path to a folder on the Mac that is owned by the user and private to them, not inside the application and not in a synchronised folder. If the value is not acceptable, Role Studio does not start. Read by the application, not by its local service |
| `RBW_LOG_LEVEL` | Sets the detail of the log file: `debug`, `info` (the default), `warn` or `error`. The log never contains secrets |
| `RBW_SESSION_IDLE_MINUTES`, `RBW_SESSION_ABSOLUTE_HOURS` | Shorten the sign-in session: 1 to 30 minutes of inactivity, and 1 to 8 hours in total. The defaults of 30 minutes and 8 hours are the maximum, so these settings can only make a session shorter |

The application cannot be started with debugging or developer tools enabled. Options that would open a debugging port stop the start.

Related pages: [Data folder and backup on a Mac](../06-administration/macos-data-folder-and-backup.md), [Log file on a Mac](../08-operations-and-troubleshooting/macos-log-file.md), [Security and privacy on a Mac](../07-security-and-privacy/macos-security-and-privacy.md).
