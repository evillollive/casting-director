<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="web/assets/logo-dark.svg">
    <img src="web/assets/logo.svg" alt="casting-director" width="380">
  </picture>
</p>

<p align="center"><b>Cast stories, not link slop.</b></p>

<p align="center">
  <a href="https://github.com/evillollive/casting-director/actions/workflows/tests.yml"><img src="https://github.com/evillollive/casting-director/actions/workflows/tests.yml/badge.svg" alt="tests"></a>
  <a href="https://github.com/evillollive/casting-director/actions/workflows/deploy.yml"><img src="https://github.com/evillollive/casting-director/actions/workflows/deploy.yml/badge.svg" alt="Release and deploy"></a>
  <a href="LICENSE"><img src="https://img.shields.io/github/license/evillollive/casting-director" alt="License: AGPL v3"></a>
  <a href="#use-it-in-your-browser"><img src="https://img.shields.io/badge/Tier%200-no%20build-lightgrey" alt="Tier 0 has no build step"></a>
</p>

casting-director is an agentic AI skill that hands you a short ranked list of **people worth a conversation**: the hook for each, why they'd be good on camera, and how to reach them. It doesn't hand you "40 trending repos."

<p align="center">
  <img src="docs/assets/demo-preview.svg" alt="A wide net of developer feeds screened into a short ranked shortlist" width="900">
</p>

Think of it as a casting director's workflow, run as a pipeline.

## The four stages

1. **Sourcing**: cast a wide net across many feeds. Not just the obvious three (Hacker News, GitHub, Reddit) but the places that surface people the aggregators structurally miss: makers and hardware, game jams, video and streams, the fediverse, non-English communities, and science, civic, and accessibility work. See [`sources.md`](sources.md).
2. **Screening**: score each candidate against a casting rubric you author, then cut hard. The screen is where the value is.
3. **The shortlist**: a ranked report where every entry is a short casting brief, not a link dump.
4. **The rolodex**: persistent memory, so nobody gets re-surfaced and "great but not now" people get parked for later.

The skill's job is **taste and judgment**: turning a feed of launches into a handful of castable human stories. A wider net only helps if the screen gets stricter at the same time.

Because these are real people and not repos, the rubric carries a **consent and care** section: what counts as public information, when to hold a name back, and the [`Sensitivity`](rubric.md) line a brief should carry when a story involves a minor, a person at risk, or anything a subject would be alarmed to see written down.

## What's in here

The prompt is the source of truth for every run. Everything else automates it without replacing it.

| Path | What it is |
|------|------------|
| [`prompts/tier0-weekly-scan.md`](prompts/tier0-weekly-scan.md) | **The runtime artifact.** Self-contained and canonical for a run: sources, the compact rubric, the gates, verification rules, exclusions, and the exact output format. Paste it in and run it weekly. |
| [`rubric.md`](rubric.md) | The expanded rubric: scoring guide, gate logic, false-positive patterns, list-level diversity, and a worked example. The deeper companion to the compact rubric in the prompt. |
| [`SKILL.md`](SKILL.md) | A thin agent-skill wrapper (frontmatter + when-to-use + non-negotiables) that points at the prompt and rubric rather than duplicating them. |
| [`skill/casting-director/`](skill/casting-director/) | **The installable skill bundle.** A self-contained, portable copy of the Tier 0 skill (runtime prompt, rubric, sources, seed rolodex, and offline evaluator) you can install into a local agent or another assistant's skills directory. Mirrored from the canonical files by [`tools/sync_skill_bundle.py`](tools/sync_skill_bundle.py) and drift-checked in CI. |
| [`sources.md`](sources.md) | The source list with its 2026 access realities (what's free, what's blocked, what costs money). |
| [`rolodex/`](rolodex/) | Persistent memory: the do-not-resurface list and the taste log that teach the tool your eye over time. |
| [`roadmap.md`](roadmap.md) | The three-tier build path, including the complete Tier 2 app contract. |
| [`tools/casting_eval.py`](tools/casting_eval.py) | A linter for an actual run's output: catches hallucinated candidates, missing sources, undated or stale "why now", gate violations, duplicates, a shortlist clustered on one feed, resurfaced names (including in the parking lot), and briefs that touch a minor or paste private contact details. |
| [`tools/weekly_scan.py`](tools/weekly_scan.py) | The Tier 1 pipeline: pulls public feeds, dedupes, screens, renders the canonical report, and refuses to complete if the evaluator finds an error. |
| [`tools/prompt_builder.py`](tools/prompt_builder.py) | Builds the screening prompt from the canonical Tier 0 markdown, current rolodex, TUNING, and recent taste-log lines. |
| [`tools/sources/`](tools/sources/) | Public HTTP connectors for Hacker News, GitHub, Reddit, Hackaday, and itch.io, all returning one shared candidate shape. |
| [`web/`](web/) | A static browser app: prep this week's prompt with your rolodex baked in, then lint a run's shortlist with an in-browser port of the evaluator. No account, no API key, nothing uploaded. Deployed to GitHub Pages. |
| [`src/app/`](src/app/) | The authenticated Tier 2 Next.js product: shortlist, live scans, rolodex, tuning, taste history, and immutable scan history. It remains separate from the static Pages app. |
| [`prisma/`](prisma/) | The Tier 2 Postgres schema and migration, including relational rolodex history, scan audit data, immutable tuning and taste revisions, and database quality gates. |
| [`src/domain/`](src/domain/) | Provider-neutral typed API and lifecycle contracts. The canonical rubric and evaluator are not duplicated here. |
| [`tests/`](tests/) | The test suite: spec-conformance checks plus adversarial output fixtures. See [`tests/README.md`](tests/README.md). |

