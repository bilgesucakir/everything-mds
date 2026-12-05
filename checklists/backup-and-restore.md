---
domain: ops, backend
part: checklists
summary: What to back up, and a restore drill that proves the backup works
adapt: Fill in the real services, retention times and who has access.
---

# Backup and restore

A backup that has never been restored is not known to work.

## 1. Decide

- [ ] How much data may be lost (an hour, a day) and how long the service may be down. These decide the method and the cost.
- [ ] What must be recoverable: database, uploaded files, secrets and signing keys, DNS and hosting settings. Code in git is only part of it.
- [ ] What the current plan really includes. Free plans often keep little history or none (look it up).

## 2. Set up

- [ ] Automatic backups on a schedule, with a stated retention time.
- [ ] At least one copy outside the same account or provider.
- [ ] Backups are encrypted, and access is limited to named people.
- [ ] Encryption keys and signing keys are stored separately, in a password manager or secret manager. Encrypted data without its key is lost.
- [ ] A failed backup raises an alert.

## 3. Restore drill (before launch, then every few months)

1. Restore into a new, separate database or branch, never over production.
2. Check row counts and a few known records; start the application against it.
3. Make sure the restored copy cannot send email or run scheduled jobs against real people.
4. Note how long it took and what was missing.
5. Delete the restored copy; it holds personal data.

## 4. Privacy

- [ ] The privacy policy says how long deleted data can remain in backups.
- [ ] After a restore, account deletions made since the backup are applied again.
