---
title: "Tattle HN: Opus 5.5 is aggressivly checking licenses"
url: "https://news.ycombinator.com/item?id=51139671"
source_url: "https://news.ycombinator.com/item?id=51139671"
canonical_url: "https://news.ycombinator.com/item?id=51139671"
source: "Hacker News AI"
source_type: "discovery"
published_at: "2026-12-31T22:33:02+00:00"
fetched_at: "2027-01-01T03:33:54+00:00"
content_type: "markdown"
is_list_page: false
---

HN story: https://news.ycombinator.com/item?id=51139671
Author: matt3210
Score: 332

Suddenly Opus 5.5 is aggressively checking licenses and refuses to violate any licenses. For example it refuses to touch minimax h3 since its license states its not allowed in the USA.
I removed any potential steering that might be causing this but it still happens and code and steering (AGENTS.md / CLAUDE.md) is being written that causes other agents to enforce this.
I didn't ask for these updates to steering or code but it aggressively makes them. I use Kiro and I have it set to opus-5.5 NOT opus-5.6
Pretty much untrustable now... Maybe I'll switch to codex.
