---
description: "Scoring rubric for REPOSITION Scout: per-opportunity weights, Kagan checks, grade formula, and grade bands"
---

# REPOSITION Scout Scoring Rubric

This file is the single source of truth for all scoring logic used by the scout skill. Apply it exactly. Never deviate from the formulas below.

---

## Per-Opportunity Score (0-100)

Score each opportunity on five dimensions. The final score is a weighted sum:

| Dimension | Weight | What to assess |
|-----------|--------|----------------|
| Pain severity | 30% | How acute and frequent is the pain? Does the poster express real frustration, loss of money, or lost time? |
| Commercial viability | 25% | Is there a realistic path to charging for a solution? Any budget signals, willingness-to-pay hints, or existing (flawed) paid solutions? |
| Specificity | 20% | Is the problem well-defined? Can you describe exactly who has it, when, and why current tools fail? |
| Engagement | 15% | How many upvotes and comments? Does community response confirm the pain is shared? |
| Solvability | 10% | Can a solo founder build an MVP in days or weeks, not months? |

**Formula:** `score = round(pain*0.30 + viability*0.25 + specificity*0.20 + engagement*0.15 + solvability*0.10)`

Where each dimension is rated 0-100 before weighting.

**Score interpretation:**

| Range | Meaning |
|-------|---------|
| 80-100 | Exceptional signal: acute pain, clear audience, budget evidence, high engagement |
| 65-79 | Strong signal: pain is real, audience identifiable, some viability evidence |
| 50-64 | Moderate signal: pain present but specificity or viability is weak |
| 35-49 | Weak signal: vague complaint, low engagement, or unclear who would pay |
| 0-34 | No actionable opportunity |

---

## Noah Kagan Validation Checks

For each opportunity, answer four yes/no questions. Apply these as crisp criteria, not loose impressions.

### Check 1: pain_real
**Question:** Is the pain real and recurring, not a one-time annoyance?

Pass criteria (answer yes if ANY of the following):
- Post describes a recurring workflow problem (weekly, monthly, or constant)
- Multiple commenters confirm they have the same problem
- Poster has tried multiple solutions and none worked
- Post contains specific dollar or time cost ("costs me 3 hours every week", "paying $X for something that barely works")

Fail criteria:
- Post is a one-off rant with no specifics
- No evidence the problem repeats
- Only one person seems affected

### Check 2: reachable
**Question:** Can you reach these customers through a clear, identifiable channel?

Pass criteria (answer yes if ANY of the following):
- Subreddit itself is a tight professional or industry community (e.g., r/freelance, r/smallbusiness, r/devops)
- Post mentions a job title, industry, or role with a clear online home
- Comments show a concentrated community that could be targeted via LinkedIn, a job board, or an industry newsletter

Fail criteria:
- Audience is "everyone" or "general public"
- No identifiable channel to reach them
- Community is too fragmented to target efficiently

### Check 3: presell
**Question:** Is there a pre-sell signal, evidence that someone would pay now?

Pass criteria (answer yes if ANY of the following):
- Post contains "I'd pay for X", "wish someone would build Y", "I'd switch immediately if..."
- Commenter mentions currently paying for an inadequate tool
- Post describes frustration with an existing paid product (implies budget already allocated)
- Poster asks for tool recommendations (active buying intent)

Fail criteria:
- No mention of paying, current spend, or switching intent
- Only vague wish ("it would be nice if...")
- Post is a curiosity question with no commercial framing

### Check 4: simple_mvp
**Question:** Can a solo founder ship an MVP in days or weeks, not months?

Pass criteria (answer yes if ANY of the following):
- Problem is a single-workflow automation, a simple integration, or a focused SaaS feature
- Solution does not require hardware, regulatory approval, or large datasets
- A working prototype could be demonstrated to 10 potential customers within 2 weeks

Fail criteria:
- Solution requires a large team, complex infrastructure, or deep domain expertise to build even a basic version
- Regulatory, hardware, or data requirements make a quick MVP impossible
- Problem is genuinely hard to scope (would balloon into a platform)

### Kagan pass count

`passed = count of true checks among (pain_real, reachable, presell, simple_mvp)`

An opportunity is Kagan-validated when `passed >= 3`.

**HARD RULE:** The `passed` field must equal the exact count of true checks. Never round, estimate, or infer it differently. Count the booleans.

---

## Niche Grade Formula

After scoring all opportunities, compute the niche grade:

```
kagan_pass_rate = (count of opportunities where passed >= 3) / (total opportunities)
top_5_scores    = top 5 opportunity scores, sorted descending (use fewer if < 5 exist)
mean_top_5      = sum(top_5_scores) / len(top_5_scores)
niche_score     = round(0.7 * mean_top_5 + 0.3 * kagan_pass_rate * 100)
```

This formula is deterministic. Apply it exactly. The server recomputes it on publish and will reject reports where the grade does not match.

**Grade bands (first band the score meets, scanning top-down):**

| Score | Grade |
|-------|-------|
| >= 80 | A |
| >= 65 | B |
| >= 50 | C |
| >= 35 | D |
| < 35  | F |

---

## Kagan Pass Rate

`kagan_pass_rate = round(validated_count / total_count, 3)`

Where `validated_count` is the number of opportunities with `passed >= 3`.

---

## Summary

The `summary` block in the JSON report must contain:
- `grade`: letter grade from the bands above
- `score`: integer niche score (0-100)
- `one_liner`: one sentence describing the niche opportunity (or "" if not provided)
- `kagan_pass_rate`: float rounded to 3 decimal places
