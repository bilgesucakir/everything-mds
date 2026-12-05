---
domain: general
part: playbooks
summary: After a milestone, compare the docs with what was really built and surface decisions the agent made without asking
adapt: Replace "API" with whatever was built. Run per milestone, not per commit.
---

# Gap investigation: docs against reality

Run when a milestone is finished (for example the whole API), before clients are built on it or it is released.

## Rules

- Use a fresh session or a separate reviewer, not the one that built it: authors tend to confirm their own work.
- **Investigate only.** Change no code and no docs until the owner has decided on each finding.
- Every finding has evidence: the doc and section, the file and line, or the request and response.
- Say how it was checked: **run**, **tested** or **read only**.
- List what was not checked.

## 1. Compare in both directions

- [ ] Docs to code: for each requirement, endpoint, rule, field, error code, limit and permission in the docs, find it in the code.
- [ ] Code to docs: list routes, tables, settings, jobs and behaviours in the code, and find each in the docs.
- [ ] Compare the generated API specification and the database schema with the written ones; lists are easier to compare than prose.
- [ ] Check the rules themselves, not only that something exists: who may call it, limits, defaults, deletion, error answers.
- [ ] Check project rules (security, privacy, conventions in the instruction file) against the code.

## 2. Find the agent's own decisions

Anything the docs and the owner never settled, but the code settles.

- [ ] Search the commits, pull request descriptions, decision log and phrases such as "decided", "assumed", "for now".
- [ ] Look for choices with no source: default values, limits, retention times, status transitions, who is allowed, new dependencies, skipped or narrowed features.

## 3. Classify each finding

| Type | Meaning |
|---|---|
| Missing | In the docs, not built |
| Undocumented | Built, not in the docs |
| Mismatch | Both exist and disagree |
| Agent decision | Decided without asking the owner |
| Deferred | Postponed on purpose: confirm the owner knows |

## 4. Report

One row per finding, most serious first (security, privacy and data loss at the top):

| # | Feature | Type | Docs say | Code does | Evidence | Severity | Recommendation | Owner's decision |
|---|---|---|---|---|---|---|---|---|

State agent decisions in plain first person, for example: "I decided X without asking. The docs say nothing / say Y."

For each, the owner chooses: **fix the code**, **fix the docs**, or **change both**. Then do only what was chosen and record the decision with its date.

## So that the list stays short

- While building, keep a decision log: what was chosen, why, and whether the owner approved it.
- End every task report with "Decisions I made that you did not ask for", even when the answer is "none".
- Ask first when a choice changes behaviour, data, money, security or privacy.

## Prompt to start it

```text
Do a gap investigation following checklists/gap-investigation.md. Compare <docs> with <code> in both
directions and list every decision made without my approval. Change nothing. Report in the table,
most serious first, say what you ran and what you only read, and what you did not check.
```
