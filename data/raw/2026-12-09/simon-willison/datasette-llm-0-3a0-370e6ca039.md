---
title: "datasette-llm 0.3a0"
url: "https://simonwillison.net/2026/Dec/7/datasette-llm-2/"
source_url: "https://simonwillison.net/2026/Dec/7/datasette-llm-2/"
canonical_url: "https://simonwillison.net/2026/Dec/7/datasette-llm-2/"
source: "Simon Willison"
source_type: "developer"
published_at: "2026-12-07T07:03:41+00:00"
fetched_at: "2026-12-09T07:30:33+00:00"
content_type: "markdown"
is_list_page: false
---

Release:
datasette-llm 0.3a0
Users with the new
manage-llm-models
permission can choose the default model for each purpose, and which models are allowed or blocked, at
/-/llm
. Settings in
datasette.yaml
take priority. Changes are stored in Datasette's internal database, and the page shows a history of who changed what.
#14
Today's
advent calendar video
includes a demo of this feature
at 4m26s
. It looks like this:
Tags:
llm
,
datasette
