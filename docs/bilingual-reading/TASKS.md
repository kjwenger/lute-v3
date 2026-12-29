# TASKS: bilingual side-by-side reading + MT translation

See [SPECS.md](SPECS.md) for design details and open questions — resolve the open questions (or at
least the determinism one, #1) before starting Phase 3.

## Phase 0 — setup

- [x] Branch `feature/bilingual-reading` created off `develop`.
- [x] Spec, task list, README, and `CLAUDE.md` drafted for review.
- [ ] Resolve SPECS.md open questions (determinism check, latency UX, batching, toggle persistence)
      — at least enough to unblock Phase 1/3 decisions below.

## Phase 1 — data model

- [ ] New SQLAlchemy model for `translations` (see SPECS.md schema).
- [ ] New migration file `lute/db/schema/migrations/YYYYMMDD_add_translation_table.sql`.
- [ ] Run `inv db.reset` locally, confirm migration applies cleanly against the dev DB.
- [ ] Unit test: model round-trip (create/query a `Translation` row).

## Phase 2 — translator abstraction

- [ ] `lute/translate/base.py`: `AbstractTranslator` interface (finalize signature per SPECS.md open
      question #3 — single vs batched paragraphs).
- [ ] `lute/translate/openai_translator.py`.
- [ ] `lute/translate/claude_translator.py`.
- [ ] `lute/translate/deepl_translator.py`.
- [ ] `lute/translate/local_translator.py` (OpenAI-compatible, configurable base URL).
- [ ] Unit tests per backend with mocked HTTP (success, auth error, timeout/rate-limit).
- [ ] A small factory/selector function: given current settings, return the configured
      `Translator` instance.

## Phase 3 — settings UI

- [ ] Add `translation_backend`, `translation_api_key`, `translation_base_url`,
      `translation_model` fields to `UserSettingsForm`.
- [ ] Wire persistence through `edit_settings()` / `UserSetting`, same pattern as existing fields.
- [ ] Template: new "Translation" section in the settings form, mirroring the AnkiConnect fields'
      layout.
- [ ] Form validation: local backend doesn't require an API key; others do; backend-specific base
      URL defaults where sensible (e.g. prefill DeepL's host).
- [ ] Manual check: settings save/reload round-trips correctly.

## Phase 4 — generation flow + route

- [ ] New route (`lute/read/routes.py`) to fetch/generate translations for a page's paragraphs,
      returning JSON.
- [ ] Caching logic: re-parse page into paragraphs, diff against existing `translations` rows for
      that `TxID`, call the translator only for missing `paragraph_index`es, upsert results.
- [ ] Route-level test: first call generates and stores; second call for the same page returns
      cached rows without re-calling the translator (mock should assert call count).

## Phase 5 — rendering / UI

- [ ] New template partial `lute/templates/read/bilingual_content.html` (two-column grid, one row
      per paragraph pair); left column reuses existing paragraph render untouched.
- [ ] Toggle control on the reading page (placement/persistence per resolved open question #5).
- [ ] Client-side JS: on toggle-on, call the Phase 4 endpoint, show a loading state, splice results
      into the right column.
- [ ] Manual check across a couple of real books: verify left-column click-to-gloss/term-hover
      behavior is unaffected by the new layout.
- [ ] Template smoke test: left column DOM matches the non-bilingual render (regression guard).

## Phase 6 — polish / review pass

- [ ] `inv full` passes (tests, black, lint).
- [ ] Re-read SPECS.md open questions — confirm each was actually resolved as implemented, not just
      assumed.
- [ ] Update this file and SPECS.md if anything changed shape during implementation.
- [ ] Self-review diff against `develop` for anything that touches shared upstream files more than
      necessary (per the low-conflict guidance in `CLAUDE.md`).

## Explicitly not in this branch

- Book pairing / bitext alignment between two independently-imported translated editions — separate
  future spec, once this lands. See README.md scope section.
