---
domain: backend
part: conventions
summary: API design defaults - errors, time and money, lists, retry-safe requests, versioning for old app clients
adapt: Decide once per project, write it in the API docs, and apply it to every endpoint.
---

# API design conventions

## 1. Errors

- [ ] One error shape for the whole API, including errors raised by the framework and the security layer.
- [ ] Use a standard unless there is a reason not to: Problem Details, [RFC 9457](https://www.rfc-editor.org/info/rfc9457) (`type`, `title`, `status`, `detail`, plus your own fields).
- [ ] Each error has a stable machine-readable code. Clients decide by the code, never by the message text.
- [ ] Field errors name the field and the rule.
- [ ] No stack traces, SQL or internal names in responses. Include a request id that can be found in the logs.
- [ ] Status codes are used consistently: 400 bad input, 401 not signed in, 403 not allowed, 404 not found, 409 conflict, 429 too many requests.

## 2. Time

- [ ] Moments are stored in UTC and sent as ISO 8601 with an offset (`2026-03-01T14:30:00Z`).
- [ ] A date without a time (birthday, start day) is a date, not midnight in some zone.
- [ ] A repeating local time ("Mondays at 17:00") is stored as day, local time and a time zone name such as `Europe/Istanbul`.
- [ ] "Today", ages and deadlines state which time zone decides them. Test around midnight.

## 3. Money

- [ ] Never floating point. Use whole minor units (cents, kuruş) or an exact decimal type.
- [ ] Every amount carries its currency (ISO 4217 code).
- [ ] Rounding rules are decided in one place. Formatting for people happens in the client.

## 4. Names, ids and lists

- [ ] One naming style for paths and fields.
- [ ] Ids are strings to clients and are not guessable where that matters. Access is still checked on every request.
- [ ] Every list is paginated, with a maximum page size and a stable sort order.
- [ ] Say what a missing field, `null` and an empty value mean, especially in partial updates.

## 5. Retry-safe requests

Networks fail after the server has already done the work.

- [ ] GET changes nothing. PUT and DELETE give the same result when repeated.
- [ ] A POST that creates something or sends a message accepts a key chosen by the client (commonly an `Idempotency-Key` header; at the time of writing an IETF draft, not yet a standard).
- [ ] The server stores the key with the user and the result for a stated time. The same key returns the same result; the same key with a different body is rejected.
- [ ] A database unique constraint backs it, so two requests arriving together cannot both succeed.
- [ ] Updates carry the version that was read, so a late retry cannot overwrite newer data.
- [ ] Clients retry only safe or keyed requests, with growing delays and a limit, and respect `Retry-After`.

## 6. Versions and old app clients

Installed apps stay old for months or years.

- [ ] Within a version, only add: new endpoints, new optional request fields, new response fields.
- [ ] Not allowed without a new version: removing or renaming a field, changing its type or meaning, making an optional input required, tightening validation old clients rely on.
- [ ] Clients ignore unknown fields and handle unknown enum values with a fallback.
- [ ] Put the version somewhere visible (for example `/v1/` in the path) from the first release.
- [ ] Clients send their app version, so you can see who still uses old behaviour.
- [ ] Have a minimum supported version and an "update required" answer **in the first release**; it cannot be added to apps already installed.
- [ ] Announce removal ahead of time. The `Deprecation` header ([RFC 9745](https://www.rfc-editor.org/info/rfc9745)) and `Sunset` header ([RFC 8594](https://www.rfc-editor.org/info/rfc8594)) can say so in responses.
- [ ] Keep a few tests that replay old clients' requests.

## 7. Written down

- [ ] The API specification matches the code, with examples and error codes (see [`../checklists/gap-investigation.md`](../checklists/gap-investigation.md)).
