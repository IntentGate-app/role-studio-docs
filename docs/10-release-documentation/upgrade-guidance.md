---
id: rs.10.upgrade-guidance
title: Upgrade guidance
part: 10-release-documentation
edition: macos
status: accepted
acceptance: accepted
publish: true
doc_state: written
version: macOS 1.4.0
nav_order: 4
summary: Which upgrade procedure to follow, and what to check before and after an upgrade.
---
# Upgrade guidance

This page points to the right upgrade procedure for your edition and says what to check before and after an upgrade.

For Role Studio macOS, follow [Upgrade Role Studio on a Mac](../02-installation-and-deployment/macos-upgrade.md). In short: back up the data folder, quit Role Studio, replace the application from the new disk image and open it again. Projects from earlier releases, including projects created with earlier RBAC Workbench versions, open unchanged. Going back to an earlier release means restoring the backup made before the upgrade.

Before any upgrade, read the [release notes](macos-1-4-0-release-notes.md) and [Known limitations](known-limitations.md) of the new release, and make sure no import or report generation is running. After the upgrade, open a project, check that its imports, roles and audit trail are there, and check that the audit trail reports its records as intact.

Related pages: [Upgrade Role Studio on a Mac](../02-installation-and-deployment/macos-upgrade.md), [Compatibility](compatibility.md).
