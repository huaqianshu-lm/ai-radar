---
title: "sqlite-utils migrations, for repeatably applying schema changes to a SQLite database (Advent Day 10)"
url: "https://simonwillison.net/2026/Dec/10/sqlite-utils-migrations/"
source_url: "https://simonwillison.net/2026/Dec/10/sqlite-utils-migrations/"
canonical_url: "https://simonwillison.net/2026/Dec/10/sqlite-utils-migrations/"
source: "Simon Willison"
source_type: "developer"
published_at: "2026-12-10T23:29:13+00:00"
fetched_at: "2026-12-12T12:11:32+00:00"
content_type: "markdown"
is_list_page: false
---

sqlite-utils migrations, for repeatably applying schema changes to a SQLite database (Advent Day 10)
I added database migrations to
sqlite-utils in version 4
in July, then today I extended them to add CLI commands for creating new migrations in
version 4.3
. Today's video shows how you can use the CLI tool to create and modify tables, recording those changes in a
migrations.py
file that can then be applied to other copies of the same database. Here's
the relevant documentation
.
Tags:
schema-migrations
,
sqlite
,
sqlite-utils
