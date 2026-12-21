---
id: rs.09.data-model
title: Data model
part: 09-technical-reference
edition: macos
status: accepted
acceptance: accepted
publish: true
doc_state: written
version: macOS 1.4.0
nav_order: 3
summary: The access model, people and eligibility, role versions and governance that Role Studio works with.
---
# Data model

This page describes the model Role Studio works with: the objects you import, the objects you design, and how they relate. It is meant for architects and implementers who want to understand what Role Studio's pages and reports are built on. The fields of each import category are listed in [Import file formats](../05-integration-guide/import-file-formats.md).

## The access model

Role Studio models access in five levels, from the business view down to the technical one:

1. A **business role** describes what a group of people needs for their work, for example the accounts payable clerk of a legal entity.
2. A business role grants one or more **access profiles**. An access profile bundles the access needed in one application.
3. Each access profile belongs to one **application**.
4. An access profile grants **entitlements** in its application: a directory group, an application role, a licence or, for SAP, an SAP role.
5. An entitlement can carry **fine-grained permissions**, such as SAP authorisation objects and transaction codes.

Business roles are classified in four tiers. Tier 1 is general birthright access that everyone receives. Tier 2 is organisational birthright access, derived from organisation unit, legal entity, location or country. Tier 3 is a functional business role and tier 4 a specialist role. Tiers 1 and 2 are always assigned automatically, tier 4 always on demand, and tier 3 either way. Tiers classify roles. They do not decide which access wins when roles overlap.

## People and eligibility

People come from the HR data. Each person has a person key, a worker type and an identity type (human, non-human or AI agent), and has effective-dated employment records with a job code, organisation unit, legal entity and location. Job codes belong to job functions. Applications and their accounts come from the access extracts, and each account is matched to a person as described in [Account correlation](../05-integration-guide/account-correlation.md).

An eligibility rule decides who receives an automatic role. It compares a person's attributes on the project's evaluation date with values. The attributes are job function, job code, position type, organisation unit, legal entity, location, country, worker type, identity type and employment class. The operators are equals, not equals, in a list, not in a list, and under, which matches an organisation unit and everything below it. Conditions are grouped: a person is eligible when every condition of at least one group holds.

## Role versions and their status

A business role is designed in versions. A version moves through the approval gates (initiation, discovery, engineering, validation, approval, publication and periodic review), and its status shows where it stands:

| Status | Meaning |
|---|---|
| Requested | Created, waiting for initiation |
| Draft | Initiated, in discovery |
| In Design | Being engineered |
| Submitted | Engineering complete, waiting for validation |
| Validated | Validated, waiting for approval |
| Approved | Approved, not yet published |
| Published | Published for implementation |
| Under Review | Published, with a periodic review open |
| Suspended | Temporarily withdrawn |
| Retired | Withdrawn permanently |
| Rejected | Not approved |

A version can be edited only while it is Requested, Draft, In Design or Rejected. After that, a change needs a new version, which starts the gates again. Validation and approval cannot be recorded by someone who designed the version. [Approvals and publication](../04-user-manual/approvals-and-publication.md) explains each gate and who decides it.

The governance register records who is accountable for what: the business authority owner, role owner, application owner, risk and compliance owner and other governance roles, by business domain or application. Role Studio resolves the accountable party for every gate decision and every access finding from the register, so the register, not an access role in Role Studio, decides who may approve. Segregation of duties rules compare two functions, each a set of entitlements or roles, and report people who hold both.

Related pages: [Glossary](../01-product-overview/glossary.md), [Business roles](../04-user-manual/business-roles.md), [Eligibility](../04-user-manual/eligibility.md), [Responsibilities](../04-user-manual/responsibilities.md), [IGA package](../05-integration-guide/iga-package.md).
