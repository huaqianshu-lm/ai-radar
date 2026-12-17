---
title: "datasette-enrichments 0.7a0"
url: "https://simonwillison.net/2026/Dec/16/datasette-enrichments/"
source_url: "https://simonwillison.net/2026/Dec/16/datasette-enrichments/"
canonical_url: "https://simonwillison.net/2026/Dec/16/datasette-enrichments/"
source: "Simon Willison"
source_type: "developer"
published_at: "2026-12-16T22:37:40+00:00"
fetched_at: "2026-12-17T03:03:25+00:00"
content_type: "markdown"
is_list_page: false
---

Release:
datasette-enrichments 0.7a0
Datasette Enrichments provides a platform for enriching tables in Datasette - by performing actions that work against every row in a table or filtered table, such as geocoding.
This new release of the base plugin upgrades enrichments for Datasette's new design, in particular by moving the enrichments interface into a modal dialog similar to how insert/update and alter table work in Datasette core.
Enrichments also now integrate with
Datasette Agent
. You can ask your agent to help modify a table and, if there's an appropriate enrichment, it will pre-populate the form for you so you can hit "Enrich data" to apply the transformation yourself.
See
today's advent calendar video
for a demo of enrichments in action.
Tags:
datasette
,
enrichments
