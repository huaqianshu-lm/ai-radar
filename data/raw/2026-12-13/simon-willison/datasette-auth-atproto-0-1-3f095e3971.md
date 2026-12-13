---
title: "datasette-auth-atproto 0.1"
url: "https://simonwillison.net/2026/Dec/12/datasette-auth-atproto/"
source_url: "https://simonwillison.net/2026/Dec/12/datasette-auth-atproto/"
canonical_url: "https://simonwillison.net/2026/Dec/12/datasette-auth-atproto/"
source: "Simon Willison"
source_type: "developer"
published_at: "2026-12-12T23:35:39+00:00"
fetched_at: "2026-12-13T09:54:57+00:00"
content_type: "markdown"
is_list_page: false
---

Release:
datasette-auth-atproto 0.1
A new authentication plugin for Datasette, and the subject of
today's advent video
. It lets you sign in to any Datasette instance using a Bluesky account or other compatible AT Protocol identifier.
The experience feels a lot like OpenAI, even to the point of using a URL-like identifier (my Bluesky/AT Protocol handle is
simonwillison.net
) as the identity to kick off the sign in process.
My favorite thing about sign in with Bluesky/AT Protocol though is that there's
no setup required
. If you want to do OAuth with a provider like GitHub or Google you have to go configure your integration in their labyrinthine dashboards first. With AT Protocol you can just install the Datasette plugin and you're done.
Tags:
bluesky
,
datasette
,
openai
