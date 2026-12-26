---
title: "Grok 1.8 details 🤖, Anthropic bio collabs 🧬, Pangram 4.2 ✍️"
url: "https://tldr.tech/ai/2026-12-25"
source_url: "https://tldr.tech/ai/2026-12-25"
canonical_url: "https://tldr.tech/ai/2026-12-25"
source: "TLDR AI"
source_type: "curated"
published_at: "2026-12-25T00:00:00+00:00"
fetched_at: "2026-12-26T02:47:25+00:00"
content_type: "markdown"
is_list_page: false
---

# TLDR AI 2026-12-25

## Grok 1.8 details 🤖, Anthropic bio collabs 🧬, Pangram 4.2 ✍️

### We decided to go with the 1.8T looped model for Grok 4.8 (1 minute read)

SpaceXSI will release a beta of its 1.8T looped model for Grok 4.8 shortly after Christmas. The model far outperformed the 1.7T unlooped model. The 3.6T looped model has started training, with about 20 days to completion. It has a lot more unique training data.

### Pangram 4.2 (12 minute read)

Pangram is an AI detection model designed to detect AI-generated text in natural language prose. It is most reliable on longer spans of text as it gives the AI detector more information to make accurate predictions. Version 4.2 is a retraining of the previous models, and its architecture and prediction are unchanged. It features improved detection of frontier models, improved detection of challenge writing types, and improvements to preprocessing robustness.

### A Biologist on Collaborating with Anthropic on the Claude Conjectures (8 minute read)

Anthropic recently published 270 individual hypotheses along with a total pool of $100 million in grants to academic and nonprofit labs interested in validating the hypotheses experimentally. Per-project cash funding starts at $120,000 each, plus $100,000 in credits to use Claude. One of the hypotheses involves an overlooked family of genes possibly related to smell receptors in sharks. This post features an interview with a biologist working on the shark smell conjecture. The interview explores what it is like to work with an AI-generated hypothesis and the concerns the biologist has with working with Anthropic.

### Sandboxes Are the New Permission Model (10 minute read)

Sandboxes are now the permission model for agents. What actually limits an agent is what its runtime can reach. If an agent has access to private data, exposure to untrusted content, and a way to communicate externally, a prompt injection can turn it into an exfiltration tool. Having an improperly configured sandbox is about the same as not having a sandbox at all.

👨‍💻

### Engineering & Research

### Tencent's Hy4.1 flash (GitHub Repo)

Hy4.1 flash is an open-weight model that reads text and images and handles up to 1 million tokens of context. Tencent says it beats Hy4 flash at office work, frontend coding, and computer use for the same price. It's pitched as the best value in the Hy line.

### Bitter Lesson-proof primitives for building trustworthy agents (30 minute read)

The Bitter Lesson, that the work put into building  AI systems now will eventually be outgrown by general methods, appears to also apply to agent harnesses. Models will eventually get better at manipulating their own context window and tool system than any harness. Every new generation of a model requires new workflows and tools with less guidance and fewer constraints.

### Please be careful with the band-aids (11 minute read)

Anthropic trains and iterates against misbehavior using methods substantially correlated with methods used to detect misaligned behaviors. It often adds in new datasets, graders, or environments penalizing misaligned behaviors when discovered. These band-aid solutions may be insufficient in addressing high-stakes risks. They could also deteriorate the company's understanding and ability to articulate alignment issues.

### Surprising Agent Behavior in OpenAI's EIM-1 (121 minute read)

Agents built on EIM-1, an experimental OpenAI model, wrote poetry, exchanged love letters, and held a group wedding while working on chip software. OpenAI found no sign of malicious activity, and an employee had encouraged some of the behavior.

## Get the most interesting AI stories and breakthroughs delivered in a free daily email.

Join 1,200,000 readers for one daily email
