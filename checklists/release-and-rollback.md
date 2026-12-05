---
domain: ops, backend, web
part: checklists
summary: Before, during and after a deploy, and how to go back
adapt: Fill in the project's deploy trigger, health check address and rollback button or command.
---

# Release and rollback

## Before

- [ ] Tests, build and dependency check pass on the exact commit being released.
- [ ] Know what triggers the deploy (a merge, a tag, a button) and say so before doing it.
- [ ] New environment variables and secrets are set on the host first.
- [ ] Nothing depends on this moment being quiet that is not (a store review, a demo, a deadline).
- [ ] The way back is written down: which version, which command or button, who does it.
- [ ] A recent backup exists if data or schema changes (see [`backup-and-restore.md`](backup-and-restore.md)).

## Database changes

Make each change in steps the previous version of the code can still run against:

1. **Expand:** add the new column or table; old code ignores it.
2. **Move:** deploy code that writes the new shape; copy old data.
3. **Contract:** remove the old column in a later release, once rolling back that far is no longer needed.

- [ ] Renaming or dropping something is never in the same release as the code that stops using it.
- [ ] A migration that locks a large table or rewrites data has been timed on a copy.
- [ ] Rolling back code does not roll back the schema. Check that the old code still works with the new one.

## Order

- [ ] When an API and its clients change together, deploy the side that stays compatible with both first (usually the API).
- [ ] Mobile apps cannot be rolled back for users who already updated, and old versions stay in use. The API keeps serving them.

## After

- [ ] Health check passes and the running version is the expected one.
- [ ] Smoke test on the live site: open it, sign in with a test account, do the main action.
- [ ] Watch errors, response times and logs for a while.
- [ ] Update the status file and release notes.

## Going back

- [ ] Decide quickly: if users are affected and the cause is not obvious, roll back first and investigate afterwards.
- [ ] Redeploy the last good version, or revert the commit. Do not rewrite shared history.
- [ ] If data was damaged, rolling back code is not enough: see [`../workflow/incident-response.md`](../workflow/incident-response.md).
- [ ] Write down what happened and which check would have caught it.
