---
domain: general, ops
part: checklists
summary: Settle the product name and licence early, and what to change if the product is renamed
adapt: Delete rows for parts the project does not have.
---

# Naming and renaming a product

## Before buying anything

- [ ] Search app stores, the web and trademark registers for the name.
- [ ] Check the domain, repository names and social handles.
- [ ] Agree the name **before** buying a domain, creating app ids, OAuth clients, sender addresses or hosting projects. Several of these cannot be renamed.
- [ ] Use one name everywhere: product, repositories, code packages, database schema, hosting project, configuration prefix.

## Decide the licence

Settle it when the repository is created, and certainly before making it public. Without a licence others have no permission to copy or change the work, even if they can read it ([choosealicense.com](https://choosealicense.com/no-permission/)). This is not legal advice.

| Intent | Usual choice |
|---|---|
| Closed product | No open licence; say "all rights reserved". Keep the repository private if the code should not be read |
| Code anyone may reuse | MIT (short) or Apache-2.0 (also covers patents) |
| Reuse, but changes must stay open | GPL-3.0, or AGPL-3.0 if running it as a service should count too |
| Text, notes, images | CC BY 4.0 (with credit) or CC0 (no conditions). Creative Commons does not recommend its licences for software ([FAQ](https://creativecommons.org/faq/)) |

- [ ] The owner chooses; an assistant lists the options and asks.
- [ ] Add a `LICENSE` file and a line in the README. If code and text differ, say which covers what.
- [ ] Check that dependencies, fonts, images and data allow the intended use.
- [ ] Others' contributions make a later change of licence harder.

## If it is renamed

| Area | Change |
|---|---|
| Code | Package and module names, configuration prefix, token issuer, user-facing text |
| Data | Schema and database names. Editing already applied migrations is only safe if every database can be rebuilt from empty |
| Repositories | Rename, then update local remotes, folder names and links |
| Hosting | Project and service names (must match the config files), custom domains, environment variables |
| DNS and email | New records, sender verification, forwarding addresses |
| Sign-in providers | App and service ids, origins, return addresses, consent screen name; revoke old keys |
| Money | Turn off renewal of the old domain or redirect it; update the cost file |
| Notes | Docs, assistant instructions and memory, board cards |

Afterwards search the repositories for the old name and test sign-up, sign-in and email on the live site.
