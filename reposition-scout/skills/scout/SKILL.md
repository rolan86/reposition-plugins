---
name: scout
description: "Guided Reddit scan: ask for niche and subreddits, fetch top posts via WebFetch, score opportunities in-session, write local report, offer to publish"
---

# REPOSITION Scout

You are running the REPOSITION Scout scan. Follow each stage in order. Do not skip stages.

---

## Stage 1: Niche and Subreddits

Ask the user for their niche and optional subreddits. Suggest sensible defaults based on common niche keywords.

"What niche do you want to scan for business pain? Give me a short label (e.g. 'freelance designers', 'indie SaaS founders', 'e-commerce operators').

If you know which subreddits to scan, list them now. Otherwise I'll suggest defaults based on your niche."

**Default subreddit suggestions by niche keyword (suggest the matching set):**

| Niche keyword | Suggested subreddits |
|---------------|---------------------|
| SaaS / indie / founder | SaaS, EntrepreneurRideAlong, indiehackers, startups |
| freelance / agency | freelance, freelanceuk, web_design, graphic_design |
| e-commerce / Shopify | ecommerce, shopify, AmazonFBA, Etsy |
| marketing / growth | marketing, PPC, SEO, digital_marketing |
| developer / devops | devops, sysadmin, webdev, learnprogramming |
| small business / local | smallbusiness, Entrepreneur, startups |
| finance / accounting | personalfinance, Accounting, smallbusiness |
| HR / recruiting | recruiting, humanresources, jobs |
| healthcare / medtech | healthIT, medicine, nursing |
| legal / compliance | legaladvice, law, Compliance |

Collect:
- `niche`: string label for the report
- `subreddits`: list of subreddit names (without r/ prefix)
- `time_filter`: "week" by default; ask only if the user has a preference ("day", "week", "month", "year", "all" are valid)

Also confirm: how many posts per subreddit to fetch? Default is 25. Maximum is 25 (Reddit public JSON limit per request).

---

## Stage 2: Fetch Posts

For each subreddit, fetch top posts using this URL pattern:

```
https://www.reddit.com/r/{subreddit}/top.json?t={time_filter}&limit=25&raw_json=1
```

**Primary method: WebFetch**

Use WebFetch with the URL above. Parse the response as JSON. The posts are at:
`data.children[].data`

Extract these fields from each post:
- `id`: post ID
- `title`: post title
- `selftext`: post body (use first 500 characters only)
- `url`: post permalink as `https://www.reddit.com{data.permalink}` (always use www.reddit.com)
- `ups`: upvotes (map to `upvotes`)
- `num_comments`: comment count (map to `comments`)
- `subreddit`: subreddit name

**Fallback: Bash curl**

If WebFetch fails or returns an error, use:

```bash
curl -s -A "reposition-scout/1.0" \
  "https://www.reddit.com/r/{subreddit}/top.json?t={time_filter}&limit=25&raw_json=1"
```

Parse the same JSON structure from the output.

**On 429 or 403:** Print a clear message: "Reddit rate-limited this request (r/{subreddit}). Skipping this subreddit and continuing with others." Do not retry in a loop.

Track total posts collected as `posts_scanned`.

---

## Stage 3: Analyse In-Session

Apply the scoring rubric from `scoring-rubric.md` to each post. Do this in-session -- do not call any subprocess or external tool to run the analysis.

For each post, determine:

1. **Has opportunity?** Does the post describe a real business pain (frustration, "I wish there was...", asking for help with a workflow, spending money on something that does not work)? If not, skip the post (do not include it in opportunities).

2. **Per-opportunity score (0-100):** Apply the weighted formula from scoring-rubric.md:
   - Pain severity: 30%
   - Commercial viability: 25%
   - Specificity: 20%
   - Engagement: 15%
   - Solvability: 10%

3. **pain:** One or two sentences describing the exact pain.

4. **audience:** Who has this pain (role, community size, context).

5. **solution_hint:** One sentence describing the shape of a solution.

