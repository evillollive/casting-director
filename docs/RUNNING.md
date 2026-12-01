# Running casting-director

Setup and operations for everything past the paste-a-prompt Tier 0 loop. Start with the [README](../README.md).

## How the skill relates to this repo

The bundle is a byte-for-byte mirror of this repo's canonical files, so the skill
and the project never tell two different stories. After editing any canonical
file, run `python tools/sync_skill_bundle.py`; a test and a CI step fail if the
copies drift. In short: the skill is the portable Tier 0 you can hand to anyone,
while this repository additionally carries the scheduled Tier 1 pipeline and the
hosted Tier 2 app built on the same editorial contract.

## Run the Tier 1 pipeline

Tier 1 automates the same loop without replacing its canonical prompt or its taste layer. It reads public feeds, tolerates and reports individual source failures, removes do-not-resurface and previously seen candidates, asks a configurable model endpoint for structured briefs, applies the two real shortlist gates, renders the exact Tier 0 report format, and runs `casting_eval.py` before recording the run as seen.

Set the provider-neutral endpoint configuration:

```bash
export CASTING_LLM_API_KEY="..."
export CASTING_LLM_API_URL="https://your-model-endpoint.example/v1/chat/completions"
export CASTING_LLM_MODEL="your-model"
```

Optional TUNING values use `CASTING_TUNING_BEAT`, `CASTING_TUNING_HARD_NOS`, and `CASTING_TUNING_MORE_OF`. Then run:

```bash
python tools/weekly_scan.py \
  --output weekly-report.md \
  --run-date "$(date -u +%Y-%m-%d)"
```

Reddit uses the official public per-subreddit Atom feeds and adapts to their strict reset headers. If hosted runners consistently block those feeds with HTTP 401/403, wrap `RedditSource` in the existing `ExpectedFailure` registration in [`tools/sources/__init__.py`](../tools/sources/__init__.py) so known IP blocking stays distinct from connector errors. A future OAuth throughput upgrade should read `REDDIT_CLIENT_ID` and `REDDIT_CLIENT_SECRET` from secrets plus a descriptive `REDDIT_USER_AGENT` setting.

The durable seen list lives at [`rolodex/seen.json`](../rolodex/seen.json) and is committed after each successful scheduled run, so resets are visible in git history. Shortlisted and hard-excluded candidates stay there permanently. Parking-lot candidates receive an eight-week cooldown and can return when their timing changes. The rollout imports the old Actions-cached `.casting/seen.json` once when available. If a non-empty run starts from an empty seen store, the report carries a loud warning for human review.

[`.github/workflows/weekly-scan.yml`](../.github/workflows/weekly-scan.yml) can be dispatched by hand and includes a disabled Monday schedule. Configure `CASTING_LLM_API_KEY` as an Actions secret, plus `CASTING_LLM_API_URL` and `CASTING_LLM_MODEL` as repository variables. A publishing run opens a GitHub Issue only after a second, explicit evaluator pass succeeds, then commits the updated seen state to `main`. If delivery fails, memory is not advanced, so a transient Issue failure cannot silently discard the shortlist.

The pipeline is complete and tested, but its cron is intentionally disabled until live screening is proven. Manual dispatch defaults to `dry_run: true`: it runs sourcing, screening, rendering, and `casting_eval.py`, then uploads the report as an artifact without opening an Issue or advancing seen memory. Re-enable the commented schedule only after one reviewed dry run passes the evaluator and reads like casting briefs rather than link slop.

## Run Tier 2

Tier 2 layers 1 through 4 add a server-rendered Next.js application,
authenticated product APIs, Postgres persistence, and a separately run durable
worker, conflict-aware repository interoperability, operational recovery, and
vendor-neutral runtime packaging while keeping `web/` and the Python engine
authoritative. The worker and tuning preview call the canonical Python sourcing,
prompt, screening, rendering, evaluator, and identity normalization modules;
they do not duplicate the rubric in TypeScript.

