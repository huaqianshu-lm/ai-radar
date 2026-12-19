---
title: "ijson-pyodide 3.6.0.post1"
url: "https://simonwillison.net/2026/Dec/18/ijson-pyodide/"
source_url: "https://simonwillison.net/2026/Dec/18/ijson-pyodide/"
canonical_url: "https://simonwillison.net/2026/Dec/18/ijson-pyodide/"
source: "Simon Willison"
source_type: "developer"
published_at: "2026-12-18T17:30:39+00:00"
fetched_at: "2026-12-19T01:55:49+00:00"
content_type: "markdown"
is_list_page: false
---

Release:
ijson-pyodide 3.6.0.post1
See alse
re2-pyodide
the other day - the
ijson
Python streaming JSON parser library doesn't yet have a WebAssembly/Pyodide wheel on PyPI, so I've published this one as a stop-gap until they have their own.
You can use it in
pyproject.toml
like this:
dependencies = [
    "ijson; sys_platform != 'emscripten'",
    "ijson-pyodide; sys_platform == 'emscripten'",
]
Now that Datasette plugins
work in Datasette Lite
I keep finding dependencies like this that need a Pyodide wheel.
Tags:
pyodide
,
webassembly
,
python
,
projects
,
json
,
datasette-lite
