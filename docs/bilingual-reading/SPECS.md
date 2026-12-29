# SPECS: bilingual side-by-side reading + MT translation

See [README.md](README.md) for scope and why this is fork-only.

## Relevant existing architecture

(File:line references are from the `develop` branch at the time this spec was written — re-check
if `develop` has moved on before implementing.)

- **Book/text model** (`lute/models/book.py`): a `Book` has many `Text` rows (`texts` relationship),
  each `Text` = one *page*, storing the whole page as one string blob (`_text`). `page_count` is
  simply `len(self.texts)` — pages are literal DB rows, not computed. There is **no stored
  paragraph or sentence table** for raw text; paragraphs/sentences are re-parsed from the page's
  string on every render. A `Sentence` table exists but is populated only after a page is read, for
  term/search bookkeeping — not a reusable structural unit for translation alignment.
- **Rendering** (`lute/read/service.py` → `RenderService.get_paragraphs` → `lute/read/render/calculate_textitems.py`):
  given a page's raw text, produces paragraphs → sentences → tokens, re-computed on every page
  view. Rendered via `lute/templates/read/page_content.html`, where each sentence gets a stable
  DOM id (`sent_N`). This re-parse is a pure function of the stored text — **verify this stays
  deterministic** (same input → same paragraph split, same order) before relying on paragraph index
  as a cache key (see Open Questions).
