---
domain: ops
part: playbooks
summary: A free support@ address on a Cloudflare domain - receive in Gmail with Email Routing, reply from the support address through an SMTP relay
adapt: Uses Cloudflare Email Routing, Gmail and Brevo as the example relay; any SMTP service that lets you send from your domain works. Menu names and limits change, so confirm every (check) item.
---

# A support mailbox without paying for one

Goal: mail to `support@your-domain` arrives in an inbox you already use, and replies leave **from** `support@your-domain` with a display name, not from the personal address. Replace `your-domain` and the names with your own. Put no addresses, keys or account ids in the repository.

Needs: the domain's DNS at Cloudflare, a personal Gmail inbox, and an SMTP relay service where the domain is already verified (for example the one the app uses for its own email).

## 1. Receiving (Cloudflare Email Routing)

- [ ] Cloudflare dashboard, the domain, Email, Email Routing: enable it. Cloudflare adds its own MX records and an SPF record (check). Accept them and remove any old MX records.
- [ ] Destination addresses: add your personal inbox and click the verification link in the email Cloudflare sends.
- [ ] Routing rules, custom addresses: add a rule for `support` that sends to the verified destination. **Every address needs its own rule.** Mail to an address with no rule bounces (for example `550 address does not exist`), even when other rules exist.
- [ ] Leave the catch-all off, so random addresses do not attract spam.
- [ ] Test: send a message to the address from an outside account and check it arrives.

## 2. Sending as the support address

Email Routing only receives. Outgoing mail needs an SMTP relay.

- [ ] In the relay service, create a **new SMTP key just for this mailbox** with a clear name (for example "gmail-support"). Do not reuse the application's key, so each can be revoked on its own. The SMTP login is shown on the same page.
- [ ] Gmail, Settings, See all settings, Accounts and Import, "Send mail as", add another email address: the display name you want people to see, and `support@your-domain`.
- [ ] Enter the relay's SMTP server, port **587** with TLS (check the values the service shows), the SMTP login as username and the new key as password. Paste the key straight into Gmail; never into chat, git or documents.
- [ ] Gmail sends a confirmation code to the support address. It arrives through the routing rule in the same inbox. Enter it.
- [ ] Optional: under Accounts and Import choose "Reply from the same address the message was sent to", so answers to support mail go out as the support address.

## 3. DNS: one SPF record

- [ ] A domain may have **only one** SPF record. Merge the senders into it, for example `v=spf1 include:_spf.mx.cloudflare.net include:<relay's include> ~all` (take both include values from each service's current instructions). Two separate SPF records make SPF fail.
- [ ] The relay's domain verification (DKIM records) is done before the first send.
- [ ] A DMARC record exists. Start with `p=none` and read the reports; tighten later once they look clean.

## 4. Test and record

- [ ] In: send from an outside account to the support address; it arrives.
- [ ] Out: reply from Gmail choosing the support address; it arrives with the right display name. In the receiving Gmail, "Show original" shows SPF, DKIM and DMARC as pass.
- [ ] Record in the project's status file that the address exists.
- [ ] Legal texts (privacy notice, terms, cookie policy), the store listing and the app point to this one address only **after** it works ([`../checklists/legal-texts-and-consents.md`](../checklists/legal-texts-and-consents.md)).

## Gotchas

- A missing routing rule for one address (bounces with a 550 error).
- Two SPF records.
- Reusing the application's SMTP key for Gmail.
- Publishing the address in legal texts before the mailbox exists.
- One support address is enough for data-protection requests; a separate address is optional.
- A free relay plan has a daily send limit; a flood of replies or a bug that mails in a loop can use it up (see [`render-backend.md`](render-backend.md)).
