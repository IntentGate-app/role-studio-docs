---
id: rs.05.account-correlation
title: Matching accounts to people
part: 05-integration-guide
edition: macos
status: accepted
acceptance: accepted
publish: true
doc_state: written
version: macOS 1.4.0
nav_order: 4
summary: How accounts in application extracts are linked to people, and how to improve the match.
---
# Matching accounts to people

Role Studio has to know which person each application account belongs to. Without that link, access cannot be compared with roles, role mining cannot see who holds what, and access findings cannot name a person. This page explains how Role Studio makes the link, what it reports when it cannot, and how you improve the result.

## How accounts are matched

Every account in an access extract carries a match value, the identifier the application uses for the person. Role Studio compares it with the people in the HR data in this order:

1. A match override. If a recorded override names the person for this application and account, it wins. Overrides are imported in the `access_match_overrides` category and are the way to settle cases that the data cannot settle, such as an account created under an old personnel number.
2. The person key. If the match value equals a person's `person_key`, the account belongs to that person.
3. An alias. If the match value equals one of the person's `alias_keys` (several values separated by semicolons or commas, compared without regard to case), the account belongs to that person, provided only one person has that alias.

Each account then has one of three statuses. Matched means exactly one person was found, and the account shows which rule matched it. Ambiguous means the value points to more than one person, and the account is left unresolved rather than guessed. Unmatched means no person was found. Ambiguous and unmatched accounts are reported on [Data quality](../04-user-manual/data-quality.md) as DQ-AC-003 and DQ-AC-002, and an alias delivered for several people as DQ-HR-021. Nothing is merged silently.

In Role Studio macOS 1.4.0 these are the matching rules for every application. Matching on email address, user principal name or a domain-qualified sAMAccountName for selected applications is not configurable in the application on a Mac. If an application identifies people by email address or user name, deliver that value as an alias of the person in the HR extract, or record overrides.

## Improve the match rate

1. After importing HR data and access extracts, open Data quality and filter on the MATCH category.
2. For unmatched accounts, check the match value against the HR data. Often the application uses a different identifier from HR, for example a login name. Add it to `alias_keys` in the HR extract and import the complete HR extract again.
3. For ambiguous accounts, find out why two people share a value. Correct the HR data, or record an override for the account.
4. Accounts that belong to no person, such as service and technical accounts, stay unmatched. Their type comes from the application's user master when you import it.

Role mining reports how many accounts it excluded because they could not be matched to one person, so you can see whether the remaining unmatched accounts matter for the analysis.

As an example, the Northwind Appliances CRM extract identifies users by a login name, such as `crm-u0412`. HR adds that login name to the person's `alias_keys`. After the next HR import the CRM accounts match by alias, and the access findings for CRM show the people instead of unresolved accounts.

Related pages: [Import file formats](import-file-formats.md), [HR extracts](hr-extracts.md), [Data quality](../04-user-manual/data-quality.md), [Role mining](../04-user-manual/role-mining.md).
