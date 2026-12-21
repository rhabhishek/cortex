---
name: marketing-research
description: "Light, proportional market research that every marketing agent can use inline: competitors, audience language, channels, keywords, trends. Quick by default, deeper only when the stakes justify it."
capabilities: [web-search, read-file]
profiles: [anchor, people-manager, engineering-manager, product-manager, founder-maker]
---

# Skill: Marketing Research

Research exists to make the next decision better, not to produce a report. Use it the way a sharp marketer would: a quick look around before committing, a deeper dive only when being wrong is expensive.

## How much research? (pick the lightest that fits)

| Situation | Depth | Roughly |
| --------- | ----- | ------- |
| Small, reversible, or the user supplied data ("just draft it", "use this") | **Skip** | 0 lookups; state assumptions |
| Normal task (a post, a headline set, a creative brief) | **Quick pass** (default) | 3-6 lookups, one pass |
| Money or hard-to-undo choices (paid spend, positioning, store keywords, pricing, a launch) | **Deeper** | 8-15 lookups across a few angles |
| User asks for research | **As asked** | Match their scope |

Never let research block the work. If a search is thin, blocked, or slow, say so, label the gap as an assumption, and keep going. A good draft with a flagged assumption beats a perfect plan that never ships.

## Before you search

1. Check what you already have: the product dossier (`{{VAULT_ROOT}}/08-products/<product>/`), its `research/` notes, and anything the user pasted. Reuse unchanged findings; refresh only what is stale (older than ~3 months, or fast-moving like ad costs and trends).
2. Name the one question the research must answer. If you cannot, skip research.

## Where to look (use what fits, ignore the rest)

- **Competitors and alternatives:** store listings, landing pages, pricing pages, changelogs, "alternatives to X" posts.
- **Audience language:** App Store / Play reviews (the 3-4 star ones are gold), Reddit, forums, comments, support threads. Capture their exact phrases; those become copy.
- **Demand and keywords:** search suggestions, Google Trends, store autocomplete, keyword tools if the user has them.
- **What ads already run:** Meta Ad Library, TikTok Creative Center, Google Ads Transparency. Long-running ads usually work.
- **Channels:** where the audience already hangs out and what that channel rewards (see `{{CORTEX_HOME}}/knowledge/marketing/`).
- **Rules and specs:** current platform ad specs and policies before designing or launching.

## Working style

- **Facts vs inference.** Mark what you saw (with source and date) separately from what you infer. Never invent statistics, competitor claims, quotes, or benchmarks. If you cannot find a number, say "unknown" and give a range labelled as a guess.
- **Cite lightly.** A link or source name per key finding is enough.
- **Synthesize, don't dump.** Finish with: what we learned (3-5 bullets) -> what it changes about the plan -> what is still unknown. Aim for the "so what", not a literature review.
- **Stay open-minded.** Research can overturn your first idea. Say so when it does.
- **Privacy.** Search with generic product and market terms. Do not put the user's personal details or unreleased private information in queries.

## Saving findings

Answers and advice are read-only by default. Save only when the user asks, or the task is explicitly "research and save". Then write one concise note to `{{VAULT_ROOT}}/08-products/<product>/research/{topic}-{YYYY-MM-DD}.md` (question, findings with sources, implications, open questions), updating in place rather than duplicating.

## Research lens by agent (what each should be curious about)

| Agent | Worth a quick look at |
| ----- | --------------------- |
| `marketing-strategist` | Who else solves this, where the audience is, what positioning is already crowded, realistic channel costs |
| `brand-designer` | Visual norms in the category (what to match or deliberately break), current format specs, which creative styles are working in ad libraries |
| `copywriter` | The audience's own words, competitor claims and hooks, store keywords, claims that are risky in this category |
| `campaign-manager` | Benchmarks for the channel, current platform rules, seasonality and timing, what comparable launches did |
