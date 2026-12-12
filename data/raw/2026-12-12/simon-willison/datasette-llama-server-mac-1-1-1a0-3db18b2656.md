---
title: "datasette-llama-server-mac 1.1.1a0"
url: "https://simonwillison.net/2026/Dec/9/datasette-llama-server-mac/"
source_url: "https://simonwillison.net/2026/Dec/9/datasette-llama-server-mac/"
canonical_url: "https://simonwillison.net/2026/Dec/9/datasette-llama-server-mac/"
source: "Simon Willison"
source_type: "developer"
published_at: "2026-12-09T22:58:54+00:00"
fetched_at: "2026-12-12T12:11:32+00:00"
content_type: "markdown"
is_list_page: false
---

Release:
datasette-llama-server-mac 1.1.1a0
A cheeky little plugin that bundles the latest complied macOS binary of
llama-server
from
llama.cpp
- I built this so I could include this
uvx
one-liner in my
demo video
and have it start a working Datasette + Datasette Agent +
llama-server
combination with a single command:
uvx --with datasette-llama-server-mac \
  --with datasette-apps --with datasette-agent \
  datasette --root --internal internal.db
Running that command on a Mac should bring up a Datasette server that runs the bundled
llama-server
binary and provides a UI for installing and running local models.
Tags:
llama-cpp
,
datasette
,
uv
