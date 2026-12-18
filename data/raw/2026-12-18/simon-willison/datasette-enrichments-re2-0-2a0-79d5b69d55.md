---
title: "datasette-enrichments-re2 0.2a0"
url: "https://simonwillison.net/2026/Dec/17/datasette-enrichments-re2/"
source_url: "https://simonwillison.net/2026/Dec/17/datasette-enrichments-re2/"
canonical_url: "https://simonwillison.net/2026/Dec/17/datasette-enrichments-re2/"
source: "Simon Willison"
source_type: "developer"
published_at: "2026-12-17T01:02:01+00:00"
fetched_at: "2026-12-18T01:58:05+00:00"
content_type: "markdown"
is_list_page: false
---

Release:
datasette-enrichments-re2 0.2a0
Enrichment plugin for running regular expression transformations against data stored in SQLite, using Google's
re2
library.
This version adds hints for Datasette Agent (see
recent video
), a preview of the expected edits, and uses my new
re2-pyodide
library when running in Pyodide/WebAssembly, which means I can link to this demo of the plugin
running in Datasette Lite
.
Tags:
regular-expressions
,
enrichments
,
pyodide
,
datasette
,
datasette-lite
