---
id: rs.05.iga-package
title: Vendor-neutral IGA package
part: 05-integration-guide
edition: macos
status: accepted
acceptance: accepted
publish: true
doc_state: written
version: macOS 1.4.0
nav_order: 5
summary: The vendor-neutral IGA package: what it contains and how implementers use it.
---
# Vendor-neutral IGA package

The IGA package is how a role model designed in Role Studio reaches the identity governance platform that will run it, such as SailPoint, Saviynt or Omada. It is a vendor-neutral JSON document: it describes the business roles, their eligibility rules, access profiles, entitlements and segregation of duties rules in one structure, without assuming any particular platform. The implementation team maps it to the platform's own objects. Role Studio does not connect to the platform itself.

This page is for the people who implement the roles. How to create a package is described in [Reports and publishing](../04-user-manual/reports-and-publishing.md).

## What the package contains

The package is a single `package.json` file. Its manifest identifies the package and the data it was built from:

| Manifest field | Meaning |
|---|---|
| `package_id` | The package's id, `PKG-` followed by twelve characters derived from its content. The same content always gives the same id |
| `package_status` | `production` or `draft` |
| `note` | Why the package has its status. A draft says that at least one included role failed a readiness check |
| `contract_version` | The version of the package format, currently 1.2.0 |
| `org_code`, `as_of_date` | The project's organisation code and evaluation date |
| `roles` | The number of roles in the package |
| `inputs` | The SHA-256 checksum of every active import the package was built from |

The body holds five sections:

| Section | Content per item |
|---|---|
| `roles` | Role id and version, name, business domain, tier, assignment method (automatic or on demand), business purpose, job functions, eligibility rules, access profiles, time limits and just-in-time flag, risk level, review frequency, owners by governance role, status, the recorded approvals, the approval basis, the evidence state, and whether the role is production-ready |
| `access_profiles` | The profiles the roles use, with their application and entitlements |
| `entitlements` | Each entitlement with its application, its key in the source system, its type, whether it is privileged, and its fine-grained permissions |
| `sod_rules` | Each segregation of duties rule with the functions it compares and their members |
| `governance` | The current governance register, and a note on what counts as production approval |

Eligibility rules are written as groups: a person is eligible when all conditions of at least one group hold. Each condition has an attribute, an operator and a value. For the operators IN and NOT_IN the value is a list.

The package contains no person-level data: no people, accounts or individual assignments.

Next to `package.json`, Role Studio writes a `roles.csv` summary with one line per role (role id, version, tier, assignment method, status, approval basis and production readiness) in the project's data folder. The download on Reports and publishing gives you `package.json`.

## Draft and production packages

A package is production only when every role in it passes all readiness checks, including verified approval evidence. In this release no approved evidence system is integrated, so packages are drafts. A draft is suitable for designing and testing the implementation in a test environment. It must not be used to configure production access.

Packages are never changed after they are written. Exporting the same content again gives the same package id. Changed content gives a new package with a new id, and the Packages table on Reports and publishing lists every package with its checksum.

Related pages: [Reports and publishing](../04-user-manual/reports-and-publishing.md), [Approvals and publication](../04-user-manual/approvals-and-publication.md), [Data model](../09-technical-reference/data-model.md).
