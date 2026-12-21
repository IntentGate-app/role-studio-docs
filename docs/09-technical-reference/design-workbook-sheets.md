---
id: rs.09.design-workbook-sheets
title: Design Workbook sheets
part: 09-technical-reference
edition: macos
status: accepted
acceptance: accepted
publish: true
doc_state: written
version: 1.4.0
nav_order: 7
summary: The editable sheets of the Design Workbook, column by column, with the columns that must be filled and what to enter.
---
# Design Workbook sheets

This reference lists the editable sheets of the Design Workbook, the Excel copy of the role design that you download and apply on Imports. [Design Workbook](../04-user-manual/design-workbook.md) explains how to download, edit and apply it, and when Role Studio refuses a workbook. Each table gives the column name as it appears in the header row, whether the column must be filled in every row you add, and what to enter, taken from the description that the workbook itself shows for the column. Values separated by a slash are the choices the column accepts. Dates are written as `YYYY-MM-DD`, and yes or no as `Y` or `N`.

Sheets whose names start with REF_ are reference data generated from the project, such as its job functions and organisation units. Do not edit them: a workbook with edits on a read-only sheet is refused. Keep the header rows as they are, do not merge cells, and apply the workbook in the same sitting in which you downloaded it: a workbook is refused when the design changed after its download.

## Parties and the governance register

The parties are the people, teams and functions that take governance roles, and the register says which party is accountable for what. Gate decisions and the deliverables name the parties that the register resolves.

**Parties**

| Column | Required | What to enter |
|---|---|---|
| `party_id` | yes | Stable id of a person, team or function |
| `display_name` | yes | Name shown in reports |
| `party_type` | yes | Person / Team / Function |
| `external_ref` | no | Reference in HR / directory (optional) |
| `active` | yes | Y / N |

**Governance_Register**

| Column | Required | What to enter |
|---|---|---|
| `assignment_id` | yes | Stable id (e.g. GA-0001); a change = a new version_no |
| `version_no` | yes | 1, 2, ... the latest version is effective; earlier versions are history |
| `process` | yes | Role governance / Identity lifecycle (JMLR) / Any |
| `activity_id` | no | Framework activity (REF_Framework_RACI) or * for every activity of this governance role |
| `governance_role` | yes | Framework governance role - never inferred from job titles |
| `responsibility_space` | no | Responsibility space (default derived from the governance role) |
| `business_domain` | yes | Business domain code, or * for enterprise-wide |
| `org_scope` | no | Optional organizational scope (documentation) |
| `app_scope` | no | Application id, or * |
| `object_type` | yes | GLOBAL / DOMAIN / APPLICATION / ROLE (most specific scope wins) |
| `object_id` | no | Role id or application id for ROLE / APPLICATION scope |
| `party_id` | no | Actor (Parties); empty only when Vacant |
| `status` | yes | Proposed / Confirmed / Vacant / Disputed / Retired |
| `decision_authority` | no | Decision rights held |
| `decision_limits` | no | Limits of the decision authority |
| `valid_from` | no | ISO date |
| `valid_to` | no | ISO date |
| `substitute_party_id` | no | Authorized substitute / delegate |
| `substitute_valid_to` | no | End of the delegation (required with a substitute) |
| `evidence_ref` | no | Evidence of confirmation (required for Confirmed) |
| `changed_on` | yes | ISO date of this version |
| `change_note` | no | What changed and why |

## Roles, eligibility and access profiles

**Roles**

