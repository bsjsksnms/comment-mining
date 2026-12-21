---
name: comment-mining
description: Turn audience comments into clustered questions, pain points, and content ideas. Use when validating content ideas, building a question bank, or learning the audience's own language.
---

# Comment Mining

## Collect

- Use only authorized sources: own account exports, official APIs, or platform-provided downloads. Never use someone else's login or scrape against platform terms.
- Keep light metadata per comment: source post, date, like count.

## Clean

- Remove spam, exact duplicates, and empty reactions.
- Keep questions, complaints, personal stories, corrections, and disagreements. Those carry the signal.

## Cluster

Group what remains into:

- Repeated questions (candidates for a question bank)
- Pain points and frustrations
- Desired outcomes ("I just want to...")
- Objections and misconceptions
- Language patterns: exact phrases the audience repeats

## Rank

- Score clusters by frequency first, then intensity (likes, replies, emotional charge).
- Note which posts each cluster came from; a theme tied to one viral post may not generalize.

## Report

Deliver:

1. Top clusters with counts and two or three short representative quotes each.
2. A question bank of verbatim audience questions, deduplicated.
3. Content ideas mapped to clusters, titled in the audience's own words where possible.
4. Caveats: sample size, date range, and any obvious bias in who comments.

Never publish private details about commenters. Keep any API keys in a secret store, out of files and prompts.