- **Import pipeline** (`lute/book/service.py`, `FileTextExtraction`): dispatches by extension
  (`.txt`, `.epub`, `.pdf`, `.srt`, `.vtt`). EPUB import (`_get_epub_content`) uses `openepub` and
  **flattens the whole book to one string** — chapter boundaries are discarded, only paragraph
  breaks survive. Not a blocker for this branch (paragraph-level MT doesn't need chapter anchors),
  but relevant context for the deferred book-pairing work, which would want them back.
- **Settings pattern** (`lute/settings/forms.py`, `lute/settings/routes.py`, `lute/models/setting.py`):
  key/value `UserSetting` rows, loaded into an in-memory dict by `refresh_global_settings()`. UI is
  a Flask-WTF form; `edit_settings()` iterates fields and persists each. The closest existing
  precedent for "external service config" is the AnkiConnect fields (`use_ankiconnect` boolean +
  `ankiconnect_url` string). No API-key-shaped field exists anywhere yet.
- **Plugin system** (`lute/parse/registry.py`, `plugins/`): Python entry points, but wired
  specifically to language *parsers* (`AbstractParser` subclasses registered under the
  `lute.plugin.parse` entry-point group). Not reused here — four built-in translation backends
  don't need a full plugin bus; a settings-selected strategy is simpler.
- **Migrations**: plain SQL files in `lute/db/schema/migrations/`, named `YYYYMMDD_description.sql`,
  applied by `SqliteMigrator`. Not Alembic. See `lute/db/schema/README.md`.
- **No prior translation feature** of any kind exists beyond per-term dictionary glosses
  (`DBTerm.translation`) — this is new ground, not overlapping anything.

## Design

### Data model

New table, one new migration file (`lute/db/schema/migrations/YYYYMMDD_add_translation_table.sql`)
and a matching SQLAlchemy model in `lute/models/`:

```
translations
  id              INTEGER PRIMARY KEY
  TxID            INTEGER NOT NULL  -- FK -> texts.TxID
  paragraph_index INTEGER NOT NULL  -- 0-based position within the page's parsed paragraphs
  translated_text TEXT NOT NULL
  engine          TEXT NOT NULL     -- e.g. "openai", "claude", "deepl", "local"
  created_at      DATETIME NOT NULL
  UNIQUE (TxID, paragraph_index)
```

One row per paragraph per page. `UNIQUE (TxID, paragraph_index)` makes "translate what's missing"
an upsert-or-skip, not something the app has to de-duplicate by hand.

### Translator abstraction (`lute/translate/`)

```
lute/translate/
  __init__.py
  base.py        # AbstractTranslator
  openai_translator.py
  claude_translator.py
  deepl_translator.py
  local_translator.py   # OpenAI-compatible, configurable base_url
```

`AbstractTranslator.translate(text: str, source_lang: str, target_lang: str = "en") -> str`.

Use the `requests` library directly for all four (already a dependency; avoids adding the `openai`
and `anthropic` SDKs as new deps for what's a single HTTP call each):

- **OpenAI**: `POST https://api.openai.com/v1/chat/completions` (or `/responses`), `Authorization: Bearer <key>`.
- **Claude**: `POST https://api.anthropic.com/v1/messages`, `x-api-key: <key>`, `anthropic-version` header.
- **DeepL**: `POST https://api-free.deepl.com/v2/translate` or the paid host, `Authorization: DeepL-Auth-Key <key>`. Note: DeepL's API shape differs from the other three (dedicated translate endpoint, not a chat completion) — simplest of the four to implement, but don't template it off the LLM ones.
- **Local**: identical request shape to OpenAI's, but `base_url` comes from settings (e.g.
  `http://localhost:11434/v1` for Ollama, or an LM Studio endpoint) and typically no API key.

Backend selection comes from a single settings field (`translation_backend`); only the active
backend's class gets instantiated per call.

### Settings additions

Extend `UserSettingsForm`/`edit_settings()` (`lute/settings/`) with a "Translation" section,
following the AnkiConnect field pattern:

- `translation_backend` — select: `openai` / `claude` / `deepl` / `local`.
- `translation_api_key` — string (password-rendered field; stored the same way other settings are —
  plaintext in the `UserSetting` table, same as the rest of Lute's config, no new risk introduced).
- `translation_base_url` — string, used by `local` (and optionally to override OpenAI/DeepL hosts).
- `translation_model` — optional string, model override (e.g. a specific Ollama model tag).

### Generation flow

On-demand per page, cached:

1. User toggles "bilingual view" on the reading page.
2. Client calls a new endpoint (see below) for the current page.
3. Server re-parses the page into paragraphs (same code path as the normal render), checks which
   `(TxID, paragraph_index)` pairs are missing from `translations`, calls the configured
   `Translator` for each missing one, stores the result.
4. Returns all paragraph translations for the page (cached + newly generated) to the client.

No background job / queue infrastructure — synchronous request, same pattern as the existing
`get_paragraphs` AJAX endpoint. First view of a page in bilingual mode will be slower (one API call
per untranslated paragraph); subsequent views are instant (all cached). The client should show a
loading state, not block silently — see Open Questions.

### Rendering

- A toggle (button/checkbox) on the reading page, persisted per-session or per-user-setting (TBD —
  see Open Questions).
- New CSS grid layout: left column = existing paragraph rendering, **unchanged** (so click-to-gloss,
  term coloring, hover popups all keep working exactly as today); right column = translated text
  for that paragraph. One grid row per paragraph pair, so rows stay visually aligned regardless of
  how differently the two languages wrap — this is what makes it workable without true pixel-perfect
  sync.
- Template changes confined to a new partial (e.g. `lute/templates/read/bilingual_content.html`)
  rather than rewriting `page_content.html`, so normal (non-bilingual) reading is untouched.

### New route

`GET /read/<bookid>/page/<pagenum>/translations` (or similar, mirroring the existing
`get_paragraphs`-style endpoint in `lute/read/routes.py`) — triggers generation of any missing
translations for that page and returns them as JSON (`[{paragraph_index, translated_text}, ...]`)
for the client to splice into the right-hand column.

### Tests

- `lute/translate/`: unit tests per backend with mocked HTTP responses (success, auth failure, rate
  limit / timeout) — assert the request shape sent, not just the parsed response.
- Settings form: validation (e.g. local backend doesn't require an API key; others do).
- Rendering: a template smoke test confirming the left column's DOM is byte-identical to the
  non-bilingual render (regression guard for "didn't break the existing reading view").

## Open questions (for review before/while implementing)

1. **Paragraph-parse determinism** — confirm `get_paragraphs` is a pure function of the stored page
   text (no hidden state, randomness, or dependency on previously-seen terms) before trusting
   `paragraph_index` as a stable cache key. If it's ever not deterministic, the cache needs a
   different key (e.g. a hash of the paragraph's own text instead of its position).
2. **Synchronous translation latency** — first bilingual view of a page blocks on N API calls
   (or local-LLM inference, which can be much slower than a cloud call). Is a loading
   spinner enough, or do we want to kick off translation in the background as soon as the user
   starts a page and have the toggle just reveal whatever's ready?
3. **Per-paragraph vs batched API calls** — translating paragraphs individually is simplest but
   issues N requests per page; batching multiple paragraphs into one prompt/request (especially for
   the LLM backends) would cut latency and cost, at the cost of needing to parse a structured
   response back into per-paragraph pieces. Worth deciding before writing the translators, since it
   changes the `AbstractTranslator` interface (`translate(text)` vs `translate_many(texts)`).
4. **Cost guardrails** — should there be any page-count or paragraph-count warning before
   triggering a batch of paid-API calls, or is that over-engineering for a single-user self-hosted
   tool?
5. **Toggle persistence** — per-book setting, per-user global setting, or just a transient
   client-side toggle that resets each session?
