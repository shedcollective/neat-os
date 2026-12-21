# Nails stack pack

Company rules for Nails PHP applications. `gather` links this pack from a product `AGENTS.md` when the tree is a Nails app. Agents read the files from the resolved neat-os tree. They are never copied into the product repo ([ADR-0013](../../docs/decisions/0013-stack-packs-in-shed-os.md)).

| Rule | When |
| --- | --- |
| [admin-uses-api.md](admin-uses-api.md) | Building or changing a Nails admin screen that needs JSON |
| [cron-tasks.md](cron-tasks.md) | Adding or changing a scheduled job or a cron task base class |
| [factory-not-new.md](factory-not-new.md) | Adding or calling a Nails-managed class |
| [fix-at-source.md](fix-at-source.md) | A bug or gap looks like it belongs in a Nails package |
| [services-not-static-helpers.md](services-not-static-helpers.md) | Choosing between a registered service and a static helper class |
| [shared-admin-views.md](shared-admin-views.md) | Several admin controllers share a component view |
| [views-use-curly-braces.md](views-use-curly-braces.md) | Writing or editing a PHP view |

A Laravel or WordPress pack is added when there is a proposal. Do not invent one here.
