---
domain: general, backend
part: checklists
summary: Legal texts, consents, who the data controller is, and how the API tracks accepted text versions
adapt: Drafted with Turkey (KVKK) in mind; replace the law and the examples with the country's rules. Have a lawyer read the final texts. This is not legal advice.
---

# Legal texts and consents

Companion to [`privacy-data-checklist.md`](privacy-data-checklist.md).

## 1. The texts

- [ ] Privacy notice (under KVKK: the "aydınlatma metni"), terms of use, cookie policy.
- [ ] A **separate, unticked** checkbox for each explicit consent (for example for health data). Consent is never bundled into the terms.
- [ ] A guardian declaration if minors can be the subject of the data.
- [ ] One main language; translations say that the main text prevails if they differ.
- [ ] Defined terms are written consistently, including suffixes (in Turkish, an apostrophe before the suffix).
- [ ] Drafting notes, display rules and questions for the lawyer live in a README beside the texts, not in the published text.

## 2. Who is the data controller

- [ ] Without a company the controller is the owner as a person, named with the brand: "Name Surname (\"Brand\")".
- [ ] **Never publish a national ID number**, which may also be the personal tax number.
- [ ] A **full postal address** is needed before launch: written requests must reach it, and distance-selling rules want a reachable address. A city and district only is acceptable while testing. Options: a virtual office or an accountant's office.
- [ ] One monitored support address for rights requests is enough; a request sent from the user's registered email counts.

## 3. Sending data abroad

- [ ] List every provider that stores or processes personal data outside the country (hosting, database, email, analytics).
- [ ] Under KVKK Article 9 (rules in force since 1 June 2024, check): use the transfer mechanisms the law allows. With the standard contract, sign one with each foreign provider and notify the Authority within 5 business days of signing (check).
- [ ] Name these providers and the country in the privacy notice.

## 4. Sensitive data (health and similar)

- [ ] Optional everywhere: the service works without it.
- [ ] Never visible in business-side exports, never in logs, deleted with the record.
- [ ] The person's own data download still includes it.
- [ ] Withdrawal is possible at any time and deletes the data.

## 5. Tracking versions in the API

- [ ] Current versions of each text sit in configuration. A public endpoint lists them (text, version, address per language).
- [ ] Sign-up and forms accept **only the current versions**; an old one gets a clear error (for example 400 with a code such as `LEGAL_VERSION_OUTDATED`).
- [ ] Every consent row stores **its own** text version, the time and the account.
- [ ] When a text changes, the account gets a flag such as `legalUpdateRequired`. The API does not block the person; the apps show an accept screen, and an endpoint records the acceptance.
- [ ] An endpoint withdraws the sensitive-data consent: it deletes that data, keeps the consent record, and tells the other party without details.
- [ ] Tests cover an old version, a missing consent and withdrawal.

## 6. Cookies and local storage

- [ ] List every cookie and storage key (including `localStorage` and `sessionStorage`) in the cookie policy before adding it.
- [ ] A banner may not be needed if the site keeps tokens only in memory or session storage, self-hosts fonts, uses a cookie-free map service and has no analytics. Check the rules of the country; adding an analytics or embedded service changes the answer.
