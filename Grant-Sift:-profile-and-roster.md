How to tell Grant Sift who it is for (the profile), who the group knows (the roster), and how to stand up an instance for another group.

Facts checked against `main` on 2026-12-01.

## Profile

Nothing about the group is written in code. `config/profile.yaml` holds the organisation (name, sign-in email domain, crawler contact), the scoring prompt (who the group is, categories, score guide, axes, and what the score is called), page wording and theme, the email digests, and the "Call type" chips. The shipped file is the NCSA RSE group; `config/profile.general.yaml` is field-neutral and `config/profile.incore.yaml` is the IN-CORE instance. Set `GRANT_SIFT_PROFILE` to use another file; restart to pick up an edit.

Two kinds of setting, with different costs:

- **`scoring:`** is what the model judges each call on. Score, category and axes are stored per call, so changing it means re-scoring: `python run.py assess --rescore-all` requeues every open call (old scores stay visible until replaced), and each nightly run works through `--limit` of them. Bump `llm.SCORING_VERSION` with it. The default profile rebuilds the RSE prompt byte for byte (`tests/fixtures/assess_system_rse.txt`), so that instance's scores stay valid.
- **Everything else** is rules and wording over what is already stored. Change freely; no re-scoring.

Digests and chips are rules over `category`, `score`, `source`, `deadline` and `match_name`:

```yaml
digests:
  - id: ci-programs                 # subscriptions are stored under this id
    label: CI / research-software programs
    category: [ci_program]          # must be a scoring category
    min_score: 60
```

Rule keys: `category`, `source`, `exclude_source`, `min_score`, `deadline_within_days`, `has_match`. An unknown key, a category the scorer never assigns, or a duplicate id stops the app at start-up rather than silently matching everything or nothing. The RSE profile ships five digests: `ci-programs`, `embedded`, `foundations`, `closing-soon`, `roster-match`. Subscribe in the dashboard under **Personalize → Email digests**; mail goes out when `GRANT_SIFT_SMTP_HOST` is set (campus relay: [KB 47888](https://answers.uillinois.edu/illinois/47888)).

Deployment settings are environment, not profile: the gateway (`GRANT_SIFT_LLM_BASE_URL`, and `GRANT_SIFT_LLM_NAME` for what the page calls it) and the digest sender (`GRANT_SIFT_FROM`).

## Roster: one entry per party, projects optional

`config/roster.yaml` is the whole roster: one entry per **party** (a person, a team, or an organisation), with `projects` a list that may be empty. A project is *evidence about* a party, not a different kind of record. The roster used to be split into collaborations and outreach contacts, and the same person landed in both with contradictory status, so a co-author on a live proposal was labelled "we have never worked with them". One entry per party makes that unrepresentable.

`status` is derived from `projects` and should normally be absent:

| projects | status | meaning |
| --- | --- | --- |
| none | `prospect` | a lead |
| ongoing or recent | `warm` | you would call them tomorrow |
| all older than four years | `cold` | real past work, gone quiet |

Set it by hand only for `departed` and `do-not-contact` (dropped at load time). `kind: program` marks the group's own platforms and programs, where there is nobody outside to introduce yourself to. `our_contact` names the people on our side who know the party (`ncsa_contact` is still read).

`config/staff.yaml` (or `ncsa_staff.yaml`, its older name) stays separate on purpose: it is *us*, mapping the names in `our_contact` to addresses so the dashboard shows both ends of an introduction. Put staff in the roster and the matcher starts matching you to yourself.

Entries added in the dashboard (**Roster** panel, `POST /api/roster`) go to `roster_entries`, default to `cold`, and are never written back to the file. A new entry cannot retroactively match calls already scored; `assess --rematch` clears assessments that matched nobody.

## Building the roster

```bash
python scripts/build_contacts.py outreach.tsv config/contacts.yaml  # import a sheet
python scripts/crawl_areas.py resolve config/roster.yaml            # match names offline
python scripts/crawl_areas.py crawl   config/roster.yaml            # ~5s/person, resumable
python scripts/build_roster.py                                      # merge everything
```

- `build_contacts.py` turns an outreach spreadsheet into entries. It auto-corrects a misspelled name only when the email netid corroborates it and flags everything else for review. Its output is transient.
- `crawl_areas.py` fills `areas` from Illinois Experts, because a department alone makes everyone in it look identical to the matcher. It honours `Crawl-Delay: 5`, caches under `.cache/`, and rejects a profile whose surname does not match.
- `build_roster.py` merges collaborations, imported contacts and projects into one file, deduplicating on surname plus first initial. It is idempotent. Its `PROMOTIONS` table holds projects transcribed by hand from `Projects/`; `SECOND_PASS` holds partners supplied by someone who knows the work. It refuses to surname-match a compound name like "A (PI), with B and C", whose last token is a third person's surname.

**Reading proposals.** `Projects/` is gitignored and dockerignored: it holds real proposal text. Evidence goes into `PROMOTIONS` by hand, and only where the relationship is stated in prose. NSF proposals embed a *Collaborators & Other Affiliations* table listing everyone a PI has co-authored with, and matching roster names against proposal text suggested 63 collaborations that do not exist. Anything automated here must skip those tables.

## Another instance

Another department, or no field at all, is a separate deployment with its own database, roster and profile. On Kubernetes, a separate Helm release:

```bash
kubectl create namespace grant-sift-general
kubectl -n grant-sift-general create configmap grant-sift-profile \
  --from-file=profile.yaml=config/profile.general.yaml
# values: profile.existingConfigMap: grant-sift-profile, its own ingress host,
# roster ConfigMap and secrets; then helm upgrade --install.
```

`helm/grant-sift/values-software-dev-incore.yaml` is a worked example. On one VM, see [Deploy on a VM](https://github.com/ncsa/grant-sift/wiki/Grant-Sift:-deploy-on-a-VM).

To skip re-crawling, seed its database from a copy of an existing one with the group's own state removed, then re-score:

```sql
DELETE FROM assessments; DELETE FROM feedback; DELETE FROM roster_entries;
DELETE FROM subscribers; DELETE FROM sent_log;
```
