---
name: dive
description: "Deep dive on a single Reddit post URL: fetch post and comments, extract pain evidence with direct quotes and upvotes, produce a Kagan action plan, append to today's local scout report"
---

# REPOSITION Scout Deep Dive

You are running a deep dive on a single Reddit post. Follow each stage in order.

---

## Stage 1: Get Post URL

Ask the user for the Reddit post URL if not already provided:

"Paste the Reddit post URL you want to deep dive."

Accept any of these URL shapes and normalise to the base post URL:
- `https://www.reddit.com/r/{sub}/comments/{id}/{slug}/`
- `https://old.reddit.com/r/{sub}/comments/{id}/{slug}/`
- `https://reddit.com/r/{sub}/comments/{id}/{slug}/`

---

## Stage 2: Fetch Post and Comments

Construct the comments JSON URL by appending `.json?raw_json=1` to the post URL:

```
{post_url}.json?raw_json=1
```

**Primary method: WebFetch**

Fetch the URL above. The response is a two-element array:
- `[0]`: post data at `[0].data.children[0].data`
- `[1]`: top-level comments at `[1].data.children[].data`

Extract from the post:
- `title`
- `selftext` (full body)
- `subreddit`
- `ups` (upvotes)
- `url` (permalink, normalise to https://www.reddit.com/...)
- `num_comments`

Extract from comments (top-level only, up to 20):
- `body`: comment text
- `ups`: comment upvotes
- `author`: commenter username

**Fallback: Bash curl**

If WebFetch fails:

```bash
curl -s -A "reposition-scout/1.0" "{post_url}.json?raw_json=1"
```

Parse the same structure from stdout.

---

## Stage 3: Deep Analysis

Analyse the post and its comments in-session. Produce these sections:

### Pain Evidence

List up to 5 direct quotes that best illustrate the pain. For each quote:
- The exact text (do not paraphrase)
- The upvote count of the post or comment containing it
- Whether it is from the post body or a comment

Format:
```
1. "[exact quote]" -- [upvotes] upvotes ([post body / comment by u/username])
2. ...
```

Select quotes that show: frequency ("every week", "constantly"), cost ("I pay $X for", "hours wasted"), failure of existing tools ("tried X, Y, Z, none work"), or buying intent ("would pay for", "need a tool that").

### Audience Definition

Who has this pain? Based on the post and comments:
- Role or job title (if stated or implied)
- Industry or context
- Approximate community size (subreddit subscriber count is a proxy; note it)
- Where else they might congregate online

### Kagan Deep Check

Apply all four Kagan checks with evidence from the thread:

**pain_real:** [pass/fail]
Evidence: [direct reference to post or comment text that supports the verdict]

**reachable:** [pass/fail]
Evidence: [how you would reach this audience, or why you cannot]

**presell:** [pass/fail]
Evidence: [specific quote or signal that shows buying intent, or absence of it]

**simple_mvp:** [pass/fail]
Evidence: [what the simplest possible MVP looks like and why it is or is not achievable quickly]

**passed:** [count of true checks] of 4

**Kagan-validated:** [yes if passed >= 3, no otherwise]

### Kagan Action Plan

Concrete next steps for a solo founder to validate this opportunity:

1. **Today:** [one action that takes < 2 hours, e.g. post in the subreddit asking a specific question]
2. **This week:** [one action that takes < 1 day, e.g. reach out to 5 commenters directly]
3. **Pre-sell test:** [one action that tests willingness to pay before building, e.g. set up a Lemon Squeezy page and share the link]
4. **MVP scope:** [what the smallest possible version looks like]
5. **Kill condition:** [what result in step 1-3 would tell you to stop pursuing this]

---

## Stage 4: Append to Local Report

Find today's scout report:

```bash
ls .reposition/scout-report-$(date +%Y-%m-%d).md 2>/dev/null
```

If it exists, append a "Deep Dive" section at the end of the markdown file:

```
---

## Deep Dive: [post title]

**URL:** [post url]
**Subreddit:** r/[subreddit]
**Upvotes:** [upvotes] | **Comments:** [num_comments]
**Scanned at:** [current timestamp]

### Pain Evidence

[numbered list of quotes with upvotes]

### Audience

[audience definition]

### Kagan Deep Check

[four checks with evidence]

**Passed:** [passed]/4 -- [Kagan-validated: yes/no]

### Kagan Action Plan

[numbered action steps]
```

If today's report does not exist (the scan was not run yet today), create a minimal
report file first:

```
# REPOSITION Scout Deep Dive
**Date:** [today]
**Note:** This deep dive was run without a prior /reposition-scout scan today.
```

Then append the Deep Dive section.

---

## Stage 5: Terminal Summary

Print a compact summary:

```
Deep dive complete: [post title]
Kagan: pain_real=[bool] reachable=[bool] presell=[bool] simple_mvp=[bool] -- [passed]/4
[Kagan-validated or Not Kagan-validated]

Top quote: "[best quote]" ([upvotes] upvotes)

Action plan appended to .reposition/scout-report-YYYY-MM-DD.md
```
