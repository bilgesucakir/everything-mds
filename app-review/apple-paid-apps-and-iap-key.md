---
domain: ios, ops
part: playbooks
summary: Paid Apps agreement, bank and tax forms, and the In-App Purchase key for an individual developer
adapt: Written for an individual developer; the Turkish bank example is one case. Forms change, so confirm every (check) item and ask an accountant about tax.
---

# Apple: paid apps agreement, bank, tax and the In-App Purchase key

Start early: the agreement takes days to become active, and bank and tax checks can bounce. This is not tax advice.

## 1. Paid Apps agreement

- [ ] App Store Connect, Business: accept the **Paid Apps** agreement and add bank and tax details. Until all three are done the status is not Active (check).
- [ ] Check the status again after a few days; fix any "needs attention" row.
- [ ] The In-App Purchase **key** (section 4) does not need the agreement to be active.

## 2. Bank details

- [ ] Use an account in the name of the developer or company that signed the agreement.
- [ ] Enter the IBAN in its own field. Other fields may ask for an "account number" in a different shape.
- [ ] Example for Turkey (check on the live form): "account number" is the last 16 characters of the IBAN, leading zeros included. The routing list is made of the bank code, the branch code padded to five digits and the city code; choose the row by routing number.
- [ ] Payouts in US dollars into a local-currency account are normal; the bank converts.

## 3. Tax forms (individual, not a US person)

- [ ] The form for foreign individuals is the W-8BEN (check); Apple's own certificate-of-foreign-status form asks for the type (individual or sole proprietor) and a title.
- [ ] The foreign tax identification number is usually the national tax number. In some countries that is the same number as the national ID: type it only into the official form, and never paste it into chat, files, issues or screenshots.
- [ ] A US tax number can stay empty if you have none.
- [ ] A tax treaty with the United States may lower withholding. Which article and rate apply depends on the country and the income type: confirm with an accountant. The form can be sent again later.

## 4. In-App Purchase key

- [ ] App Store Connect, Users and Access, Integrations, In-App Purchase: generate a key (check the menu names).
- [ ] The `.p8` file can be **downloaded once**. Store it in a password manager or the host's secret settings. Note the **Key ID** and the **Issuer ID**.
- [ ] The server needs the key, the key id, the issuer id and the app's bundle id to check purchases. See [`../hosting/render-backend.md`](../hosting/render-backend.md) for how to enter multi-line secrets.
- [ ] A key that was exposed is revoked in the same menu and replaced.

## 5. Order of work

1. Start the agreement, bank and tax forms as soon as the developer account exists.
2. Create the in-app products once the app has a build with purchases.
3. Test with a sandbox account before submission.
4. Describe the purchases in the review notes ([`review-notes-template.md`](review-notes-template.md)).
