---
id: rs.01.what-is-role-studio
title: What Role Studio is
part: 01-product-overview
edition: macos
status: accepted
acceptance: accepted
publish: true
doc_state: written
version: macOS 1.4.0
nav_order: 1
summary: The problems Role Studio addresses, its four capabilities and how the work flows from data to approved roles.
---
# What Role Studio is

Most organisations that start a role-based access control (RBAC) programme already have plenty of access and very little structure. People accumulate entitlements as they move between jobs, SAP roles are copied rather than designed, and nobody can say with confidence who approved a given role or why a given person holds it. Role Studio exists to turn that situation into a role model that the business owns and that an identity governance platform can enforce.

It does this with four capabilities that work independently. You can start with whichever one your data allows, and the dashboard fills in as more of the picture becomes available.

**Role engineering** is where you design business roles, bundle the entitlements of each application into access profiles, link profiles to roles and write eligibility rules that say which people should hold a role. Role Studio classifies business roles in four tiers: general birthright roles that everyone receives, organisational birthright roles derived from where a person works, functional business roles tied to a job, and specialist roles that are requested on demand. Lifecycle simulation shows what the design would do when someone joins, moves, leaves or returns, before anything is implemented.

**Role mining** looks at the access people actually hold and suggests patterns that could become roles, together with outliers whose access does not fit their peers and sensitive or privileged access that needs attention. A mining result is always a recommendation. It becomes a role only when someone with the right authority turns it into a draft and that draft passes the approval gates.

**Reconciliation** compares intended access, which follows from the role design and HR data, with observed access imported from the applications. Each person and entitlement pair is classified once: expected and present, present but not justified, or required but missing. Segregation-of-duties conflicts are reported alongside. Role Studio never revokes or provisions anything itself; findings go to the responsible owner, and the change is executed in the target systems by your IAM operations team.

**Governance responsibility mapping** records who is accountable for each business domain, application and role, as named parties in a governance register. Confirmed assignments count. Decisions by a party whose assignment is proposed or disputed count only provisionally, and a role with provisional decisions cannot become production-ready. Vacant, missing, conflicting and retired assignments do not count at all. Every responsibility that is not confirmed is reported as a gap. This part works even before any HR or access data has been imported.

The work comes together in an approval path of seven gates, from the initial request for a role through design, validation, business approval and publication to periodic review. The person who designed a role cannot approve it, and an approval counts only when it is recorded by the accountable party with evidence that can be verified. An "approved" column in a spreadsheet is kept as history but never counts as an approval. When roles are ready, Role Studio produces Excel reports for each audience and a vendor-neutral package that an IGA platform can import.

Throughout, Role Studio keeps provenance. Every imported file is preserved read-only with its SHA-256 checksum, rows that cannot be trusted are quarantined rather than silently corrected, and every sign-in, change, decision and refusal is written to a hash-chained audit trail per project.

To learn the product, load the fictional demonstration company first: see [Try Role Studio with demonstration data](../03-getting-started/demonstration-data.md).

Every function of the Mac edition, with the page that describes it, is listed in [What Role Studio macOS can do](macos-capabilities.md).

