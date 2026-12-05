---
domain: backend
part: checklists
summary: Implementation patterns for API security and safety - ownership routes, matrix tests, concurrency, logging, exports, startup checks
adapt: Examples use Spring names; the patterns apply to any API.
---

# API security patterns

How to build the defences listed in [`../checklists/attack-defense-checklist.md`](../checklists/attack-defense-checklist.md) and [`../checklists/login-security-checklist.md`](../checklists/login-security-checklist.md).

## 1. Ownership (insecure direct object references)

- [ ] Every route with an id is nested under its owner (`/accounts/{accountId}/...`, `/providers/{providerId}/...`) and guarded by a method-level security check.
- [ ] No `/me` style routes: name the resource with its id (`/users/{userId}/...`) and check on the server that the caller may use it.
- [ ] Child rows are loaded with a parent-scoped query (`findByIdAndParent_Id`), never `findById` followed by a comparison.
- [ ] A foreign, hidden or missing item gives the same answer (404). If the guard on the parent answers 403, it does so for unknown parents too, so ids cannot be probed.

## 2. Tests that keep it true

- [ ] One matrix test calls **every** route that takes an id as another account and expects 404 or 403. Each new route is added to it.
- [ ] A public-endpoint privacy test: public responses contain no email addresses, phone numbers, account ids or hidden addresses.
- [ ] An admin matrix test: every admin route refuses every other role.

## 3. Not revealing who has an account

- [ ] Sign-up, password reset and change of email answer the same way whether or not the address exists.
- [ ] No code is sent for an address that is already taken.

## 4. Rate limits

- [ ] Every public route and every route that sends a code or email is limited per IP and per account.
- [ ] The test profile overrides the limits, so tests are neither blocked nor dependent on timing.

## 5. Concurrent edits

- [ ] Writes send the `version` that was read: missing gives 400, outdated gives 409 and changes nothing.

## 6. Logging, audit and sensitive text

- [ ] Logs never contain email addresses, names, free text, codes or tokens. Log the exception class name, not its message.
- [ ] The activity or audit log holds ids and counts only.
- [ ] Sensitive free text (health, support needs) is encrypted per field, with a version prefix (`v1:`) so the key can be rotated.

## 7. Location privacy

- [ ] An exact address and coordinates are public only if the owner opts in.
- [ ] Hidden places never appear on a map, and public queries do not select their point at all.

## 8. Statistics and exports

- [ ] Groups smaller than a minimum size (for example 5) are hidden, so individuals cannot be singled out.
- [ ] Spreadsheet cells that start with `=`, `+`, `-` or `@` are neutralised (formula injection). The same applies to CSV.

## 9. Startup checks

- [ ] The production profile refuses to start with missing or development secrets, missing mail settings, or CORS `*`.
