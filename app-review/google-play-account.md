---
domain: android, ops
part: playbooks
summary: Setting up a Google Play developer account before the first Android release
adapt: Google changes fees and verification steps; confirm every (check) item in Play Console.
---

# Google Play developer account

Start early: verification can take days, and it blocks publishing.

## Steps

1. Decide between a personal and an organisation account; the requirements differ (check).
2. Create the account with the Google account that should own the app, and pay the one-time registration fee (check the amount). Note it in the project's cost file.
3. Upload identity documents and wait for the identity check.
4. Verify access to a real Android device by signing in to the Play Console mobile app on it (check).
5. Verify the contact phone number; this step may only open after the identity check (check).
6. New personal accounts may have to run a closed test with a minimum number of testers for a minimum period before releasing to production (check the current numbers and plan the time).

## Before the first submission

- [ ] Privacy policy address and data safety form match what the app really does.
- [ ] Account deletion is available in the app and through a web address (check).
- [ ] A demo account for reviewers, with fictional data.
- [ ] Signing keys and their recovery stored safely, outside the repository.