## How to use it this week

**Tier 0** remains the zero-infrastructure path:

1. Paste the current contents of [`rolodex/do-not-resurface.md`](rolodex/do-not-resurface.md) into the prompt's DO-NOT-RESURFACE block, and update its TUNING block.
2. Paste [`prompts/tier0-weekly-scan.md`](prompts/tier0-weekly-scan.md) into an AI assistant with live web search on, or a browsing agent that can reach the sources.
3. Read the shortlist. After each run, append a line to the prompt's TASTE LOG based on what it nailed and what it missed.

Want to see what a finished shortlist looks like first? [`tests/fixtures/run_good.md`](tests/fixtures/run_good.md) is a clean sample run that passes every check.

Those edits calibrate the tool's taste. **Don't write a line of pipeline code until the rubric is stable** (see [`roadmap.md`](roadmap.md)). The single source of truth for a run is the prompt; `rubric.md` is where stable lessons graduate, and the two stay in sync with a one-line update when something changes.

## Install as a skill (standalone)

Prefer to run the Tier 0 loop from inside your own agent instead of pasting a
prompt? [`skill/casting-director/`](skill/casting-director/) is a **self-contained,
portable agent skill you can take away on its own.** It has no imports or paths
back into this repo: it bundles its own runtime prompt, rubric, sources, a sample
run, a seed rolodex, and the zero-dependency evaluator. You do not need Tier 1,
Tier 2, an account, an API key, or a database to use it.

Grab just that one folder (download it, unzip a shared
`casting-director-skill.zip`, or sparse-checkout the path) and install it by
copying it into your agent's skills directory:

```bash
# per project
cp -R skill/casting-director <your-skills-dir>/casting-director
```

Then, from any working directory, ask your agent for "a casting-director scan."
On the first run it creates `./casting-rolodex/` (your live do-not-resurface list
and taste log) from the bundled seeds, works the sources, and hands back a ranked
shortlist. Your memory lives in that working-directory folder, not in the
read-only skill, so the rolodex still compounds run to run.

The concrete per-agent skills directories, a full "one run, start to finish"
walkthrough, and a one-command zip packager are in
**[`skill/casting-director/INSTALL.md`](skill/casting-director/INSTALL.md)**. How
the agent runs it is documented in
[`skill/casting-director/SKILL.md`](skill/casting-director/SKILL.md).

## Use it in your browser

There's a static browser front end for the Tier 0 loop in [`web/`](web/). It doesn't run the scan (that's still an AI job that needs live web search and judgment); it removes the copy-paste bookkeeping around it and runs entirely on your device, with no account and no API key:

- **Prep a run** builds this week's prompt with three things injected: your do-not-resurface list, this week's TUNING, and your recent taste-log lines. All three are remembered between weeks, so a fresh chat starts with the eye your previous runs taught it.
- **Evaluate a run** lints the shortlist that assistant returns. It's a faithful in-browser port of `tools/casting_eval.py` (a test asserts the two agree violation-for-violation on every fixture), so gates, required fields, dated and recent "why now", duplicates, feed clustering, resurfaced names, and the sensitivity checks all run offline. Today's date is passed in, so staleness is judged against the week you're actually in.
- **Close the loop** with one click after an evaluation: add the shortlisted names to the rolodex as `surfaced` and the parking-lot names as `parked`, so next week's prompt excludes them automatically.
- **Rolodex** manages your do-not-resurface list in the browser's local storage and exports markdown that's drop-in compatible with [`rolodex/do-not-resurface.md`](rolodex/do-not-resurface.md).
- **Taste log** keeps one line per run about what you loved and what you cut, exports markdown for [`rolodex/taste-log.md`](rolodex/taste-log.md), and feeds those lines back into every prompt you prep.

Open the hosted app:

```text
https://evillollive.github.io/casting-director/
```

Or run it locally:

```bash
cd web
python3 -m http.server 8000
# open http://localhost:8000
```

The app fetches the real prompt, rubric, and sources from `web/content/`, which is a byte-for-byte mirror of the canonical files. Regenerate it with `python tools/sync_web_content.py` after editing any of them; a test fails if the copies drift.

## The build path, in one breath

- **Tier 0**: one rich prompt, run manually each week, to calibrate taste. It stays available as the no-infrastructure path.
- **Tier 1**: the implemented sweet spot. Public feed connectors, canonical prompt assembly, persisted dedupe, structured screening, exact report rendering, evaluator enforcement, and scheduled GitHub Issues.
- **Tier 2**: a hosted app with Postgres, a durable rolodex, scan operations, tuning, taste history, and two-way markdown sync. Build it only after Tier 1 reports are trusted.

Build them in order, since the rolodex gets more useful with every run.

## Documentation

| Need | Start here |
| --- | --- |
| Tier 1 pipeline, Tier 2 app, tests and deploy | [Running casting-director](docs/RUNNING.md) |
| The full rubric | [rubric.md](rubric.md) |
| Where candidates come from | [sources.md](sources.md) |
| Where it's headed | [roadmap.md](roadmap.md) |

## Contributing

Most contributing here is teaching the tool your taste, not writing code. See [`CONTRIBUTING.md`](CONTRIBUTING.md) for the weekly loop and the one rule that matters (graduating TASTE LOG patterns into the rubric and prompt together).

## License

AGPL-3.0-or-later. See [LICENSE](LICENSE).
