---
title: "datasette-unsafe-root-for-all 0.1a0"
url: "https://simonwillison.net/2026/Dec/18/datasette-unsafe-root-for-all/"
source_url: "https://simonwillison.net/2026/Dec/18/datasette-unsafe-root-for-all/"
canonical_url: "https://simonwillison.net/2026/Dec/18/datasette-unsafe-root-for-all/"
source: "Simon Willison"
source_type: "developer"
published_at: "2026-12-18T15:33:37+00:00"
fetched_at: "2026-12-20T01:43:09+00:00"
content_type: "markdown"
is_list_page: false
---

Release:
datasette-unsafe-root-for-all 0.1a0
A really simple Datasette plugin - here's the full implementation:
from
datasette
import
hookimpl
@
hookimpl
def
actor_from_request
():
return
{
"id"
:
"root"
}
I found myself wanting this for my local development servers - running this to get a root session for all requests is useful for testing new plugins:
uvx --with datasette-unsafe-root-for-all datasette
Tags:
datasette
,
uv
