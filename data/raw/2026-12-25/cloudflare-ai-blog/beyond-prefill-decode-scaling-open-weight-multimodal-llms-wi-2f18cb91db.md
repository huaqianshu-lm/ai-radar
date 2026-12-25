---
title: "Beyond prefill-decode: scaling open-weight multimodal LLMs with TEPD disaggregation"
url: "https://blog.cloudflare.com/tepd-disaggregation/"
source_url: "https://blog.cloudflare.com/tepd-disaggregation/"
canonical_url: "https://blog.cloudflare.com/tepd-disaggregation/"
source: "Cloudflare AI Blog"
source_type: "developer"
published_at: "2026-12-23T20:11:04+00:00"
fetched_at: "2026-12-25T02:54:57+00:00"
content_type: "markdown"
is_list_page: false
---

Standard prefill-decode disaggregation falls short for serving multimodal LLMs at scale. Here’s how we disaggregated the tokenizer and vision encoder to enable more efficient routing and greater throughput.
