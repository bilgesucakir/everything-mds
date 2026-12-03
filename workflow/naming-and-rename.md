---
domain: general, ops
part: checklists
summary: Settle the product name before paying for things, and what to change if it is renamed
adapt: Delete rows for parts the project does not have.
---

# Naming and renaming a product

## Before buying anything

- [ ] Search app stores, the web and trademark registers for the name.
- [ ] Check the domain, repository names and social handles.
- [ ] Agree the name **before** buying a domain, creating app ids, OAuth clients, sender addresses or hosting projects. Several of these cannot be renamed.
- [ ] Use one name everywhere: product, repositories, code packages, database schema, hosting project, configuration prefix.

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
