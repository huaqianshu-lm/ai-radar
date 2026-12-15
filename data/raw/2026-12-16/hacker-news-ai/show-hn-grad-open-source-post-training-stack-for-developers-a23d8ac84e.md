---
title: "Show HN: Grad – open-source post-training stack for developers"
url: "https://github.com/gradiated/grad"
source_url: "https://news.ycombinator.com/item?id=50893397"
canonical_url: "https://github.com/gradiated/grad"
source: "Hacker News AI"
source_type: "discovery"
published_at: "2026-12-14T17:25:06+00:00"
fetched_at: "2026-12-15T16:25:35+00:00"
content_type: "markdown"
is_list_page: false
---

HN story: https://news.ycombinator.com/item?id=50893397
Original URL: https://github.com/gradiated/grad
Author: james_impliu
Score: 214

for the last six months we've been training small open-weight models on anonymized llm traces from production environments, and they've been beating astra and fable on most narrowly scoped tasks we worked with.
we'd already been reviewing traces every week for the last 2 years to improve ai features that we built, but it felt odd that the models we were using in production weren't learning from that experience and the whole process of training them felt awkward.
we had the data we needed to train a model, but when we actually tried to do it there were tons of papers we needed to read to get up to speed on post-training and a lot of the papers had great training results, but they just didn't work at all on real production data.
personally, it also didn't feel great that <large model provider> had all our traces, given they like to ship entire vertical products to replace their customers. we also wanted to reduce how much data is getting sent to frontier labs.
so we started building something to make that loop easier and our repo, Grad, is what came out of that. the idea is to make it as easy as possible for developers to train your own small models on production traces by using pre-configured training recipes that are tested on production data for things like model routers or custom decision models.
we were heavy users of decision models and started using them in production, but found untrained decision models didn't perform better than random on some of our evals, because it's hard to decide a task's difficulty level without product specific context.
at first we were surprised by how well 500M–4B models did against frontier models on narrow tasks, but it makes sense: a model trained on thousands of previous production traces learns from experience, so it can do better with a lot less general intelligence.
this repo will let you post train your own models based on pre-existing imported trace data. it hasn't got anything around data cleaning and evals yet (tell us if you need these, we're curious!), but we felt it was already useful enough we should share here. there are plenty of rough edges, but it's fully open-source and self-hostable if you want to try it on your own traces.
