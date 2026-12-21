---
id: rs.10.compatibility
title: Version compatibility
part: 10-release-documentation
edition: macos
status: accepted
acceptance: accepted
publish: true
doc_state: written
version: macOS 1.4.0
nav_order: 2
summary: Supported macOS versions and hardware, and how projects from earlier versions are treated.
---
# Version compatibility

This page states which systems each edition runs on and how projects carry over between versions.

Role Studio macOS 1.4.0 runs on Macs with Apple silicon and macOS 11 Big Sur or later. The release is built only for Apple silicon; there is no build for Intel-based Macs. It is distributed as a disk image signed with an Apple Developer ID and notarised by Apple.

Role Studio stores its projects in the data folder of the earlier RBAC Workbench product, `~/Library/Application Support/RBAC Workbench`, and the folder keeps that name. Projects created with earlier RBAC Workbench versions on the same Mac user account therefore open in Role Studio 1.4.0 without an export or import step. Quit the earlier version before you start Role Studio; two copies cannot use the same data at the same time, and Role Studio refuses to start while another copy is open.

Before you go back to an earlier version, ask support whether that version can open data that Role Studio 1.4.0 has used, and keep a copy of the data folder made while Role Studio was not running.

