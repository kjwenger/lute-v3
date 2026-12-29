# Bilingual side-by-side reading (MT path)

**Status:** planned, not yet implemented. Branch: `feature/bilingual-reading`. **Secondary**
priority on this branch — see [`../book-pairing/`](../book-pairing/README.md), which is now the
primary feature being built first.

Lute reads one language at a time with click-to-gloss lookups. This feature adds an optional
side-by-side view: source-language text in the left column, an English translation in the right
column, generated on demand via a pluggable machine-translation backend.

This is the "I don't have a human translation" fallback. If you already have two independently
human-translated editions of the same book, see [`../book-pairing/`](../book-pairing/README.md)
instead — that's the preferred path and the one actually being built first.

## Why this isn't upstream

Upstream (LuteOrg/lute-v3) considered this and explicitly declined it as out of scope:

- [LuteOrg/lute-v3#242 "Parallel text"](https://github.com/LuteOrg/lute-v3/issues/242) — closed as
  a duplicate of the issue below.
- [jzohrab/lute-v3#172 "Add 'bidirectional reader' capability"](https://github.com/jzohrab/lute-v3/issues/172)
  — the maintainer: *"Lute's not a bidirectional reader... it does rather fall outside of Lute's
  design paradigm of 'read and look up'."* He also flagged the core difficulty: *"how to handle
  missing sentences, misaligned sentences?"*

So this stays a fork-only feature. See [CLAUDE.md](../../CLAUDE.md) for the general guidance on
keeping fork-only work low-conflict against upstream merges.

## Scope of this branch

In scope now:

- A bilingual reading view toggle, rendered as a two-column grid, one row per paragraph.
- Machine-translation generation of the right-hand column, on demand, cached per paragraph.
- Pluggable translation backend: OpenAI, Claude (Anthropic), DeepL, or a local OpenAI-compatible
  endpoint (Ollama/LM Studio).

Explicitly out of scope **here** (it's its own feature, see above):

- **Book pairing** — importing two independently-produced editions of the same book (e.g. a
  published ES edition and its EN translation, each as their own EPUB) and aligning them
  paragraph-by-paragraph. See [`../book-pairing/SPECS.md`](../book-pairing/SPECS.md) — now spec'd
  and being built before this MT path, not after.

## Documents

- [SPECS.md](SPECS.md) — architecture and design.
- [TASKS.md](TASKS.md) — implementation checklist.
