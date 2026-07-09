# reposition-scout

**REPOSITION Scout** -- the demand-signal scanner. Scan Reddit for validated business pain, score opportunities against the WayToMillion rubric and Noah Kagan's validation framework, and publish a shareable report.

## What It Does

This Claude Code plugin fetches top Reddit posts from one or more subreddits, analyses each post in-session (no subprocess calls), and writes a scored report locally. The local report is complete and free. Publishing to reposition.dev/scout is a separate, explicit step that requires your confirmation.

**Scoring model:** pain severity 30%, commercial viability 25%, specificity 20%, engagement 15%, solvability 10% (0-100 per opportunity). Niche grade = 0.7 * mean(top-5 scores) + 0.3 * Kagan pass rate * 100. Bands: A >= 80, B >= 65, C >= 50, D >= 35, F below 35.

**Kagan validation:** Each opportunity is checked against 4 criteria (pain real, reachable customers, pre-sell signal, simple MVP). An opportunity is Kagan-validated when 3 or more checks pass.

## Installation

Add the REPOSITION marketplace (one-time setup):

```bash
claude plugin marketplace add /path/to/REPOSITION/developer-track/plugins
```

Then install:

```bash
claude plugin install reposition-scout
```

Uninstall:

```bash
claude plugin uninstall reposition-scout
```

## Commands

| Command | Description |
|---------|-------------|
| `/reposition-scout` | Guided scan: ask for niche and subreddits, fetch top posts, score opportunities, write local report, offer to publish |
| `/reposition-scout-dive` | Deep dive on one post URL: fetch post and comments, produce detailed pain evidence and Kagan action plan, append to local report |

## Trust Model

**Local-first.** The scan runs entirely in-session. Results are written to `.reposition/scout-report-YYYY-MM-DD.md` and `.reposition/scout-report-YYYY-MM-DD.json` in your working directory. No data leaves your machine until you explicitly say yes to publishing.

**Explicit publish only.** Before any upload, the plugin explains exactly what will be sent (the JSON file, nothing else), and waits for an explicit "yes". The publish step uses a single POST to `https://reposition.dev/scout/api/publish`. The plugin never sends data anywhere else.

**What the hosted report shows.** The public report page displays your niche grade, summary score, Kagan pass rate, and the top 3 opportunity cards. The full ranked list and CSV are gated behind an email form. Your local `.json` file always contains everything.

## Part of the REPOSITION Ecosystem

| Plugin | Purpose | Distribution |
|--------|---------|-------------|
| reposition-assess | Measure AI readiness | Free |
| reposition-transform | Close the gaps | Paid (consulting) |
| **reposition-scout** | Find validated business pain | Free |

## License

Proprietary. Part of the REPOSITION Framework by Merryl DMello.
