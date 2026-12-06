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

## 5. Google: project, client id and where it must be set

- [ ] **Choose the Project ID when the Google Cloud project is created** (the "Edit" link under the name). It can never be changed; only the display name can. A project created under an old product name keeps that id, and the only fix is a new project, a new client and updating every place below.
- [ ] Consent screen (Google Auth Platform): app name, support email, audience **External**, contact email, and the product domain under authorized domains.
- [ ] With only the basic scopes (`openid`, `email`, `profile`) the app can be published to production without Google's review (check). A logo starts brand verification (domain ownership, live home page and privacy policy), so add the logo after the site and legal pages are live.
- [ ] Client type **Web application**. Authorized JavaScript origins: the production origin and the local development origin. For the Google Identity Services ID-token flow no redirect addresses are needed.
- [ ] The **client secret is not used** in this flow: the browser gets an ID token and the API checks it against the client id. Do not store the secret and do not download the client JSON, which contains it.
- [ ] The client id (not secret) is needed **everywhere that requests or verifies tokens**:
  1. the API's local settings (a list, if web, iOS and Android clients all exist),
  2. the API host's environment variables,
  3. the web app's local settings,
  4. the web host's **build** variables. Front-end tools bake `VITE_` style values in at build time: after changing one, run a new build; saving it alone changes nothing.
- [ ] **Symptom of a mismatch:** the Google popup works but the API answers 401 to the token. The token's audience is another client. To see which client the live site was built with, download the live script and look at the client id; its leading digits are the project number.
- [ ] People who already signed in keep working after a switch to a new project, because Google's subject id belongs to the Google account.
- [ ] After the new client works everywhere, shut down the old project (it can be restored for 30 days).
