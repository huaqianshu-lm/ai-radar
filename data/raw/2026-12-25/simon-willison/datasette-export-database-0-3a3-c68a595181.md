---
title: "datasette-export-database 0.3a3"
url: "https://simonwillison.net/2026/Dec/22/datasette-export-database/"
source_url: "https://simonwillison.net/2026/Dec/22/datasette-export-database/"
canonical_url: "https://simonwillison.net/2026/Dec/22/datasette-export-database/"
source: "Simon Willison"
source_type: "developer"
published_at: "2026-12-22T23:57:20+00:00"
fetched_at: "2026-12-25T02:54:57+00:00"
content_type: "markdown"
is_list_page: false
---

Release:
datasette-export-database 0.3a3
Fixed a bug where exporting a database with a malicious filename could trigger code execution.
#8
Spotted by Claude Opus 5.6 while I was integrating this plugin into another project.
