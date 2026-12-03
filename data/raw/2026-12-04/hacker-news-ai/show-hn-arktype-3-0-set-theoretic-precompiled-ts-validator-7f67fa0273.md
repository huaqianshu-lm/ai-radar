---
title: "Show HN: ArkType 3.0 – Set-theoretic precompiled TS validator"
url: "https://arktype.io/docs/blog/3.0"
source_url: "https://news.ycombinator.com/item?id=50749041"
canonical_url: "https://arktype.io/docs/blog/3.0"
source: "Hacker News AI"
source_type: "discovery"
published_at: "2026-12-03T17:15:40+00:00"
fetched_at: "2026-12-03T22:00:10+00:00"
content_type: "markdown"
is_list_page: false
---

HN story: https://news.ycombinator.com/item?id=50749041
Original URL: https://arktype.io/docs/blog/3.0
Author: ssalbdivad
Score: 27

ibrary author here!
since our last major release, agentic dev has drastically shifted the trade offs between a purely dynamic library import and an extra build step that can optimize bundle size and startup time.
arktype 3.0's headline feature is `@ark/aot`, which allows users to opt into a precompilation process that fully leverages the capabilities of our set-theoretic type system to output JS that is 15x faster to validate, 21x smaller and 63x quicker to start than Zod 4.
in our internal tests, agents have generally been successful in one shotting a migration, so testing it out on a branch is cheap!
would love to hear your thoughts and answer any questions.
