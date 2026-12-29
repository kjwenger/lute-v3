# Book pairing: upload two EPUBs, read them aligned side by side

**Status:** planned, not yet implemented. Branch: `feature/bilingual-reading` (same branch as the
MT-translation work — see [`../bilingual-reading/`](../bilingual-reading/README.md); this is now
the **primary** feature for this branch, per direct user priority — the MT path is secondary/later).

## What this is

Upload two independently-produced EPUB editions of the same book — e.g. a published Spanish
edition and its published English translation, each the real original text, not machine-translated
— and read them side by side, paragraph-aligned, chapter by chapter.

This is explicitly **not** the MT-translation feature in `../bilingual-reading/`. That one generates
an English column on the fly from a single source text via an API. This one links two already-whole,
already-human-translated texts you supply yourself, and figures out which paragraphs correspond.

The motivating use case: seeing how a human translator actually handled hard-to-translate material
— jokes, wordplay, cultural references — by reading the original and the translation next to each
other, not just getting *a* translation. Automatic paragraph alignment will sometimes get this
wrong (translators restructure humor more than plain prose), so manual correction of a misaligned
spot is treated as a first-class part of this feature, not an afterthought.

## Documents

- [SPECS.md](SPECS.md) — architecture and design.
- [TASKS.md](TASKS.md) — implementation checklist.