| Column | Required | What to enter |
|---|---|---|
| `role_id` | yes | Stable id, e.g. ROLE-T3-AP. Never reuse. |
| `version_no` | yes | Change after approval = new version |
| `tier` | yes | T1 / T2 / T3 / T4 |
| `role_name` | yes | Business name |
| `business_domain` | yes | Business domain owning the role; resolves its governance actors |
| `description` | yes | What the role covers |
| `business_purpose` | yes | Business purpose |
| `scope_note` | no | Scope and boundaries |
| `assignment_method` | yes | Automatic / OnDemand (T1/T2 Automatic, T3 either, T4 OnDemand) |
| `identity_types_allowed` | yes | Human (non-human identities do not receive human business roles) |
| `risk_level` | yes | Low / Medium / High |
| `review_frequency_months` | yes | Periodic review interval |
| `ttl_days` | no | T4: time-to-live days unless JIT |
| `jit_required` | no | T4: Y if just-in-time |
| `justification_for_automatic` | no | T3 Automatic: why automation is justified |
| `origin` | yes | TopDown / Candidate:<id> / Imported |
| `supersedes_version_no` | no | Previous version |
| `last_review_date` | no | Informational only: the last completed review is derived from the approval, publication and review decisions |

**Role_Job_Functions**

| Column | Required | What to enter |
|---|---|---|
| `role_id` | yes | Role |
| `version_no` | yes | Role version |
| `job_function_id` | yes | HR job function |
| `relation` | yes | Primary / Contributing |

**Eligibility_Rules**

| Column | Required | What to enter |
|---|---|---|
| `rule_id` | yes | Stable id |
| `role_id` | yes | Role |
| `version_no` | yes | Role version |
| `rule_group` | yes | Same group = AND; groups are OR-ed |
| `attribute` | yes | Static HR attribute only |
| `operator` | yes | EQ / NE / IN / NOT_IN / UNDER |
| `value` | yes | Value; IN / NOT_IN values separated by ; |
| `valid_from` | no | ISO date |
| `valid_to` | no | ISO date |

**Access_Profiles**

| Column | Required | What to enter |
|---|---|---|
| `profile_id` | yes | Stable id |
| `version_no` | yes | Profile version |
| `app_id` | yes | One application per profile |
| `profile_name` | yes | Name |
| `description` | yes | Capability granted |
| `owner_party_id` | yes | Application Owner |
| `origin` | yes | TopDown / Candidate:<id> / Imported |

**Profile_Entitlements**

| Column | Required | What to enter |
|---|---|---|
| `profile_id` | yes | Profile |
| `version_no` | yes | Profile version |
| `app_id` | yes | Application |
| `entitlement_key` | yes | Entitlement key as in the source |
| `mandatory` | yes | Y = required in reconciliation |
| `rationale` | no | Why |

**Role_Profiles**

| Column | Required | What to enter |
|---|---|---|
| `role_id` | yes | Role |
| `version_no` | yes | Role version |
| `profile_id` | yes | Access profile |
| `rationale` | yes | Why |

Rules in the same rule group must all hold; a person who meets any one group is eligible. The operator `UNDER` applies to organisation units only and includes the units below.

## Segregation of duties and exceptions

**SoD_Functions**

| Column | Required | What to enter |
|---|---|---|
| `sod_function_id` | yes | Stable id |
| `name` | yes | Business capability |
| `description` | no | Description |

**SoD_Function_Members**

| Column | Required | What to enter |
|---|---|---|
| `sod_function_id` | yes | Function |
| `member_type` | yes | Permission / Entitlement / Profile / Role |
| `member_ref` | yes | Permission/Entitlement: APP:KEY; Profile id; Role id |

**SoD_Rules**

| Column | Required | What to enter |
|---|---|---|
| `sod_id` | yes | Stable id |
| `name` | yes | Rule name |
| `left_function_id` | yes | Function A |
| `right_function_id` | yes | Function B |
| `severity` | yes | Critical / High / Medium |
| `regulatory_ref` | no | Reference |
| `business_requirement_owner` | yes | Business requirement owner |
| `rule_design_owner` | yes | Rule design owner |
| `control_owner` | yes | Control owner |
| `status` | yes | Active / Inactive |

**SoD_Mitigations**