Requirements are Node.js 20.9 or newer and PostgreSQL. Configure the variables
in [`.env.example`](../.env.example), then run:

```bash
npm ci
npm run db:migrate
npm run auth:bootstrap -- --email you@example.com --name "Your name"
npm run dev
# in a second process
npm run worker
```

The bootstrap command explicitly creates the first workspace membership and a
random, expiring session token. Enter that token at `/sign-in`; the browser
stores it only in an HTTP-only, same-site cookie. Production never assumes a
development identity or permits unauthenticated product writes. Add later team
members by rerunning the command with their email and name. The first member is
an administrator and subsequent members are regular members.

The health endpoint at `/api/health` reports database readiness, fresh workers,
queued jobs, and expired leases without returning secret values. Run
`npm run worker -- --healthcheck` for worker readiness or
`npm run worker -- --once` to process at most one job. The application is
deployment provider neutral: use any Node.js runtime and PostgreSQL service
that preserve durable jobs and backups. See
[`docs/tier2-scan-engine.md`](tier2-scan-engine.md) and
[`docs/tier2-operations.md`](tier2-operations.md).

Authenticated pages are available at `/` (Shortlist), `/scans/live`,
`/scans`, `/rolodex`, `/tuning`, and `/taste-log`. The product APIs cover
candidate filters and cursor pagination, optimistic candidate edits and bulk
actions, immutable tuning revisions, revisioned taste observations, and durable
scan polling/history. Failed scan output is exposed only as diagnostic output,
never as a shippable shortlist.

Prisma models durable users and workspace membership, authentication identities
and sessions, candidate identity and merge provenance, normalized tags,
append-only notes, candidate status history, scans and per-source progress,
historical screening snapshots, evaluator violations, tuning revisions, taste
log revisions, and markdown sync state. The migration enforces one active scan
per workspace and rejects a completed scan unless evaluation passed with no
ERROR violations.

Preview the existing markdown memory without a database write:

```bash
npm run db:import-memory
```

After migrations and initial team-user provisioning, import it with:

```bash
npm run db:import-memory -- --write --actor editor@example.com
```

The actor is required when taste-log rows exist so authorship is preserved.
This command is the bootstrap path only. Ongoing changes use authenticated
`POST /api/rolodex/sync`, signed webhook/scheduled ingestion, durable export
jobs, `GET /api/rolodex/sync` operational status, and explicit conflict
resolution on `/rolodex`. A markdown DNR deletion never clears Postgres
automatically.

Build the provider-neutral production image and inspect the example topology:

```bash
docker build -t casting-director:local .
docker compose -f docker-compose.production.yml config
```

Backup and restore default to preview/inspection and require deliberate flags
for writes. Full environment, migration, health, recovery, local/git, and
GitHub REST integration contracts are in
[`docs/tier2-operations.md`](tier2-operations.md). Interface adaptation
provenance is recorded in
[`docs/tier2-provenance.md`](tier2-provenance.md).

## Testing

Run the canonical Python suite with `pip install -r requirements-dev.txt` then
`pytest tests/ -q`. It covers spec conformance, the output evaluator, source
connectors, the Tier 1 pipeline, and parity with the static browser evaluator.

For Tier 2, run `npm ci`, `npm test`, `npm run typecheck`, `npm run lint`, and
`npm run build`. The
TypeScript suite covers configuration errors, API optimistic concurrency,
markdown parsing and reconciliation, sync conflict safety, webhook verification,
shortlist gate semantics, scan completion rules, and database invariants. Run
`pytest tests/ -q` for Python, backup/restore, and packaging checks. You can
still run the evaluator directly with
`python tools/casting_eval.py run.md --dnr rolodex/do-not-resurface.md`.

## Deploy

The browser app deploys to GitHub Pages from `main` via [`.github/workflows/deploy.yml`](../.github/workflows/deploy.yml). On each push it computes a semantic version from Conventional Commits, tags a GitHub Release, re-syncs `web/content/`, stamps `web/version.js`, and publishes `web/`. The first successful run enables Pages automatically.
