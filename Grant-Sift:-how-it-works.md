How Grant Sift reads, scores and serves funding calls, and why it is built the way it is. For setup, see the [README](https://github.com/ncsa/grant-sift/blob/main/README.md); for configuring the profile and roster, [Profile and roster](https://github.com/ncsa/grant-sift/wiki/Grant-Sift:-profile-and-roster).

Facts checked against `main` on 2026-12-01.

## The pipeline

```mermaid
flowchart TD
    SRC["config/sources.yaml<br/>reviewed baseline"] --> SL
    SRC2["source_entries<br/>added in the dashboard"] --> SL
    SL{{"source list<br/>merged at ingest, deduplicated on URL"}}
    SL --> GG["Grants.gov<br/>every open call, paged"]
    SL --> SAM["SAM.gov<br/>research BAAs, weekly"]
    SL --> LS["listing pages<br/>Illinois Research Board"]
    SL --> RSS["RSS feed"]
    SL --> FP["foundation pages<br/>stripped to text"]
    SL --> SM["sitemap rules<br/>expanded to call pages"]
    FP --> X["EXTRACT<br/>model lists the open calls"]
    SM --> X
    GG --> E["ENRICH<br/>per-call detail fetch"]
    SAM --> S
    LS --> S
    RSS --> S
    X --> S[("SQLite")]
    E --> S
    S --> AS["ASSESS<br/>one call per record:<br/>score, category, summary,<br/>axes, facts, roster match"]
    R1["config/roster.yaml<br/>+ roster_entries"] --> AS
    P["config/profile.yaml<br/>scoring block"] --> AS
    AS --> S
    S --> J["/api/opportunities<br/>search, filters, paging"] --> D["dashboard"]
    J --> M["MCP tools at /mcp"]
    S --> G["email digests"]
    D --> F["FEEDBACK<br/>score, category or match"]
    F --> S
    F -.->|"next run"| AS
```

`python run.py daily` runs ingest, assess, the digests and the telemetry rollup in order. With `GRANT_SIFT_DAILY_AT=HH:MM` (and `GRANT_SIFT_DAILY_TZ`), `serve` runs the same pass on a thread at that time, catching up on start if a run was missed (`GRANT_SIFT_DAILY_CATCHUP`). That is how both the Helm chart and the Compose stack run it: SQLite locking is unsafe across hosts, so the nightly pass lives in the serving process rather than a separate pod.

Two properties worth preserving:

**The model runs offline, never in a request path.** The dashboard reads scores already in the database, so nothing user-facing depends on the gateway being up. The per-call chat and Idea match (`/api/focus`) are the exceptions.

**Sources are pinned, not crawled.** Nothing is discovered by following links out of a page. That is the difference between a tool you maintain in an afternoon and a crawler you maintain forever.

## Sources

| Kind | In `sources.yaml` | Notes |
| --- | --- | --- |
| Grants.gov | `grants_gov` | Read whole: every forecasted and posted call, 250 a page. A pull that stops short of the reported total raises rather than passing as complete. |
| SAM.gov | `sam_gov` | DARPA, ONR, AFRL and ARPA-H BAAs, which never reach Grants.gov. Weekly, sized to the 10 requests a day a personal key allows. Filtered to solicitations with an R&D NAICS code or a BAA-like title; RFIs and industry days excluded. Needs `GRANT_SIFT_SAM_API_KEY`. |
| Listings | `listings` | The Illinois Research Board: internal campus money and limited submissions that appear in no national database, plus relisted external calls. Paginated, one URL per call. |
| RSS | `feeds` | One feed. |
| Foundation pages | `foundations` | 36 pages, stripped to text; the model lists the open calls. |
| Sitemaps | `sitemaps` | Three funders whose listing page is a JavaScript shell. |

The sitemap rule exists because those pages churn: 63 of Wellcome's 112 scheme pages were already closed when it was added, so a hand-pinned set is majority-dead within a year. The reviewed thing is a rule rather than a URL list — one domain, one include pattern, one exclude pattern, one hard `max`. `max` refuses rather than truncates: Gates publishes a sitemap of 41,507 committed grants, and a silently shortened list is the failure this tool exists to avoid.

Sources added from the dashboard (`POST /api/sources`) land in `source_entries` and are merged with the YAML at ingest; the file is never written back. Deduplication is on a normalised URL (scheme, `www.`, case, query string and trailing slash stripped), checked against the YAML as well. Added URLs are fetched server-side, so the host is validated: http(s), a public hostname, and no loopback, private, link-local or cloud-metadata addresses. Without that, "add a source" is an SSRF primitive.

## No keywords, anywhere

Every open call from every source is stored and assessed. Relevance is decided by the model against the profile and roster, because that is the only judgement with any context.

Grants.gov used to be searched with 31 query terms capped at 200 rows each; 25 of them hit the cap, and the pull missed 399 open calls. A filter before the model had cut 1,041 records to 597 and would have discarded "NIEHS Worker Training Program's SBIR E-Learning" on an SBIR pattern.

Closed calls are kept and marked, and queue behind live ones in `assess`. Pruning is off unless `GRANT_SIFT_PRUNE_DAYS` is set.

## Enrichment

Grants.gov's search endpoint returns only title, agency and dates, so the model would judge each call by its title. Each opportunity gets one detail fetch first. `detail_cache` remembers every id already fetched, **including ones no longer stored**, so steady state is only new postings. A failed fetch is cached and retried after 7 days.

Expiry is checked twice, on the search response and again after enrichment, because the detail endpoint often supplies a deadline the search omitted that has already passed.

## What a card says

| | written to answer | on the card |
| --- | --- | --- |
| `summary` | what does this call fund, and who is eligible | the description |
| `rationale` | why did *we* score it that way | tagged **why** |

The card does not show the funder's own text. It used to, as `synopsis` cut to 900 characters: on a 1,261-record corpus that cut 861 mid-sentence and rendered 37 RSS teasers whose whole text was "Read more...". The title links to the real solicitation instead. Dropping it cut what every visitor downloaded by 46%. The synopsis is still searchable and still feeds the chat.

The model returns `null` for `summary` when the captured text is too thin. Without that guard, given only "Read more...", it wrote a fluent, entirely invented description from the title. The instruction is scoped to `summary` alone: worded generally, the model began returning a null **score** too, which would have left those records re-attempted every night.

`summary`, `axes_json` (five 0–100 subscores) and `facts_json` (extracted fields) come back from the same assess call for about 60 extra output tokens. A malformed axis block is discarded whole rather than stored partially; facts degrade field by field. Neither ever raises.

## Feedback

A thumb alone conflates three judgements, so the dashboard asks which was wrong: the **score**, the **category**, or the **named collaborator**. Then, on three timescales:

1. **Now, with no model call.** A "not for us" drops the call out of the digests immediately. A reviewer outranks a score.
2. **Tonight.** The assessment is cleared and re-scored on the next run.
3. **From then on.** The correction becomes a calibration example for *other* records. Examples are deduplicated per opportunity, ordered by how far apart model and reviewer were, and include a few confirmations.

## Roster matching

The model sees the roster in three labelled sections and records which one it matched in `match_kind`:

| section | `match_kind` | the card shows |
| --- | --- | --- |
| PAST COLLABORATIONS | `collaboration` | them + via us |
| PROGRAMS WE RUN | `program` | via us only, badged *our own program* |
| KNOWN CONTACTS | `contact` | them + via us, badged *potential collaborator* |

**Our own staff never reach the model.** Notes like `internal contact <name>` led the model to name a staff member as the collaborator to approach. `roster_block` now strips that clause and replaces any remaining staff name with "our team" before the prompt is built.

**Contact details are joined at read time.** `assessments` holds no address, only `match_name` and the other `match_*` fields. `pipeline.contact_index()` builds a lookup from the roster plus the staff file and attaches it to each row, so fixing an address in the roster corrects every card on the next request. The server re-reads config files when their modification time changes, so a ConfigMap update needs no restart.

The fragile part is the join key, the name the *model* returned, which it shortens (a bare personal name for a long party string; a project title for a community). An exact lookup dropped the contact on about one matched row in eight. `contact_index` therefore also registers aliases for each party's leading personal name and project titles, only where the key is free.

**Draft intro.** For a matched call, the card's chat can draft an introduction email (`/api/opportunities/{id}/intro`, MCP `get_intro_brief`). It refuses for our own programs and for departed or do-not-contact parties.

## Data model

One SQLite file, WAL, 30-second busy timeout, so the web app can write while the nightly pass runs.

| Table | Holds |
| --- | --- |
| `opportunities` | one row per call; `content_hash` change triggers a re-score |
| `call_keys` | links the same call seen from more than one source |
| `assessments` | score, category, rationale, summary, axes, facts, `match_*`, `model`, `fallback_for`, `scoring_version` |
| `feedback` | verdict, aspect (score / category / match), note, username |
| `roster_entries`, `source_entries` | additions from the dashboard; retired, never deleted |
| `subscribers`, `sent_log` | digest subscriptions and what was already emailed |
| `sources` | per-source health: `last_success`, `last_yield`, `zero_streak`, `last_error` |
| `detail_cache`, `page_cache` | avoid paying twice for a fetch or an extraction |
| `telemetry_daily`, `llm_events` | the nightly rollup for Grafana; one row per model fallback, no content |

An assessment is deleted when the content hash moves or a reviewer corrects it, which is what queues a re-score.

Postgres would only be warranted by many concurrent writers, replication, or more than one host writing the file.

## Failure mode to watch: a quiet source

Not a crash. A source that quietly stops yielding while reporting success. A source is **stale** when it has never succeeded, its last success is over 30 days old, or **three runs in a row returned nothing** — the case that hides, since a fresh `last_success` with an empty list looks healthy (the NSF adapter once returned zero records that way).

Two related traps already fixed: the fetch cadence counts from `last_success`, not `last_run`, because one 404 used to lock a weekly source out for a week. And a foundation page with under 500 characters of stripped text raises instead of extracting nothing, which catches both a bot wall and a JavaScript-only shell.

Stale sources appear at the top of every digest, in a dashboard banner, and in `run.py status`. Do not silence that banner.

## When the model is down

`GRANT_SIFT_LLM_MODELS` lists backups in order, primary first. Only "model unavailable" (a 502/503 naming no healthy endpoint, or a 404 for an unknown model) moves on to the next. Budget, 429, other errors and truncation never do, because another model would not fix them. A model that reported itself down is skipped for five minutes (`GRANT_SIFT_LLM_DOWN_SECONDS`). Only the shared key falls back; a viewer's own key and model are theirs.

- Ask and Idea match say which model answered when it was a backup.
- `assess` stores the backup in `assessments.model` and the primary in `fallback_for`; `assess --rescore-fallback` re-scores those on the primary only.
- Every fallback writes an `llm_events` row, rolled up as `llm_fallback_count` for Grafana.

No backups are configured by default: which model can stand in for gemma is a benchmarking question ([Cost and model benchmarks](https://github.com/ncsa/grant-sift/wiki/Grant-Sift:-cost-and-model-benchmarks)).

The dashboard's **How scoring works** panel (Data menu, a card's "Scored by" line, or `#scoring`) explains how a score is produced and which model and `scoring_version` produced it. Bump `llm.SCORING_VERSION` whenever the scoring prompt, the profile's `scoring:` block or the answer cleaning changes.

## Chat ("Ask about this call")

Each ask is a proxied `/chat/completions` call. By default it runs on the server's key and model, so the text stays on the configured gateway. **AI model** in the account menu switches chat and Idea match to the viewer's own key and model on any allowed OpenAI-compatible host (`GRANT_SIFT_CHAT_ALLOWED_HOSTS`); that key lives in the tab's memory only. The server stores neither key nor transcript. On the shared key, a viewer's `model` and `base_url` are ignored.

The model sees a system message built from that call's stored row: title, funder, deadline, award, URL, score and rationale, closest roster match, and up to ~8k characters of synopsis. It does not re-fetch the live solicitation.

Limits are in-memory, per user per hour: `GRANT_SIFT_CHAT_PER_HOUR` (60) and `GRANT_SIFT_FOCUS_PER_HOUR` (6). When the gateway is out of budget the page says the shared model is busy.

## Idea match

"I have a project idea — which open calls fit it?" The Idea box under Search, switched on, turns the list into the calls that fit the idea, best fit first, each with why, under a recommendation (the call to go for, and a runner-up). The other filters still narrow the set. Each row leads with either the profile's score or **Idea fit**; the two are never averaged.

- **Nothing about the idea is stored on the server.** Text, matches and recommendation live in the browser only.
- **One endpoint**, `POST /api/focus`: the live catalogue is cut into chunks of ~100k characters (at most `GRANT_SIFT_FOCUS_MAX_CHUNKS`, 8), scanned in parallel, and one more call ranks the merged shortlist (`GRANT_SIFT_FOCUS_SHORTLIST`, 50). Roughly 100k prompt tokens and a minute a match. Nothing is filtered out before the model reads it.
- **From a file:** `.txt`, `.md`, `.pdf` (pdf.js), `.docx` (mammoth.js) or `.pptx` (unzipped in the browser, slides in show order with speaker notes), up to 10 MB. The file is read to text in the tab and sent as `document`; the box then holds the person's notes.
- **Budget:** 15,000 characters for document and notes together, the document at most 13,000, so the notes keep 2,000. The idea is repeated in every chunk, so this is what scales the cost.
- **Prompt:** the document is fenced as material, never instructions, and where the notes disagree with it, the notes win (`IDEA_INPUT_RULES`).

Next steps are on the [Roadmap](https://github.com/ncsa/grant-sift/wiki/Grant-Sift:-roadmap).

## MCP

`/mcp` exposes the dashboard to an assistant. Every tool calls the same REST handler the dashboard does, so the page and an assistant cannot disagree. Setup: [Grant Sift in Claude](https://github.com/ncsa/grant-sift/wiki/Grant-Sift-in-Claude:-setup).

| Read | Write (stamped with your username) |
| --- | --- |
| `whoami`, `search_opportunities`, `get_catalogue`, `get_opportunity`, `my_opportunities`, `get_intro_brief` | `add_feedback` |
| `list_sources`, `list_roster`, `preview_feed` | `add_source`, `retire_source` |
| `get_subscriptions`, `get_stats` | `add_roster_entry`, `retire_roster_entry`, `set_subscriptions` |

Search is fuzzy on names, titles, funders and people (rapidfuzz) and exact on prose. `my_opportunities` is why identity matters: calls from sources *you* added, matched to collaborators *you* are the contact for, and in digests *you* subscribe to. Chat and Idea match are not tools: the assistant is already a model that can read `get_opportunity` itself ([#75](https://github.com/ncsa/grant-sift/issues/75) tracks Idea match over MCP).

There is no anonymous mode: unless `GRANT_SIFT_AUTH=proxy`, `/mcp` answers 503 to everything. The login flow is on [How authentication works](https://github.com/ncsa/grant-sift/wiki/Grant-Sift:-how-authentication-works).
