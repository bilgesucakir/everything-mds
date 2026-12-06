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

## Purchase checks: service account

Needed only if the server verifies purchases.

- [ ] In the same Google Cloud project, enable the **Google Play Android Developer API**.
- [ ] Create a service account with **no project roles**. Under Keys, add a JSON key; it can be downloaded **once**. Accounts without an organisation are not blocked from creating keys; organisation accounts may need the key-creation policy changed (check).
- [ ] Put the **whole JSON** into the API host as one environment variable. Never in git or chat (see [`../hosting/render-backend.md`](../hosting/render-backend.md) for pasting multi-line secrets).
- [ ] In Play Console, Users and permissions: invite the service account's email with the permissions to **view financial data** and **manage orders and subscriptions** (check the names).
- [ ] This needs the developer account to be verified first (identity, a real Android device and a phone number). The device can be borrowed; sign out of the developer account on it afterwards.
- [ ] In-app products can be created only after an app build with billing has been uploaded.
- [ ] Test with a licence tester account before release.
