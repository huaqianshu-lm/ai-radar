---
title: "Using Fly Sprites as a sandboxed code execution environment for Datasette Agent (Advent Day 15)"
url: "https://simonwillison.net/2026/Dec/15/fly-sprites-datasette-agent/"
source_url: "https://simonwillison.net/2026/Dec/15/fly-sprites-datasette-agent/"
canonical_url: "https://simonwillison.net/2026/Dec/15/fly-sprites-datasette-agent/"
source: "Simon Willison"
source_type: "developer"
published_at: "2026-12-15T23:54:07+00:00"
fetched_at: "2026-12-17T03:03:25+00:00"
content_type: "markdown"
is_list_page: false
---

Using Fly Sprites as a sandboxed code execution environment for Datasette Agent (Advent Day 15)
Fly.io
released
Sprites 2.0
today - the upgraded version of their Sprites sandboxing product, which I first wrote about
back in January
.
I've been looking for ways to add sandboxed code execution to
Datasette Agent
, to support things like importing arbitrary data and running data cleanup operations that can't be expressed using just SQL queries.
Today's video is a demo of the brand new
datasette-agent-sandbox-sprites
plugin, the first backend for my planned general
datasette-agent-sandbox
abstraction.
Disclaimer: Fly.io have sponsored my work in the past, but I am independently excited about Sprites and have not been compensated for this video. I don't do sponsored content.
Tags:
sandboxing
,
datasette
,
fly
,
datasette-agent
