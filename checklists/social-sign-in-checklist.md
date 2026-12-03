---
domain: backend, web, ios
part: checklists
summary: Sign in with Google and Apple - server checks, account linking, console setup
adapt: Drop the provider you do not offer. Items marked (check) depend on provider rules that change.
---

# Social sign-in checklist (Google, Apple)

For an app that has its own accounts and also lets people sign in with a provider. Password, token and rate-limit rules are in [`login-security-checklist.md`](login-security-checklist.md).

## 1. Verify the provider token on the server

- [ ] Signature checked against the provider's published keys, with a fixed list of accepted algorithms.
- [ ] Issuer, audience (your own client ids only) and expiry checked.
- [ ] Apple: send a hashed one-time nonce with the request and compare it with the token's `nonce` claim.
- [ ] Use the provider's subject id to identify the person, not the email.
- [ ] Every failure gives the same short error, with no detail about which check failed.
- [ ] Timeouts on key downloads and token calls. Tests use fake keys and never call the provider.

## 2. Accounts and linking

- [ ] Link to an existing account by email **only if that account's email is already verified**. Otherwise someone can register another person's email with their own password and keep access after the real owner signs in with a provider.
- [ ] A provider that verified the email can mark a new account as verified; email-and-password sign-up still needs your own code or link.
- [ ] A new social user goes through the same sign-up rules (age, consents, allowed account types).
- [ ] Short-lived sign-up tokens cannot be used as access tokens, and the other way round.
- [ ] The last remaining sign-in method cannot be removed.
- [ ] Deleting an account asks the person to authenticate again.

## 3. Apple specifics

- [ ] The name arrives only on the first authorisation: ask for it in your own form if it is missing.
- [ ] "Hide My Email" gives a relay address. Register your sender domain and address for Apple's private email relay, or your emails will not arrive (check).
- [ ] Revoke the Apple token when the account is deleted or Apple is unlinked (check).
- [ ] Handle Apple's server-to-server notifications (consent revoked, account deleted).
- [ ] The web flow needs a registered HTTPS domain and return address; it does not work on `localhost` (check).
- [ ] iOS apps that offer another social login may have to offer Sign in with Apple or an equivalent (check the current guideline).

## 4. Console setup

- [ ] Google: web client with every real origin listed; separate client ids per platform; app name on the consent screen matches the product.
- [ ] Google: while the app is in testing mode only listed test users can sign in; publishing needs a privacy policy link (check).
- [ ] Apple: app id, services id for the web, key file stored outside the repository.
- [ ] Browser front ends: the Content Security Policy allows the provider's script, frame and connection addresses; test each button on the live site with the console open.
