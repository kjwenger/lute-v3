# TASKS: book pairing

See [SPECS.md](SPECS.md) for design. This is now the **primary** feature for this branch — build
this before the MT-translation path in `../bilingual-reading/`.

## Phase 0 — setup

- [x] SPECS, TASKS, and README drafted for review.
- [ ] Resolve SPECS.md open questions #1 and #2 (long-chapter pagination, paragraph-split
      determinism) before starting Phase 2 — both affect the data model's correctness, not just UX.

## Phase 1 — combined upload + chapter extraction

- [ ] New import path (route + form) accepting two EPUB files + two languages.
- [ ] Chapter extraction: `Epub(stream=...).iterpackages()` → `iterspine()` → `.get_text()` per
      item, for each uploaded file.
- [ ] Phase A reconciliation screen: show both chapter lists (index, char count, preview), let the
      user exclude entries until counts match.
- [ ] Join each reconciled chapter list with `\n---\n`, run through existing `import_book()` with a
      large per-chapter token threshold (resolve open question #1 first).
- [ ] Manual check: upload two real paired EPUBs, confirm both books import with chapter-aligned
      pages (`Text.order` 1 ⇒ chapter 1, etc.).

## Phase 2 — data model

- [ ] `book_pairs` table + migration.
- [ ] `paragraph_alignments` table + migration.
- [ ] SQLAlchemy models for both.

## Phase 3 — paragraph alignment

- [ ] Paragraph splitter reused directly from `RenderService.get_paragraphs` (not a reimplementation
      — enforces the determinism open question #2 by construction).
- [ ] Gale-Church-lite DP: length-ratio cost, 1-1/1-0/0-1/2-1/1-2 beads, per page-pair.
- [ ] Run alignment for every page-pair in a book pair at creation time; store rows.
- [ ] Unit tests: alignment on constructed paragraph lists with known expected beads (e.g. a clean
      1-1 case, a 2-1 merge case, a 1-0 dropped-paragraph case).

## Phase 4 — rendering

- [ ] Two-column grid partial, reused/adapted from `../bilingual-reading/`'s rendering work if that
      exists yet, else built here first (both features share this partial).
- [ ] Both columns fully glossed (reuse normal paragraph renderer on both sides, not just one).
- [ ] Merge/split realignment affordance on a bead (updates `paragraph_alignments` directly).
- [ ] Manual check with a real pair: read a chapter with a known tricky joke/wordplay passage,
      confirm the alignment lands sensibly there or is easy to fix if not.

## Phase 5 — polish / review pass

- [ ] `inv full` passes.
- [ ] Re-read SPECS.md open questions — confirm each was resolved as implemented.
- [ ] Self-review diff against `develop` for unnecessary touches to shared upstream files.

## Explicitly not in this version

- N-way (more than two editions) alignment.
- Automatic chapter reconciliation (heuristic matching) — manual confirmation only, per SPECS.md.
