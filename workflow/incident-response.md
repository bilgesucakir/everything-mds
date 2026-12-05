---
domain: general, ops
part: playbooks
summary: First steps for a leaked secret, a data breach, an outage or damaged data
adapt: Add contacts, dashboards and the laws that apply to the product. This is not legal advice.
---

# When something goes wrong

Keep a short copy of this with the project's real contacts and links.

## Every incident

1. **Write down the time** you noticed and what you saw. Keep notes as you go.
2. **Stop the harm** before looking for the cause.
3. **Keep the evidence:** save logs before they expire; do not delete the affected resources unless they are still doing harm.
4. **One person decides.** An assistant proposes steps and asks before changing anything live.
5. **Afterwards:** write what happened, why, what was done, and one or two changes that prevent a repeat. No blame.

## A secret leaked

- [ ] Revoke or rotate it first. Removing it from the code or history does not make it safe.
- [ ] Update every place that uses it and check the service still works.
- [ ] Check the provider's usage and access logs for use you did not make, and the bill.
- [ ] Then clean the history if it was committed, and find out how it got there.

## Personal data may have been exposed

- [ ] Close the hole (turn the route or feature off if needed).
- [ ] Establish what data, whose, how many people, from when to when.
- [ ] Check the legal deadlines at once; they start when you become aware:
  - **GDPR (Article 33):** notify the supervisory authority without undue delay and, where feasible, within 72 hours, unless the breach is unlikely to create a risk to people. If later, give the reasons. When the risk to people is high, tell them without undue delay (Article 34).
  - **KVKK (Turkey, Board decision 2019/10):** notify the Board without delay and within 72 hours at the latest; if later for a justified reason, explain why. Notify affected people within the shortest reasonable time once they are identified, directly if you can reach them, otherwise for example on your website.
  - Other countries and sector rules differ. Check the official text and ask a lawyer when in doubt.
- [ ] Record the incident even if you conclude no notice is needed.
- [ ] Tell users plainly what happened, what it means for them and what they should do.

## The service is down

- [ ] Check your own last change first, then the hosting, database and DNS status pages.
- [ ] If it started with a deploy, roll back (see [`../checklists/release-and-rollback.md`](../checklists/release-and-rollback.md)).
- [ ] Check limits: plan quotas, disk, database connections, expired domain or certificate, unpaid bill.
- [ ] Tell users if it will take long.

## Data was damaged or deleted

- [ ] Stop whatever writes (jobs, the faulty route) so the damage does not grow.
- [ ] Do not restore over production. Restore to a copy, compare, and move back only what is needed (see [`../checklists/backup-and-restore.md`](../checklists/backup-and-restore.md)).
- [ ] Tell affected users what could not be recovered.

## Under attack or abused

- [ ] Tighten rate limits, block the source, turn off the abused feature.
- [ ] Watch costs: email, storage and traffic bills.
- [ ] See [`../checklists/attack-defense-checklist.md`](../checklists/attack-defense-checklist.md).

## Sources

- KVKK Board decision 2019/10: https://www.kvkk.gov.tr/Icerik/6647/The-Board-Decision-No-2019-10-of-24-01-2019-about-Procedures-and-Principles-of-Personal-Data-Breach-Notification- (wording checked against a third-party reproduction; confirm on the official page)
- GDPR Article 33: https://www.legislation.gov.uk/eur/2016/679/article/33 (UK-hosted copy; use EUR-Lex for the EU text)
