# Legacy .NET Codebase Recovery — Project Brief

> This file is a briefing document for a separate project: reconstructing a
> legacy .NET C# codebase from ~1000 photographs of a Visual Studio IDE plus
> supporting screenshots of Swagger contracts and SQL stored procedures.
>
> **Usage:** on the target machine, create a fresh repo for the recovery tool
> and copy this file in as `CLAUDE.md`. Claude Code auto-reads it on session
> start, so every new session inherits the decisions below without
> re-litigating them.

## Context

The original git repo for this system is gone. What we have:

- ~1000 photos of a Visual Studio editor, taken by scrolling through files
  and capturing screens sequentially. Mixed: some frames show editor chrome
  (tabs, line numbers, Solution Explorer), some don't.
- Separate folders of screenshots for Swagger contracts and SQL stored
  procedures. These are ground truth for API surface and data layer.
- Eventual read access to one of the databases in a test environment —
  available *later*, not at start. Usable for cross-validating extracted
  SQL once we have it.

### What we need to recover

1. **API surface** — routes, verbs, DTOs. Primarily from Swagger
   screenshots; C# controllers confirm and fill gaps.
2. **SQL layer** — stored procs, inline SQL, table and column names.
   Primarily from the SQL screenshots; C# data-access code fills the glue.
3. **External integrations** — how this system talked to upstream sources.
   Mainly from the C# photos: `HttpClient` usage, auth patterns, endpoint
   URLs, field mappings.

### Success criteria

- Per-source-file `.cs` text files reconstructed, in a folder tree matching
  detected namespaces.
- An OpenAPI 3 spec generated from Swagger screenshots and validated
  against C# controllers.
- A SQL inventory (stored procs + inline SQL) tagged by table.
- An integrations map (host → auth → payload shape).
- A `CODEBASE_MAP.md` summarising the above, with honest flagging of gaps,
  low-confidence extractions, and photos that need re-shooting.

## Decisions already made

These are settled. A new session should not re-open them without a specific
reason.

| # | Decision | Implication |
|---|----------|-------------|
| 1 | Source = screen photos of Visual Studio | Prompt uses chrome cues (tabs, line numbers) |
| 2 | Capture method = scroll-and-shoot, overlap mixed | Handle both overlap and gaps between frames |
| 3 | Fidelity = structural overall, exact for SQL + route attributes + identifiers | Prompt surfaces token-level confidence in those contexts |
| 4 | Content splits into 3 folders: `code/`, `swagger/`, `sql/` | One prompt per folder, not one universal prompt |
| 5 | Batch API for main runs (24h OK); sync for dry-runs | `--mode=batch` default, `--mode=sync` for dry-run |
| 6 | Secrets unlikely, skip scrub step | Still gitignore raw extraction log as a precaution |
| 7 | `claude-opus-4-7` for vision; `claude-haiku-4-5` for Phase 2 text analysis | See `config.py` |
| 8 | Prompt caching on system prompts; tool use for structured output | Not "return JSON in text" |
| 9 | Image preprocessing by default: autocontrast + resize to 1500px long edge | PIL, ~15 lines |
| 10 | Fresh repo; photos outside + gitignored; extracted `.cs` committed | See layout below |
| 11 | Phase ordering: Swagger → SQL → C# | Swagger and SQL are higher-signal-per-image |
| 12 | Ship-and-show dry-runs: draft, run 5, review together | No prompt review before first run |

## Tech stack

- Python 3.10+
- `anthropic` SDK (reads `ANTHROPIC_API_KEY` from env)
- `natsort`, `pillow`, `tenacity`
- No other runtime deps.

## File layout