| Column | Required | What to enter |
|---|---|---|
| `mitigation_id` | yes | Stable id |
| `sod_id` | yes | Rule |
| `scope` | yes | Identity / Role |
| `scope_id` | yes | Person key or role id |
| `control_description` | yes | Compensating control |
| `owner_party_id` | yes | Owner |
| `valid_to` | yes | ISO date |
| `evidence_ref` | yes | Evidence |

**Exceptions**

| Column | Required | What to enter |
|---|---|---|
| `exception_id` | yes | Stable id |
| `person_key` | yes | HR person key |
| `app_id` | no | Application |
| `entitlement_key` | no | Entitlement key |
| `role_id` | no | Or: role id |
| `justification` | yes | Justification |
| `approver_party_id` | yes | Approver of record |
| `valid_from` | yes | ISO date |
| `valid_to` | yes | ISO date |
| `evidence_ref` | yes | Evidence |

## Decisions, kept as history only

Reviewers can write down in these sheets what they decided in a workshop. Role Studio keeps those entries as history and never counts them as gate decisions: a gate decision is recorded in Role Studio by the person who holds the authority. See [Approvals and publication](../04-user-manual/approvals-and-publication.md).

**Decisions**

| Column | Required | What to enter |
|---|---|---|
| `decision_id` | yes | Stable id |
| `object_type` | yes | ROLE |
| `object_id` | yes | Role id |
| `object_version` | yes | Role version |
| `gate` | yes | G1-INIT ... G7-REVIEW, SUSPEND, REINSTATE, RETIRE |
| `outcome` | yes | Pass / Fail / Approved / Rejected / ReturnForRevision / Opened |
| `decided_by_party_id` | yes | Party |
| `acting_as_role` | yes | Must be the accountable governance role |
| `decided_on` | yes | ISO date |
| `evidence_ref` | no | Ticket / signed document / IGA approval id |
| `evidence_sha256` | no | SHA-256 of the evidence |
| `approval_basis` | yes | RecordedAttestation / ExternalAuthenticated |
| `package_id` | no | Publish step: export package id |
| `notes` | no | Notes |

**Candidate_Decisions**

| Column | Required | What to enter |
|---|---|---|
| `run_id` | yes | Mining run id |
| `candidate_id` | yes | Candidate |
| `decision` | yes | AcceptAsProposal / MergeInto / Reject / Defer |
| `target_role_id` | no | Role id |
| `decided_by_party_id` | yes | Role Owner |
| `decided_on` | yes | ISO date |
| `rationale` | yes | Why |

**Recon_Decisions**

| Column | Required | What to enter |
|---|---|---|
| `item_key` | yes | Reconciliation item key |
| `resolution` | yes | Allowed resolution |
| `decided_by_party_id` | yes | Validator |
| `acting_as_role` | yes | Role Owner / Business Authority Owner / Application Owner |
| `decided_on` | yes | ISO date |
| `evidence_ref` | no | Evidence |
| `rationale` | yes | Why |

## Mapping technical roles

Map_Technical_Roles lists the technical roles and entitlements observed in the imported data. Its first columns are filled by Role Studio. To map a technical role into an access profile, fill the columns whose description starts with EDIT, usually by filtering the sheet and filling down.

| Column | What it holds |
|---|---|
| `app_id` | Application |
| `entitlement_key` | Technical role / entitlement (observed) |
| `entitlement_type` | Type |
| `description` | Source description |
| `holders` | Current holders |
| `profile_id` | EDIT: access profile to map into |
| `version_no` | EDIT: profile version (default 1) |
| `mandatory` | EDIT: Y/N (default Y) |
| `rationale` | EDIT: rationale |

Related pages: [Design Workbook](../04-user-manual/design-workbook.md), [Business roles](../04-user-manual/business-roles.md), [Access profiles](../04-user-manual/access-profiles.md), [Responsibilities (governance register)](../04-user-manual/responsibilities.md), [Deliverables of Role Studio on a Mac](../01-product-overview/macos-deliverables.md).
