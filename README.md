# REPOSITION Plugins

Free [Claude Code](https://claude.com/claude-code) plugins from **REPOSITION** — the AI operating-model practice by Merryl DMello.

## Install

Add the marketplace once, then install any plugin:

```bash
claude plugin marketplace add rolan86/reposition-plugins
claude plugin install reposition-scout
```

## Plugins

| Plugin | What it does |
|--------|--------------|
| **reposition-scout** | Demand-signal scanner. Scan Reddit for validated business pain, score each opportunity A–F against the WayToMillion rubric + Noah Kagan's validation framework, and publish a shareable, graded report to reposition.dev/scout. |
| **reposition-assess** | AI readiness assessment. Scan your project and measure AI integration across PM, Architecture, Design, and Development. |
| **reposition-onboard** | Onboarding accelerator. Learn any codebase and ship your first contribution on day 1. |
| **reposition-equip** | Deliver a complete AI-assisted development toolkit configured for your stack. |

## reposition-scout in 30 seconds

```bash
claude plugin install reposition-scout
# then, in any project:
/reposition-scout
```

It asks for a niche and subreddits, fetches top posts, scores opportunities **in-session** (nothing leaves your machine), and writes a local report to `.reposition/`. Publishing to reposition.dev/scout is a separate, explicit step you confirm — the hosted report shows the top 3 free, with the full ranked list behind an email gate.

## Trust model

Local-first. Scans run entirely in-session; results are written to `.reposition/scout-report-*.{md,json}` in your working directory. No data leaves your machine until you explicitly say yes to publishing, and the only upload is a single POST to `https://reposition.dev/scout/api/publish`.

## Notes

These plugins are the public distribution of REPOSITION's free developer-track tools. The paid **reposition-transform** engine is not part of this marketplace.

## License

Proprietary. Part of the REPOSITION Framework by Merryl DMello. Free to install and use.
