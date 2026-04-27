---
name: ai-tool-compare
description: Fair, structured 1v1 comparison between two AI tools. Pricing, features, real-world performance, switching cost, who-it's-for. Use when publishing a comparison post, evaluating tools internally before committing to a vendor, or auditing an existing comparison for hidden bias. Triggers on "compare X vs Y", "X vs Y comparison", "which is better X or Y", "should I use X or Y", "review of X and Y".
license: MIT
author: Solid State (Visionaire Labs)
version: 0.1.0
homepage: https://solidstate.cc/skills/ai-tool-compare
---

# AI Tool Compare

A head-to-head comparison skill that produces output you can publish or ship to a decision-maker without having to clean it first. Every claim is sourced; vendor marketing copy is quoted, not laundered into fact.

## When to use this skill

Trigger when the user asks any of:

- "Compare [Tool A] vs [Tool B]"
- "Which is better, [A] or [B]?"
- "Should I switch from [A] to [B]?"
- "Write a comparison post on [A] vs [B]"
- "Help me pick between [A] and [B]"

Do NOT use this skill for: ranking 3+ tools (that's a different format — Best-Of), comparing two products in non-AI categories (use a generic comparison template), or writing a takedown of a single tool.

## Inputs

Required:

- `tool_a` — name and homepage URL
- `tool_b` — name and homepage URL

Optional:

- `audience` — who's reading this ("solo founder", "enterprise IT", "marketer", "developer"). Default: "founder/operator".
- `priority` — what matters most ("price", "feature_depth", "ecosystem", "reliability", "support"). Default: balanced.
- `format` — `post` (long-form), `decision_memo` (internal memo), or `both`. Default: `both`.
- `length` — `short` (800w), `standard` (1500w), `deep` (3000w+). Default: `standard`.

## Outputs

Up to three artifacts:

1. `comparison.md` — the long-form post (only if `format` includes `post`)
2. `decision_memo.md` — short internal memo (only if `format` includes `decision_memo`)
3. `tradeoff_matrix.csv` — feature-by-feature comparison with sources

Both written outputs include:

- A one-paragraph TL;DR with the recommendation
- A "who should pick which" decision tree
- A pricing comparison with tax-inclusive total cost over 12 months for the smallest paid plan
- A switching cost estimate (data export, retraining, integration rework)
- A "what could change this recommendation" section

## Methodology

**Source hierarchy:**

1. Vendor's own documentation, pricing page, and changelog
2. Independent benchmark (named, dated)
3. Third-party reviews from publications with editorial standards (TechRadar, The Verge tech reviews, etc.) — quoted with attribution
4. Reddit / HN threads — only as anecdotal signal, never as fact

**Claim grading:**

Every comparative claim in the output is one of:

- **observed** — sourced from vendor docs or a primary measurement
- **inferred** — derived from observed facts, with the reasoning chain visible
- **opinion** — labeled as "in our view"

**Forbidden:**

- Quoting vendor marketing copy as if it were fact
- "Best for..." claims without showing the criteria
- Star ratings or numeric scores not tied to a published rubric
- Affiliate-driven ordering (the rank reflects analysis, not commission)
- Hidden ties (if either tool is owned by Visionaire / Calibre / a Solid State partner, disclose at the top)

## Files in this skill

- `SKILL.md` — this file
- `scripts/run.py` — runner that orchestrates fetching docs, building the matrix, and rendering markdown
- `references/structure.md` — the canonical post structure (sections in order)
- `references/voice.md` — voice rules (inherits from Solid State's anti-AI-writing-style profile)
- `references/decision-tree-patterns.md` — common decision-tree shapes with examples
- `templates/comparison.md.j2` — Jinja2 template for the long-form post
- `templates/decision-memo.md.j2` — Jinja2 template for the internal memo

## Example

```
> ai-tool-compare --tool_a "Cursor" --tool_b "Windsurf" --audience "developer" --priority "feature_depth" --format both

→ comparison.md (1,540 words, 14 inline sources)
→ decision_memo.md (380 words, top-line recommendation + caveats)
→ tradeoff_matrix.csv (28 rows × 4 columns)
  TL;DR: Cursor for developers who want maximal control over the agent loop
         and can absorb a steeper config burden. Windsurf for teams who want
         a more opinionated default and faster onboarding.
```

## Limitations

- Pricing changes monthly. Output captures the date so readers know when it's stale.
- Vendor doc quality varies. If a vendor publishes thin docs, the comparison says so rather than guessing.
- This skill compares tools, not roadmaps. Forward-looking claims are out of scope.
