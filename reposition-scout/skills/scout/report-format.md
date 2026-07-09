---
description: "Output format for REPOSITION Scout reports: JSON schema (field-for-field) and markdown structure"
---

# REPOSITION Scout Report Format

This file defines the exact shape of both output files the scout skill produces:
- `.reposition/scout-report-YYYY-MM-DD.json` (machine-readable, publishable)
- `.reposition/scout-report-YYYY-MM-DD.md` (human-readable)

---

## JSON Schema

The JSON file must conform field-for-field to the canonical schema in
WayToMillion/scanner/report_schema.py. Every field listed below is required.
Extra fields are rejected by the server on publish.

```json
{
  "schema_version": 1,
  "generated_at": "2026-07-08T14:30:00Z",
  "niche": "solo founders / indie hackers",
  "subreddits": ["SaaS", "EntrepreneurRideAlong", "indiehackers"],
  "time_filter": "week",
  "posts_scanned": 25,
  "summary": {
    "grade": "B",
    "score": 71,
    "one_liner": "Recurring workflow pain among indie founders with clear pre-sell signals",
    "kagan_pass_rate": 0.667
  },
  "opportunities": [
    {
      "rank": 1,
      "title": "Why is there no tool that automates X?",
      "url": "https://www.reddit.com/r/SaaS/comments/abc123/why_is_there_no_tool/",
      "subreddit": "SaaS",
      "upvotes": 312,
      "comments": 47,
      "score": 78,
      "pain": "Founders spend 3+ hours/week manually exporting data between two tools that have no native integration",
      "audience": "Solo SaaS founders running tools on Stripe + Notion with < 5 employees",
      "solution_hint": "Lightweight automation layer that syncs Stripe events to Notion databases on a schedule",
      "kagan": {
        "pain_real": true,
        "reachable": true,
        "presell": false,
        "simple_mvp": true,
        "passed": 3
      }
    }
  ]
}
```

### Field-by-field rules

**Top-level fields:**

| Field | Type | Rule |
|-------|------|------|
| `schema_version` | int | Always 1 |
| `generated_at` | str | ISO 8601 UTC timestamp, e.g. "2026-07-08T14:30:00Z" |
| `niche` | str | Human-readable niche label provided by the user |
| `subreddits` | list[str] | Non-empty list, max 25 entries, subreddit names without r/ prefix |
| `time_filter` | str | One of: "hour", "day", "week", "month", "year", "all" |
| `posts_scanned` | int | Total posts fetched across all subreddits |
| `summary` | dict | See below |
| `opportunities` | list[dict] | Max 30 entries, see below |

**summary fields:**

| Field | Type | Rule |
|-------|------|------|
| `grade` | str | One of: "A", "B", "C", "D", "F" |
| `score` | int | 0-100, computed per the grade formula in scoring-rubric.md |
| `one_liner` | str | One sentence summary, or "" |
| `kagan_pass_rate` | float | 0.0-1.0, rounded to 3 decimal places |

**opportunity fields (each entry):**

| Field | Type | Rule |
|-------|------|------|
| `rank` | int | 1-based, ordered by score descending |
| `title` | str | Reddit post title |
| `url` | str | Must start with https://reddit.com/, https://www.reddit.com/, or https://old.reddit.com/ |
| `subreddit` | str | Subreddit name (without r/ prefix) |
| `upvotes` | int | Upvote count from the post |
| `comments` | int | Comment count from the post |
| `score` | int | 0-100, computed per the per-opportunity formula in scoring-rubric.md |
| `pain` | str | One or two sentences describing the exact pain |
| `audience` | str | Who has this pain (role, community, context) |
| `solution_hint` | str | One sentence describing the shape of a solution |
| `kagan` | dict | See below |

**kagan fields (inside each opportunity):**

| Field | Type | Rule |
|-------|------|------|
| `pain_real` | bool | Did the pain_real check pass? |
| `reachable` | bool | Did the reachable check pass? |
| `presell` | bool | Did the presell check pass? |
| `simple_mvp` | bool | Did the simple_mvp check pass? |
| `passed` | int | Exact count of true checks: sum([pain_real, reachable, presell, simple_mvp]) -- never anything else |

**HARD RULE on `passed`:** Count the four booleans. Do not compute it any other way.
The server validates that passed == count of true checks and will reject the report
if it does not match.

**URL rule:** All URLs must point to reddit.com. No other domains are permitted.

**Subreddit name rule:** Subreddit names in the JSON must have any leading `r/` stripped before inclusion. The name must match `^[A-Za-z0-9_]{1,50}$` exactly. Names with em dashes, emojis, spaces, or other special characters are rejected by the server with 422. Examples of invalid values: `r/SaaS` (leading r/), `side-hustle` (hyphen), `startups!` (exclamation mark).

**Opportunity cap:** Include only posts where has_opportunity = true and score > 0.
Maximum 30 entries. Rank by score descending; assign rank 1 to the highest score.

---

## Markdown Report Structure

Write `.reposition/scout-report-YYYY-MM-DD.md` with this structure:

```
# REPOSITION Scout Report
**Niche:** [niche]
**Date:** YYYY-MM-DD
**Subreddits:** r/[sub1], r/[sub2], ...
**Time filter:** [time_filter]
**Posts scanned:** [posts_scanned]

## Niche Grade: [grade] ([score]/100)
Kagan pass rate: [kagan_pass_rate * 100]% of opportunities validated

[one_liner]

---

## Top Opportunities

### 1. [title] ([score]/100)
- **Subreddit:** r/[subreddit]
- **Upvotes:** [upvotes] | **Comments:** [comments]
- **URL:** [url]
- **Pain:** [pain]
- **Audience:** [audience]
- **Solution hint:** [solution_hint]
- **Kagan:** pain_real=[pain_real], reachable=[reachable], presell=[presell],
  simple_mvp=[simple_mvp] -- passed [passed]/4

[repeat for each opportunity, ordered by rank]

---

## How to Use This Report

- Run /reposition-scout-dive [url] on any opportunity for a full deep dive with
  quotes, upvotes, and a concrete Kagan action plan.
- Publish to reposition.dev/scout to share a hosted version (optional, explicit step).
```

---

## Directory Creation

Before writing any file to .reposition/:

```
Bash: mkdir -p .reposition
```

This is safe to run even if the directory already exists.

---

## File Naming

Use the date portion of `generated_at` for the filename:
- JSON: `.reposition/scout-report-YYYY-MM-DD.json`
- Markdown: `.reposition/scout-report-YYYY-MM-DD.md`

If a file with today's date already exists, overwrite it (the dive skill appends
rather than overwrites; see dive/SKILL.md).
