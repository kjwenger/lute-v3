# SPECS: book pairing (two human-translated EPUBs, aligned side by side)

See [README.md](README.md) for what this is and how it differs from the MT path.

## Relevant existing architecture (new findings beyond `../bilingual-reading/SPECS.md`)

- **`openepub.Epub`** (installed dependency, see `.venv/lib/.../openepub/epub.py`): `Epub.get_text()`
  — which Lute's current `_get_epub_content()` (`lute/book/service.py`) calls — flattens the whole
  book by joining every spine item's text with `"\n"`, losing chapter boundaries. But the library
  already exposes the boundary we need: `Epub.iterpackages()` → `package.iterspine()` yields each
  spine item (one XHTML file, almost always one chapter/section) **in reading order**, and
  `item.get_text()` gives that single item's text with paragraph breaks intact (via a
  BeautifulSoup block-walk). We don't need a new EPUB library or to patch this one — just call
  `iterspine()` ourselves instead of `get_text()`.
  - Caveat: the spine lists every XHTML item the publisher included — cover, half-title, TOC,
    front/back matter — not just "real" chapters. No metadata distinguishes them. Two independent
    editions of the "same" book will often have a different number of these. See Phase A below.
- **No raw file retention**: `lute/book/service.py`'s import path extracts text immediately and
  discards the uploaded file — `source_uri` only stores a URL, never uploaded bytes. So pairing
  **cannot** be bolted onto two already-imported books after the fact; it needs its own combined
  upload step that processes both EPUBs together, before either becomes an ordinary `Book`.
- **Manual page-break mechanism already exists and is reusable as-is**: `Repository._split_text_at_page_breaks`
  (`lute/book/model.py:156-169`) splits text into pages wherever a line is exactly `---`, *before*
  the normal paragraph/token-threshold pagination (`_split_pages`, line 171) runs on each resulting
  segment. If our import code joins each EPUB's extracted chapter texts with `\n---\n`, every
  chapter is guaranteed to start a fresh `Text` (page) row — **with zero changes to Lute's core
  pagination code.** A very long chapter can still spill onto more than one page (the per-segment
  token-threshold pagination still applies within a chapter), so "page N ⇒ chapter N" only holds
  exactly if we also pass a large enough `threshold_page_tokens` for paired-book imports to keep
  each chapter on one page. Simpler alternative: accept that a long chapter may span pages N..N+k on
  both sides and track a page-range per chapter instead of a single page number — see Open Questions.
- This means: **no separate chapter-mapping table is needed.** "Chapter" and "page" become the same
  unit for a paired book (modulo the long-chapter caveat above), so alignment can reuse the exact
  `(TxID, paragraph_index)` addressing scheme `../bilingual-reading/SPECS.md` already designed for
  the MT path's `translations` table — same shape, different source of the right-hand text.
- **Both columns can be fully glossed.** Unlike the MT path (where the translation is plain text,
  no term-tracking), here *both* sides are ordinary imported `Book`s — so both columns can render
  through Lute's normal paragraph renderer, with click-to-gloss, term coloring, and hover popups
  working on both languages simultaneously. Worth calling out as a real advantage of this feature
  over MT, not just a consequence of reuse.

## Design

### Upload flow

A new, separate import path (not reusing the single-book upload form) that takes two EPUB files and
two languages in one step:

1. User uploads EPUB A (e.g. Spanish) + EPUB B (e.g. English), picks a language for each.
2. For each file: `Epub(stream=...)`, iterate `package.iterspine()`, call `.get_text()` per item,
   collect the ordered list of chapter-texts.
3. **Phase A — chapter reconciliation** (see below) — produce two equal-length, order-matched lists
   of chapter texts, one per book.
4. Join each book's reconciled chapter list with `\n---\n`, run through the existing
   `import_book()` pipeline unchanged (with a large `threshold_page_tokens` for this import so
   chapters don't get split mid-page under normal circumstances).
5. **Phase B — paragraph alignment** (see below) — for each page-pair (now 1:1 by construction),
   align paragraphs and store the result.
6. Create one `book_pairs` row linking the two resulting `Book`s.

### Phase A: chapter reconciliation

Don't try to be clever about which spine items are "real" chapters — two independently-produced
editions can differ by a front-matter page or two, and a length-based heuristic will be wrong often
enough to be worse than just asking. Simple approach:

- If both chapter-text lists are the same length: done, 1:1 by position, no further input needed.
- If they differ: show a manual reconciliation screen — each book's chapter list as a column (index,
  character count, first ~60 characters as a preview), and let the user check off which entries to
  exclude (typically a stray cover/TOC/foreword item) until both lists are equal length and visibly
  correspond. This is a confirmation UI, not an algorithm — the mismatch-detection problem genuinely
  isn't solvable reliably from text alone, so push it to a human judgment call instead of guessing.

### Phase B: paragraph alignment within a page-pair

