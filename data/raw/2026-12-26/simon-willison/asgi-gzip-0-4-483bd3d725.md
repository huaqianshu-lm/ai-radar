---
title: "asgi-gzip 0.4"
url: "https://simonwillison.net/2026/Dec/22/asgi-gzip/"
source_url: "https://simonwillison.net/2026/Dec/22/asgi-gzip/"
canonical_url: "https://simonwillison.net/2026/Dec/22/asgi-gzip/"
source: "Simon Willison"
source_type: "developer"
published_at: "2026-12-22T23:49:26+00:00"
fetched_at: "2026-12-26T02:47:25+00:00"
content_type: "markdown"
is_list_page: false
---

Release:
asgi-gzip 0.4
My
asgi-gzip
library imitates gzip compression support from Starlette using
a scraping technique
to alert me to changes in that library.
This release catches up to
Starlette's most recent implementation
, including running compression tasks for large responses in a thread (except for in Pyodide, since that platform doesn't support additional threads).
Tags:
starlette
,
gzip
,
asgi
,
pyodide
