---
title: "Refactoring tables in Datasette with \"extract columns\" (Datasette Advent Day 14)"
url: "https://simonwillison.net/2026/Dec/14/refactoring-tables/"
source_url: "https://simonwillison.net/2026/Dec/14/refactoring-tables/"
canonical_url: "https://simonwillison.net/2026/Dec/14/refactoring-tables/"
source: "Simon Willison"
source_type: "developer"
published_at: "2026-12-14T23:52:55+00:00"
fetched_at: "2026-12-15T16:25:35+00:00"
content_type: "markdown"
is_list_page: false
---

Refactoring tables in Datasette with "extract columns" (Datasette Advent Day 14)
Today's demo is a feature that I just landed but have not yet released in an alpha - "extract columns" (
PR here
), which adds a UI to Datasette for refactoring a denormalized table by extracting one or several columns into a separate foreign key relationship table.
I'm evolving Datasette to add more features for cleaning data. This one is a UI over the
sqlite-utils extract
mechanism, which is becoming a bit of a trend for Datasette features.
Tags:
youtube
,
datasette
,
sqlite-utils