```
legacy-recovery/                  # git repo on target machine
├── CLAUDE.md                     # this file
├── extract_codebase.py
├── prompts/
│   ├── code.md
│   ├── swagger.md
│   └── sql.md
├── schemas/                      # tool-use input_schemas
│   ├── code_extraction.json
│   ├── swagger_extraction.json
│   └── sql_extraction.json
├── raw_extraction/               # gitignored
│   ├── code.jsonl
│   ├── swagger.jsonl
│   └── sql.jsonl
├── extracted/                    # committed
│   ├── code/                     # reconstructed .cs files
│   ├── openapi.yaml
│   └── sql/                      # one .sql per stored proc
├── CODEBASE_MAP.md
└── .gitignore                    # photos/, raw_extraction/, .env
```

Photos live at `~/legacy-recovery-photos/` (outside the repo) with
subfolders `code/`, `swagger/`, `sql/`.

## Technical plan

### Phase 1a — Swagger extraction (start here)

- Input: `~/legacy-recovery-photos/swagger/`
- Output: `extracted/openapi.yaml` (merged from all Swagger screenshots)
- Prompt: literal extraction of route, method, params, request schema,
  response schema. Tool-use schema mirrors an OpenAPI path item.
- Rationale for going first: Swagger is the cleanest OCR target and gives
  us API-surface ground truth that anchors everything else in Phase 2.

### Phase 1b — SQL extraction

- Input: `~/legacy-recovery-photos/sql/`
- Output: `extracted/sql/<proc_name>.sql`
- Prompt: exact transcription of stored proc text. Tool-use schema
  requires:
  - `name`, `params`, `body_sql`
  - `tables_referenced` (list)
  - `low_confidence_tokens` (list of `{line, text, reason}`)
- The low-confidence list is the mechanism for "exact fidelity on SQL"
  from decision #3 — it tells us exactly which tokens to spot-check
  against the photo.

### Phase 1c — C# code extraction

- Input: `~/legacy-recovery-photos/code/`
- Output: `extracted/code/<namespace-path>/<Filename>.cs`
- Prompt: literal transcription. Tool-use schema requires:
  - `code_text` — raw code visible in the photo
  - `filename_from_tab` — string or null (from editor chrome if visible)
  - `starts_new_file` — boolean
  - `continues_previous` — boolean
  - `likely_namespace` — from `namespace` declaration if visible
  - `starts_mid_statement` / `ends_mid_statement` — booleans, used for
    gap detection
  - `notable` — list of `{kind: "sql"|"route"|"http_call"|"stored_proc", text, line}`
  - `low_confidence_tokens` — focused on identifiers and attribute
    arguments specifically
- Each call is given the last ~20 lines of the previous photo's
  `code_text` as context, so the model can detect continuation vs.
  file-switch confidently and so overlap becomes visible to it.

### Phase 1 — Assembly

After per-image extractions for a folder:

1. Order photos by `natsorted(filename)`.
2. Walk consecutive pairs (N, N+1). If N ends mid-statement and N+1
   continues:
   - Run text-overlap dedup (longest common suffix of N / prefix of
     N+1, minimum 3 lines).
   - If overlap is found, join with dedup.
   - If not, concatenate with a marker: `// [GAP — overlap not
     detected, content may be missing between photos IMG_X and IMG_Y]`.
3. Split on detected file boundaries into separate `.cs` outputs.
4. Place each file at `extracted/code/<namespace>/...` based on its
   declared namespace.
5. Produce `CODEBASE_MAP.md`: file list, gap markers, low-confidence
   tokens, notable-items index (all SQL, routes, HTTP calls found).

### Phase 2 — Analysis

Text-only, so use `claude-haiku-4-5` (much cheaper). Inputs are the
extracted files, not the photos.

1. **OpenAPI validation** — diff the Swagger-derived spec against routes
   found in C# controllers. Report mismatches (route exists in Swagger
   but not in code, code has route not in Swagger, signature drift).
2. **SQL inventory** — merge stored procs (Phase 1b) with inline SQL
   from C# (Phase 1c). Group by table. When test DB access is
   available, run a second pass that cross-validates column names.
3. **Integrations map** — scan C# for `HttpClient` / `WebClient` /
   `WebRequest`, group by host, capture auth pattern and payload shape.
