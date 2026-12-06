---
title: "datasette-llm 0.2a0"
url: "https://simonwillison.net/2026/Dec/5/datasette-llm/"
source_url: "https://simonwillison.net/2026/Dec/5/datasette-llm/"
canonical_url: "https://simonwillison.net/2026/Dec/5/datasette-llm/"
source: "Simon Willison"
source_type: "developer"
published_at: "2026-12-05T23:12:52+00:00"
fetched_at: "2026-12-06T03:43:14+00:00"
content_type: "markdown"
is_list_page: false
---

Release:
datasette-llm 0.2a0
Installing Datasette Agent always pulls in the
datasette-llm
dependency, which itself pulls in
LLM
.
datasette-llm
now adds a
datasette llm
sub-command to Datasette which makes all of the standard LLM commands available. This means that you can configure an API key like this:
datasette llm keys set openai
# Paste key here
Previously you needed to use LLM directly, but if you had installed Datasette using Homebrew or
uv tool install datasette
followed by the plugin then LLM would not be on your
$PATH
.
Tags:
llm
,
datasette
,
generative-ai
,
datasette-agent
,
ai
,
llms