Simplified Gale-Church-style alignment — length-ratio based, no ML/embeddings, pure Python, fast
enough to run eagerly over an entire book pair at pairing time (not on-demand like the MT path,
since both texts are already fully available and there's no API cost):

1. Split each page's text into paragraphs the same way Lute's own renderer will (reuse
   `RenderService.get_paragraphs`'s paragraph-splitting step directly, so alignment indices and
   render-time indices can never drift apart — see Open Questions on this file re: determinism,
   which applies here too).
2. Compute each paragraph's character length.
3. Compute `r` = (total chars in book B's page) / (total chars in book A's page) — the *local*
   expected length ratio for this chapter, not a fixed assumption, since verbosity drift between
   languages varies chapter to chapter.
4. Dynamic program over the two paragraph sequences allowing alignment "beads" of type 1-1, 1-0,
   0-1, 2-1, 1-2 (occasionally 2-2), where each bead's cost is how far its observed length ratio
   deviates from `r` (e.g. squared log-ratio), plus a small fixed penalty per bead to discourage
   needless fragmentation. Pick the minimum-total-cost path (straightforward O(n·m) DP — a chapter
   has at most a few hundred paragraphs, trivial to compute).
5. Store each bead as one row: `(book_pair_id, page_order, a_para_start, a_para_end, b_para_start,
   b_para_end)`.

This is the well-known Gale & Church (1993) family of algorithms, just with a simplified cost
function (no corpus-trained variance model) — appropriate for a single-user tool where "good enough,
with easy manual correction" beats "statistically optimal."

### Manual realignment (first-class, not deferred)

Given the motivating use case — seeing how *humor specifically* was reimagined, which is exactly
where automatic alignment is most likely to drift (translators take the most liberty there) — the
bilingual reading view needs a lightweight way to fix a wrong bead: e.g. select two adjacent rows on
either side and merge them, or split one row into two, updating the stored `paragraph_alignments`
row(s) directly. This reuses the same two-column grid UI from `../bilingual-reading/SPECS.md`, with
an edit affordance added. Scope the *interaction* simply (merge/split two adjacent beads) — don't
build a general drag-and-drop realignment editor for v1.

### Data model

Two new tables (new migration file per the existing convention, `lute/db/schema/migrations/`):

```
book_pairs
  id              INTEGER PRIMARY KEY
  book_a_id       INTEGER NOT NULL  -- FK -> books.BkID
  book_b_id       INTEGER NOT NULL  -- FK -> books.BkID
  primary_book_id INTEGER NOT NULL  -- which of the two is the "main" reading side by default
  created_at      DATETIME NOT NULL

paragraph_alignments
  id              INTEGER PRIMARY KEY
  book_pair_id    INTEGER NOT NULL  -- FK -> book_pairs.id
  page_order      INTEGER NOT NULL  -- chapter/page index, same for both books by construction
  a_para_start    INTEGER NOT NULL
  a_para_end      INTEGER NOT NULL  -- inclusive; > start for a 2-1/1-2 bead, i.e. a merge
  b_para_start    INTEGER NOT NULL
  b_para_end      INTEGER NOT NULL
  bead_order      INTEGER NOT NULL  -- position within the page, for ordering 0-paragraph beads
```

A 1-0 or 0-1 bead (a paragraph with no counterpart) is represented with `*_start > *_end` (or a
null-able pair of columns — pick one convention when implementing, documented either way).

### Rendering

Same two-column grid partial as the MT path, but:
- Both columns render through the normal paragraph renderer (full click-to-gloss on both sides),
  not just the left.
- Row source is `paragraph_alignments`, not a `translations` table lookup.
- The merge/split realignment affordance described above.

## Open questions (for review before/while implementing)

1. **Long chapters spanning multiple pages** — decide whether to force one page per chapter via a
   large `threshold_page_tokens` (simplest, but a very long chapter becomes one very long page) or
   to track a page-*range* per chapter and align across that range (more correct, more code). Lean
   toward the former for v1 given "simple enough" is the explicit goal.
2. **Paragraph-split determinism** — alignment is computed once at pairing time using a specific
   paragraph split; Lute's renderer re-derives paragraphs on every view. These must never disagree,
   or stored alignment indices silently point at the wrong text. Same underlying risk as open
   question #1 in `../bilingual-reading/SPECS.md` — worth resolving once, for both specs.
3. **Three-plus editions** — out of scope for v1: `book_pairs` is strictly two books. A future
   "pair of pairs" or N-way alignment isn't designed here.
4. **Language direction UI** — does `primary_book_id` actually change anything about rendering
   (e.g. left vs. right column, default reading language for term-popups), or is it purely a label
   for now?
5. **Chapter reconciliation UX details** — exact look of the manual reconciliation screen (checkbox
   list vs. drag-to-exclude) isn't designed here, just the requirement that it exists.
