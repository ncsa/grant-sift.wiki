What to build next, what is parked, and what is deliberately not built. Issues are the source of truth; this page is the view across them. Updated 2026-12-01.

## Next

| | Issue |
| --- | --- |
| Digest emails show every subscriber's address in the To: line | [#92](https://github.com/ncsa/grant-sift/issues/92) |
| Idea match: profile the document once, then search with the profile | [#68](https://github.com/ncsa/grant-sift/issues/68) |
| Idea match over MCP, on the user's own Claude/ChatGPT plan | [#75](https://github.com/ncsa/grant-sift/issues/75) |
| Partner card: up to 3 ranked roster matches + intro email template | [#45](https://github.com/ncsa/grant-sift/issues/45) |
| SAM.gov: Research Board notices no query reaches | [#54](https://github.com/ncsa/grant-sift/issues/54) |
| Remember why calls were ruled out, not just which one was picked | [#22](https://github.com/ncsa/grant-sift/issues/22) |
| Remove lens/axis scaffolding left on main | [#48](https://github.com/ncsa/grant-sift/issues/48) |
| `assess` shows no progress until 10 rows finish | [#24](https://github.com/ncsa/grant-sift/issues/24) |
| Dashboard footer | [#78](https://github.com/ncsa/grant-sift/issues/78) |
| Roster YAML: clarify fields | [#2](https://github.com/ncsa/grant-sift/issues/2) |
| Rewrite the dashboard on a framework | [#19](https://github.com/ncsa/grant-sift/issues/19) |

## Idea match

Where it stands: one file (txt, md, pdf, docx or pptx) read to text in the browser, plus notes, 15,000 characters in total. The whole live catalogue is searched in parallel chunks on the shared model, then one call ranks the shortlist; about 100k prompt tokens and a minute a match. Editing the idea takes a fresh Match. Details on [How it works](https://github.com/ncsa/grant-sift/wiki/Grant-Sift:-how-it-works#idea-match).

The input has a budget because the idea is repeated in every catalogue chunk, so a longer idea costs about four times what it would in one request. The context window is not the limit.

In rough order of value:

1. **Profile the document once, then search with the profile** ([#68](https://github.com/ncsa/grant-sift/issues/68)). One call turns document and notes into a ~400-token profile (aims, methods, field, data and software, team, budget scale, funder keywords); every chunk reads the profile; the final ranking still reads the full document. Each chunk then costs ~400 idea tokens instead of up to 4,000, which frees the document limit to ~60k characters (a whole proposal). Show the profile and let the person edit it, since a bad profile quietly narrows the search; keep a "search with the full text" fallback.
2. **Stream progress from the server** ([#69](https://github.com/ncsa/grant-sift/issues/69), parked). `/api/focus` is one request of about a minute and the page rotates guessed status copy. Server-sent events could show the real stage and partial matches.
3. **Say which part of the idea each match fits** ([#70](https://github.com/ncsa/grant-sift/issues/70), parked). "Fits Aim 2, the data pipeline" makes a long document's matches readable and shows when every match hangs on one small part.
4. **Keep a few ideas in the browser** ([#71](https://github.com/ncsa/grant-sift/issues/71), parked). Still nothing on the server.
5. **Watch an idea** ([#72](https://github.com/ncsa/grant-sift/issues/72), parked). Run a saved idea against new calls and include fresh matches in the digest. Needs the idea on the server, which today it never is, so it needs explicit opt-in and a clear statement of what is stored.

Considered, not planned:

- **Several files at once.** Matching needs one clear description of the idea; several files tend to be a summary plus a CV or budget, which pull matches toward generic calls. Merging into one PDF covers the real case. Matching from a CV is a different feature (match a person, not an idea).
- **Sending the PDF itself.** Lumen's models take text and images, not PDF files, and figures rarely change which call fits.
- **Keyword or embedding prefilter.** It would drop calls before the model reads them, which this project deliberately avoids. Revisit only if the catalogue outgrows the chunked search (8 chunks at most today).
- **Putting the idea first in the prompt.** The catalogue chunk is the prefix Lumen's cache reuses, so it stays first.
- **A bigger-context model.** Helps anyone on their own key, but the shared key stays on Lumen, so the design has to work there.

## Parked

| | Issue |
| --- | --- |
| Per-user and shared group rosters | [#63](https://github.com/ncsa/grant-sift/issues/63) |
| Versioned scoring profile for other departments | [#62](https://github.com/ncsa/grant-sift/issues/62) |
| Fit score that reflects which features are on | [#61](https://github.com/ncsa/grant-sift/issues/61) |
| Detect and explain changes to calls | [#44](https://github.com/ncsa/grant-sift/issues/44) |
| Semantic map of calls with roster overlay | [#43](https://github.com/ncsa/grant-sift/issues/43) |

## Deliberately not built

Award feeds, GitHub issue trackers, an API for other services, a vector store, a job queue, per-user saved filters, and headless-browser rendering for the handful of pages that need it. Each multiplies the maintenance surface for little extra signal. Add one only when its absence has actually cost something.

Also held back on purpose:

- **Crawling.** Sources are pinned in `config/sources.yaml`; the only expansion is a reviewed sitemap rule.
- **Keyword filters before the model.** Every open call is scored.
- **Postgres.** SQLite in WAL mode is enough until there are many concurrent writers or more than one host writing.
- **OIDC in the app.** Identity comes from oauth2-proxy in front of it.
- **Storing ideas, chat transcripts or viewers' keys on the server.**
