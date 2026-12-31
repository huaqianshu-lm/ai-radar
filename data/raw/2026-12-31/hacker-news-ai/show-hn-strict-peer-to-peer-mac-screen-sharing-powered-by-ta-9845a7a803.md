---
title: "Show HN: Strict – Peer-to-peer Mac screen sharing powered by Tailscale"
url: "https://strict.ai/blog/peer-to-peer-mac-screen-sharing"
source_url: "https://news.ycombinator.com/item?id=51122864"
canonical_url: "https://strict.ai/blog/peer-to-peer-mac-screen-sharing"
source: "Hacker News AI"
source_type: "discovery"
published_at: "2026-12-30T19:16:35+00:00"
fetched_at: "2026-12-31T03:27:48+00:00"
content_type: "markdown"
is_list_page: false
---

HN story: https://news.ycombinator.com/item?id=51122864
Original URL: https://strict.ai/blog/peer-to-peer-mac-screen-sharing
Author: jjeremycai
Score: 56

got tired of apple's native screen sharing and I already had a helper app I built for running local ci/cd over Tailscale so I added screen sharing to it.
For context - I have a few Macs that I originally built strict to run CI on. ssh gets you pretty far until you inevitably need to dismiss a keychain prompt, notarize something, etc. I also have tried a lot of the other screenshare apps but I hated the subscriptions.
so we added native p2p screen sharing to strict.
- screen capture via screencapturekit
- hw accelerated hevc via videotoolbox (h.264 fallback)
- zero copy gpu decode via iosurface
- streams directly over tailscale / wireguard
- native macos shortcuts, clipboard, multi display, system audio, keep awake etc.
- works standalone if you have no use for the github actions runner or computer use mcp.
uses tailscale identity to auto approve connections between machines you own (otherwise you'd need to be physically present to approve the request which somewhat defeats the purpose).
free, native, apple silicon, macos 26+. no strict account or relay servers of our own.
https://strict.ai/features/screen-sharing
iOS coming soon, pending apple approval... as always
