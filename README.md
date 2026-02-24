# NETRUNNER

> *Every system is hackable. Every person is a record. Every action leaves a trace.*

A browser-based multiplayer hacking simulation. You are a freelance penetration contractor in a world owned by megacorporations. Everything runs on the network. Everything on the network can be breached.

---

## Stack

PHP 8.2 · MySQL 8 · Apache 2.4 · Vanilla JS · Bootstrap 5

## Status

Pre-alpha. Not yet playable. Sign up for beta access at **[netrunner-alpha.com](https://chrisnwasike.github.io/netrunner/)**.

## Docs

All design documentation lives in `/docs`:

| File | Contents |
|------|---------|
| `GDD-core.md` | World lore, node types, genesis build order |
| `GDD-hacking.md` | Security systems, auth layers, console commands |
| `GDD-npcs.md` | NPC schema, phone nodes, world population |
| `GDD-story.md` | Story Acts I–III |
| `GDD-multiplayer.md` | Data tiers, instancing, job generation |
| `SCHEMA.md` | Full database schema |
| `BUILDPLAN.md` | Current build phase and progress |
| `API.md` | All API endpoints |
| `DEPLOYMENT.md` | Server setup and deploy instructions |

## Local Setup

```bash
git clone https://github.com/chrisnwasike/netrunner.git
cd netrunner
cp .env.example .env        # add your DB credentials
mysql -u root -p netrunner < schema/001_initial.sql
# point Apache vhost at /public
```

## Contributing

Not open for contributions yet. Watch the repo — this changes after beta launch.

## Licence

See `LICENCE.md`.
