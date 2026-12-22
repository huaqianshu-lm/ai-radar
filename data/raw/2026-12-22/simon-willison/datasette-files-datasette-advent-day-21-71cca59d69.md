---
title: "Datasette Files (Datasette Advent Day 21)"
url: "https://simonwillison.net/2026/Dec/21/datasette-files/"
source_url: "https://simonwillison.net/2026/Dec/21/datasette-files/"
canonical_url: "https://simonwillison.net/2026/Dec/21/datasette-files/"
source: "Simon Willison"
source_type: "developer"
published_at: "2026-12-21T20:27:51+00:00"
fetched_at: "2026-12-22T03:43:00+00:00"
content_type: "markdown"
is_list_page: false
---

Datasette Files (Datasette Advent Day 21)
datasette-files
is a plugin that adds file storage and management to Datasette.
File content is stored in a BLOB table, on the filesystem, or in object storage using plugins like
datasette-files-s3
.
Files can be attached to existing rows, or you can populate a table automatically with a row for every file in an uploaded batch.
You can
preview it in your browser
using Datasette Lite.
Tags:
youtube
,
datasette
,
datasette-lite
