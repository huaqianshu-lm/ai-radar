---
title: "sqlite-utils 4.4"
url: "https://simonwillison.net/2026/Dec/14/sqlite-utils/"
source_url: "https://simonwillison.net/2026/Dec/14/sqlite-utils/"
canonical_url: "https://simonwillison.net/2026/Dec/14/sqlite-utils/"
source: "Simon Willison"
source_type: "developer"
published_at: "2026-12-14T22:41:58+00:00"
fetched_at: "2026-12-16T10:05:57+00:00"
content_type: "markdown"
is_list_page: false
---

Release:
sqlite-utils 4.4
table.transform()
and
table.extract()
now accept a
before_swap=
callback. You can use this to
inspect or modify the replacement table
after the rows have been copied but before it takes the place of the original. (
#1064
)
That feature was suggested by GPT-6.3 Astra to help resolve an edge case in the implementation of
column extraction for Datasette
.
Tags:
sqlite-utils
,
annotated-release-notes
