# Comment Mining

Skill untuk menggali komentar audiens menjadi ide konten dan bank pertanyaan.

Your audience already told you what they want. It is sitting in the comments under your posts and your competitors' posts: repeated questions, frustrations, the exact words people use, and the topics nobody has answered well yet. This skill turns a pile of comments into a short, usable brief instead of a vibe.

## The problem

- Content ideas get guessed in a vacuum while real questions pile up unread.
- Reading hundreds of comments by hand does not scale, and skimming misses the patterns.
- The audience's own wording is gold for hooks and titles, but it gets paraphrased away.

## How to use

Give your agent this skill plus a set of posts whose comments you can access (your own exports, platform downloads, or an API you are authorized to use):

```text
Mine the comments on these posts. Group the repeated questions,
rank the pain points, and give me 10 content ideas in the
audience's own words.
```

The workflow:

1. **Collect.** Gather comments with basic metadata (post, date, likes). Only use sources you have permission to access.
2. **Clean.** Drop spam, duplicates, and one-word reactions. Keep questions, complaints, stories, and disagreements.
3. **Cluster.** Group by theme: repeated questions, pain points, desired outcomes, objections, and language patterns worth reusing.
4. **Rank.** Score clusters by frequency and intensity. A question asked forty times beats a clever one asked once.
5. **Brief.** Output a question bank, the top pain points with representative quotes, and content ideas mapped to each cluster.

## Example

```text
Input: 1,200 comments under 15 short videos about civil-service exams.
Output: top cluster "afraid of failing document verification" (214
mentions), 12 verbatim questions for a Q&A series, and 5 video ideas
titled with the audience's own phrasing.
```

## Limits and safety

- Only collect comments through routes you are authorized to use: your own account exports, official APIs, or data the platform gives you. Do not scrape against a platform's terms or use someone else's login.
- Treat commenters as people, not data points. Quote short excerpts for analysis; do not publish private details or target individuals.
- Comments skew toward the loudest voices. Use clusters as hypotheses, then validate with performance data.
- If you use a paid data API, keep its key in your own secret store and out of prompts, files, and repos.

## License

MIT. See [LICENSE](LICENSE).
