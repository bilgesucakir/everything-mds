---
domain: backend
part: conventions
summary: Spring Boot API structure - layer-first packages, service interfaces, an architecture test, tests and scheduled jobs
adapt: Java / Spring Boot only. Drop layers the project does not have.
---

# Spring Boot API structure

## Packages: layer first, feature subfolders inside
<!-- tags: part=conventions -->

The top level is the layer; the feature (area) is a subfolder inside it. Do not use feature-first packages (`account/controller`, `account/service`, ...): the layer-first layout is simpler to navigate.

| Package | Holds |
|---|---|
| root | The application class |
| `config/` | Configuration classes and properties |
| `controller/<area>/` | HTTP mapping only |
| `service/<area>/` | Service **interfaces** |
| `service/<area>/impl/` | `XxxImpl` classes, annotated `@Service` |
| `repository/<area>/` | Data repositories |
| `entity/<area>/`, `entity/<area>/enums/` | Entities and their enums |
| `dto/<area>/` | Request and response objects |
| `mapper/<area>/` | Entity to DTO mapping |
| `exception/` | The API exception type and the `@RestControllerAdvice` |
| `security/` | Filters, access checks, rate limiter |
| `job/` | `@Scheduled` classes |
| `listener/<area>/` | Event listeners |
| `mail/` | Email sending |
| `client/` | Outbound HTTP clients |
| `util/` | Small stateless helpers |

## Services
<!-- tags: part=conventions -->

- Every service is an interface plus an `Impl`; callers inject the interface.
- If an expression refers to a bean by name (`@PreAuthorize("@access.isSelf(...)")`), pin the name (`@Service("access")`). Renaming a class to `XxxImpl` changes its default bean name, and the expression then fails when it is evaluated.

## Enforce it with a test
<!-- tags: part=conventions -->

An architecture test using plain classpath scanning needs no extra library:

- [ ] `@Service` classes live only in `..service..impl` and implement an interface from `..service..`.
- [ ] Controllers live in `..controller..`, entities in `..entity..`, repositories in `..repository..`.

## Tests never send real email
<!-- tags: part=stack-rules -->

- [ ] The test base replaces the mail sender with a fake that captures messages.
- [ ] The test profile **also** sets the mail host to empty. A local `.env` imported through `spring.config.import` is loaded during tests too, so a developer's real mail settings would otherwise be used and could use up a daily quota.
- [ ] The same applies to every other paid or outward-facing service.

## Scheduled jobs
<!-- tags: part=conventions -->

- [ ] Each job is behind an on/off setting.
- [ ] Safe to run twice and on several instances: claim the work first with a row keyed on (subject, period), for example `insert ... on conflict do nothing`.
- [ ] One transaction per item, so one failure does not stop or undo the rest.
- [ ] Large deletes run in batches.

## Database migrations (Flyway)
<!-- tags: part=conventions -->

- [ ] Never edit an applied migration, not even its line endings: the checksum changes and startup fails.
- [ ] When two branches each add a migration, merge them in version order and renumber the later one before merging. Run the second branch in its own git worktree.
- [ ] A new migration also updates the tests that count migrations or seeded rows.
- [ ] Rebuild an empty database from all migrations in a test.
