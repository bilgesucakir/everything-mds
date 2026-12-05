---
domain: general
part: playbooks
summary: Check that the work is done the direct way - simplest correct design, no wasted code, queries, cost or effort
adapt: Drop sections that do not apply (database, front end, agents).
---

# Efficiency investigation

The question: is this solved the direct way, or the long way round? **Correct comes first; among correct solutions, take the simplest and cheapest one.** The two should stay close.

## Before building (a few lines, for non-trivial tasks)

- [ ] What is the simplest approach that meets the requirement?
- [ ] Does the framework, the database, the standard library or existing project code already do it?
- [ ] If a more complex way is chosen: which real requirement needs it?

## After a milestone

Use a fresh reviewer. Investigate only; change nothing before the owner decides.

**Design**
- [ ] Hand-written code that a built-in feature or an existing dependency covers.
- [ ] The same logic in several places.
- [ ] Layers, abstractions, settings or generality that nothing uses.
- [ ] Workarounds for a problem whose cause could be fixed.

**Runtime**
- [ ] Queries inside loops (N+1), missing indexes, unpaged lists, loading more columns or rows than needed.
- [ ] Repeated work that could be done once, batched or cached.
- [ ] Slow external calls inside a transaction or a request that need not wait for them.

**Cost**
- [ ] Dependencies, services or paid tiers that give little.
- [ ] Build, test and deploy time that has grown without reason.

**The assistant's way of working**
- [ ] Repeated failed attempts instead of finding the cause.
- [ ] Reading or regenerating large amounts that a search or a script would settle.
- [ ] Subagents or tools used where one direct step would do.

## Evidence, not taste

- Show the simpler alternative concretely.
- Measure when claiming speed or cost: query count, timing, plan (`explain analyze`), bundle size. Otherwise mark it **estimate**.
- A choice the owner made on purpose is not a finding. Mention its cost once if it is significant.

## Report

| # | Where | Now | Simpler or faster way | Gain (measured or estimate) | Risk and effort of changing | Recommendation: fix now / later / leave |
|---|---|---|---|---|---|---|

"Leave it" is a valid result. Do not rewrite working code for elegance alone.

## Prompt to start it

```text
Do an efficiency investigation following checklists/efficiency-investigation.md on <area>. For each
finding show the simpler way, the gain (measured, or marked as an estimate) and the risk of changing it.
Change nothing.
```