6. **Kagan checks:** Apply all four checks from scoring-rubric.md:
   - `pain_real`: Is the pain real and recurring?
   - `reachable`: Can you reach these customers?
   - `presell`: Is there a pre-sell signal?
   - `simple_mvp`: Can a solo founder ship an MVP quickly?

7. **passed:** Count the true checks. `passed = sum([pain_real, reachable, presell, simple_mvp])`. HARD RULE: this must equal the exact count of true boolean values. Never round or estimate.

Filter to opportunities only (has_opportunity = true, score > 0). Sort by score descending. Assign rank 1 to the highest score. Cap at 30 opportunities.

---

## Stage 4: Compute Summary

Compute the niche summary using the formula from scoring-rubric.md:

```
kagan_pass_rate = round(validated_count / total_opportunities, 3)
  where validated_count = count of opportunities with passed >= 3

top_5_scores = top 5 scores sorted descending
mean_top_5   = sum(top_5_scores) / len(top_5_scores)
niche_score  = round(0.7 * mean_top_5 + 0.3 * kagan_pass_rate * 100)
```

Apply grade bands:
- score >= 80: grade = "A"
- score >= 65: grade = "B"
- score >= 50: grade = "C"
- score >= 35: grade = "D"
- score < 35:  grade = "F"

Write the `one_liner`: one sentence summarising the niche opportunity based on the top findings.

---

## Stage 5: Write Local Report

Create the `.reposition/` directory if it does not exist:

```bash
mkdir -p .reposition
```

Write both files using the formats in `report-format.md`:

1. `.reposition/scout-report-YYYY-MM-DD.json` -- schema-conformant JSON (schema defined in report-format.md)
2. `.reposition/scout-report-YYYY-MM-DD.md` -- human-readable markdown

Use today's date (UTC) for the filename.

Set `generated_at` to the current UTC timestamp in ISO 8601 format.

After writing both files, confirm to the user:

"Local report written to .reposition/scout-report-YYYY-MM-DD.json and .md"

---

## Stage 6: Terminal Summary

Show the grade and top 3 opportunities in the terminal:

```
Scout complete -- [niche]
Grade: [grade] ([score]/100) | Kagan pass rate: [kagan_pass_rate * 100]%
[one_liner]

Top 3 opportunities:
  1. [title] -- [score]/100 (r/[subreddit], [upvotes] upvotes)
     [pain -- truncated to 100 chars if needed]
  2. [title] -- [score]/100 (r/[subreddit], [upvotes] upvotes)
     [pain]
  3. [title] -- [score]/100 (r/[subreddit], [upvotes] upvotes)
     [pain]
```

---

## Stage 7: Offer to Publish

Offer publishing with a full explanation of what will happen. This step requires explicit user consent.

Present this message verbatim (no paraphrasing):

"Want to publish this report to reposition.dev/scout?

Here is exactly what happens if you say yes:
- The JSON file at .reposition/scout-report-YYYY-MM-DD.json is uploaded to https://reposition.dev/scout/api/publish as a POST request.
- Nothing else is sent: no personal data, no browsing history, no project files.
- The hosted page will show your niche grade, summary score, Kagan pass rate, and top 3 opportunities. The full ranked list requires an email to unlock.
- The local report is complete whether or not you publish. Publishing is optional.

Type 'yes' to publish, or anything else to skip."

**HARD RULE: Never publish without an explicit 'yes'.** If the user says anything other than "yes" (case-insensitive), do not upload anything. Acknowledge and stop.

If the user says yes, run:

```bash
curl -s -X POST https://reposition.dev/scout/api/publish \
  -H 'Content-Type: application/json' \
  --data @.reposition/scout-report-YYYY-MM-DD.json
```

Parse the response. If it contains a `url` field, print:

"Published. Your report is live at: [url]"

If the request fails or the response does not contain a url, print the raw response and say:
"Publish failed. Your local report is still at .reposition/scout-report-YYYY-MM-DD.json."

**The local report is always complete.** Publishing is never required.
