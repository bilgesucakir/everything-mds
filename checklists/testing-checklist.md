---
domain: general, backend, web
part: checklists
summary: What to test, with what, and what "done" means before a change is accepted
adapt: Drop layers the project does not have; put the real test commands in the project's CLAUDE.md.
---

# Testing checklist

## 1. What "done" means

- [ ] The tests, type check and build pass, run after the last edit.
- [ ] New behaviour has a test. A fixed bug has a test that failed before the fix.
- [ ] The report says what was run, with totals, and what was only read.
- [ ] No test was skipped, deleted or loosened to get a pass without saying so and why.

## 2. What to cover first

Spend effort where a mistake costs most:

- [ ] Sign-up, sign-in, password reset.
- [ ] Permissions: every route with an id, called as another user (see [`../backend/api-security-patterns.md`](../backend/api-security-patterns.md)).
- [ ] Rules about data: validation, limits, allowed status changes, deletion and retention.
- [ ] Anything that sends email or messages, costs money or cannot be undone.
- [ ] The main user flow from start to finish.

## 3. Layers

| Layer | Use it for | Keep in mind |
|---|---|---|
| Unit | Rules and calculations | Fast, no network or database |
| Integration | Endpoints with the real database engine | Use a throwaway container with the same major version and extensions as production; an in-memory substitute behaves differently |
| End to end | A few flows that must never break | Slow and fragile, so keep them few |
| Manual | Real devices, email delivery, third-party consoles | Write the steps down so they can be repeated |

## 4. Safety

- [ ] Tests never touch production data or accounts.
- [ ] Tests never send real email or messages, or call paid services.
- [ ] Test data is made up: no real names, addresses or phone numbers.
- [ ] Time, random values and external services can be replaced in tests, so results repeat.

## 5. Keeping tests useful

- [ ] A flaky test is fixed or set aside with a card, not simply rerun until it passes.
- [ ] Schema migrations run from an empty database in tests.
- [ ] Error cases are tested (bad input, missing item, forbidden, conflict), not only success.
- [ ] Coverage numbers are a hint. Check that the important rules are asserted.
