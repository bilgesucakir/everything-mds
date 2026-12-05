---
domain: backend, web, ios, android
part: stack-rules
summary: Turkish-insensitive text search and the OpenStreetMap usage rules
adapt: Drop the Turkish part for other languages (check their casing rules instead); drop the maps part if not using OpenStreetMap data.
---

# Search and maps

## Turkish text search
<!-- tags: domain=backend; part=stack-rules -->

The dotted and dotless i (İ/i, I/ı) break ordinary lower-casing.

- [ ] Fold İ, I, ı, ş, ğ, ü, ö, ç (and circumflexed vowels) to plain letters in **both** the application and the database, with the same rules, and compare folded with folded. Replace the characters before lower-casing, so the database collation does not matter.
- [ ] In Postgres, put the folding in an `immutable` function and index it (trigram index).
- [ ] Escape `%` and `_` in `LIKE` input.

## OpenStreetMap services

Usage policies checked 2026-12-05; they can change without notice. Read them again before release: [Nominatim](https://operations.osmfoundation.org/policies/nominatim/), [tiles](https://operations.osmfoundation.org/policies/tiles/).

- [ ] Public Nominatim: at most **1 request per second** for the whole application, an identifying User-Agent, cached results, attribution, and a way to switch services without an app update. Bulk geocoding is discouraged.
- [ ] Public tile servers: best effort with no guarantee, and traffic can be blocked. They require visible attribution, an identifying User-Agent and caching, and forbid bulk download and prefetching. For real app traffic use a tile provider.
- [ ] Show "© OpenStreetMap contributors" wherever the data or map appears.
