# CLAUDE.md

Guidance for Claude Code sessions working in this repository.

## What this repo is

This is `kjwenger/lute-v3`, a personal fork of [LuteOrg/lute-v3](https://github.com/LuteOrg/lute-v3)
("Lute" — Learning Using Texts), a Flask app for learning foreign languages through reading with
click-to-gloss dictionary lookups.

- `origin` → `kjwenger/lute-v3` (this fork)
- `upstream` → `LuteOrg/lute-v3`
- Default/active development branch: **`develop`** (not `main`/`master` — `master` tracks releases).

Periodically pull `upstream/develop` to stay current. Fork-specific features should stay as isolated
as possible (new files/modules rather than edits scattered through shared files) to keep future
upstream merges low-conflict.

## Dev workflow

Tasks are run via `invoke` (see `tasks.py`):

- `inv start` — run the dev server (port 5001 by default)
- `inv test` — run unit tests (sets up test DB first)
- `inv black` — format
- `inv lint` — pylint
- `inv full` — full test + format + lint suite before a PR

## Database migrations

Lute does **not** use Alembic. Migrations are plain SQL files in `lute/db/schema/migrations/`
(one-time) and `lute/db/schema/migrations_repeatable/`, named `YYYYMMDD_description.sql`, applied by
`lute.db.setup.migrator.SqliteMigrator` and tracked in a `_migrations` table. See
`lute/db/schema/README.md`. A new feature that adds a table/column needs a new migration file there,
not an Alembic revision.

## Active fork-only feature: bilingual side-by-side reading

Two related specs, both on branch `feature/bilingual-reading`. Upstream has explicitly declined
this whole area as out of scope for Lute's design (see the issues linked from
`docs/bilingual-reading/README.md`), so it lives only in this fork.

- [`docs/book-pairing/`](docs/book-pairing/README.md) — **primary**, build first. Upload two
  independently human-translated EPUBs, align them paragraph-by-paragraph, read side by side.
- [`docs/bilingual-reading/`](docs/bilingual-reading/README.md) — secondary, the MT-generated
  fallback for when you don't have a paired human translation.