4. **Quality report** — list of photos flagged for re-shoot (gaps,
   heavy OCR uncertainty, edge cut-offs).

### Phase 3 — Rewrite proposal

Deferred. Do not pre-empt. Revisit only after Phase 2 output is clean.

## Script behaviour (`extract_codebase.py`)

Flags:

- `--folder {code|swagger|sql}` — required. Picks prompt + schema.
- `--mode {sync|batch}` — default `batch`. `sync` for dry-runs and
  targeted re-runs.
- `--dry-run N` — process first N images in sync mode. Default N=5.
- `--assemble-only` — skip API calls, reassemble from
  `raw_extraction/<folder>.jsonl`.
- `--resume-from <image_filename>` — continue sync run from the given
  filename.
- Progress log: current image, N remaining, running cost estimate.
- Retries via `tenacity`: exponential backoff, max 4 attempts on
  429 / 5xx.
- Streaming enabled in sync mode (avoids timeouts on long pages).
- `max_tokens=16384`.

### API call shape

```python
response = client.messages.create(
    model="claude-opus-4-7",
    max_tokens=16384,
    system=[{
        "type": "text",
        "text": SYSTEM_PROMPT,
        "cache_control": {"type": "ephemeral"},
    }],
    tools=[EXTRACTION_TOOL],
    tool_choice={"type": "tool", "name": EXTRACTION_TOOL["name"]},
    messages=[{
        "role": "user",
        "content": [
            {"type": "image", "source": {...}},
            {"type": "text", "text": per_image_user_prompt(prev_tail)},
        ],
    }],
)
```

Forcing `tool_choice` onto the extraction tool replaces the "parse JSON
from free text, skip on failure" pattern. JSON parse failures should be
effectively zero, and the schema doubles as documentation of what we
ask for.

### Image preprocessing (always on)

1. `PIL.ImageOps.autocontrast` — helps in darker photos.
2. Resize so long edge ≤ 1500px (preserves code legibility, ~40% token
   savings vs. raw iPhone capture).
3. Skip deskew — screen photos are mostly square-on.
4. Save preprocessed images to `photos/<folder>/_preprocessed/` so we
   can inspect if extraction quality drops.

## Anti-goals

- **Don't paraphrase.** Transcribe literally. If the prompt drifts
  toward "describe the code", fix it.
- **Don't over-engineer.** ~400-line recovery script, not production
  software.
- **Don't start Phase 2 before Phase 1 is clean** in each folder.
- **Don't hallucinate missing content.** Mark with `// [GAP]` or
  `// [UNREADABLE]`. Honest incompleteness beats fake completeness.
- **Don't trust detected filenames blindly.** Flag conflicts in the
  map rather than silently renaming.
- **Don't skip the dry-run.** 5 images per folder, review together,
  then commit to the full batch.

## First-session tasks on the target machine

1. Confirm `ANTHROPIC_API_KEY` is set in the environment.
2. `pip install anthropic natsort pillow tenacity`.
3. Confirm photo folder structure: `~/legacy-recovery-photos/{code,swagger,sql}/`.
4. Build `extract_codebase.py` per the spec above.
5. Dry-run Swagger first:
   `python extract_codebase.py --folder swagger --dry-run 5 --mode sync`
6. Show raw responses, preprocessed images, and the generated OpenAPI
   fragment. Human decides: proceed, adjust prompt, or re-shoot.
7. Repeat dry-run for SQL, then code.
8. Once all three dry-runs look good, submit the full batches.

## Cost expectations

Rough estimates, with prompt caching + Batch API:

- Swagger (~?? images, small): ~$2–5
- SQL (~?? images, small): ~$2–5
- Code (~1000 images, dense): ~$40–80
- Phase 2 (Haiku, text-only): ~$1–2
- **Total: ~$45–95 for the full recovery.**

Worth paying for the quality delta over local OCR.
