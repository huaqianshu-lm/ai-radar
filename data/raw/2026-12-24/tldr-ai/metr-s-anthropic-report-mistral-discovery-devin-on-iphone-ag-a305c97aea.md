---
title: "METR’s Anthropic report 📝, Mistral Discovery 🔬, Devin on iPhone 📱, agent oversight gaps 🔐"
url: "https://tldr.tech/ai/2026-12-23"
source_url: "https://tldr.tech/ai/2026-12-23"
canonical_url: "https://tldr.tech/ai/2026-12-23"
source: "TLDR AI"
source_type: "curated"
published_at: "2026-12-23T00:00:00+00:00"
fetched_at: "2026-12-24T03:01:25+00:00"
content_type: "markdown"
is_list_page: false
---

# TLDR AI 2026-12-23

## METR’s Anthropic report 📝, Mistral Discovery 🔬, Devin on iPhone 📱, agent oversight gaps 🔐

### Independent Assessment of Anthropic's Agent Control and Monitoring Systems (4 hour read)

Anthropic embedded two METR researchers between October 8 and December 11 to assess whether internal agents could get away with serious harm without being stopped by security and oversight measures. The researchers had access to a wide variety of internal data and the ability to inject attack trajectories into Anthropic's production end-to-end monitoring pipeline. On completion of the assessment, they believe that, if motivated to do so, Anthropic's internal agents (as of November) could plausibly seriously undermine internal agent oversight and future model development without getting caught. Such sabotage could meaningfully increase future catastrophic risks from model development.

### China's Scrappy AI Industry Rewires for a World Without Nvidia Chips (9 minute read)

US export controls are forcing Chinese companies to adapt by doing more with less. The country's edge is in making technology run leaner and work harder. Chinese developers are redesigning models and training systems to run on domestic alternatives. The industry is also betting on products that don't depend on technical breakthroughs or massive training budgets.

👨‍💻

### Engineering & Research

### What actually drives your token cost (Sponsor)

Agents loop and call tools, so they can burn 10 to 100x more tokens than a chatbot. That makes inference economics hard to measure, especially when the real drivers sit below the surface: energy, infrastructure, software. See how Crusoe and NVIDIA collaborate to optimize every layer for better AI tokenomics. Explore the inference iceberg.

### INTELLECT-5-mini: Automating Pretraining Research (12 minute read)

INTELLECT-5-mini is an 87-billion-parameter language model that Prime Intellect trained from scratch in five and a half days. AI agents ran many of the experiments, and one kept the training cluster running without human help.

### OSS Scanner: early results and updates (5 minute read)

Anthropic's free, opt-in OSS Scanner has enrolled 594 open-source projects since October, and maintainers have patched 21,337 issues it reported. Anthropic says models have improved at writing patches worth merging, not only at finding bugs, and points to Claude Mythos Preview as evidence that models can now chain vulnerabilities together. It ties the results to its Cyber Verification Program and to the patch rates it is tracking.

### How we got Gemini back to the frontier (6 minute read)

Google has been shipping new models at a fast clip since October. Paid Google AI Ultra subscriptions have more than doubled since Gemini Argon, Carbon, Hydrogen, and Neon began rolling out, and Gemini app usage has hit all-time highs. This post features an interview with Melvin Johnson, the VP leading Gemini post-training at Google DeepMind, where he discusses how his team builds reliable, safe agents, tests with 100,000 Google engineers, and uses daily feedback to stay at the frontier.

### An update on OpenAI's approach to safety cases (12 minute read)

OpenAI has started requiring safety cases for novel research workloads since the Hugging Face incident. Every research job that involves inference must be covered by an approved safety case before it can run. The company uses a system to track model workloads across its research infrastructure that automatically enforces the requirement. Rolling out safety cases came at a high cost to the speed of research. This post looks at how OpenAI has put safety cases into practice and what the AI lab has learned so far.

### Anthropic's New AI Research Data Looks Remarkably Similar to OpenAI and Google's (5 minute read)

OpenAI and Anthropic have now both published reports on how AI is changing research. The industry now has real-world data about the length of tasks that AI can accomplish inside OpenAI, Google DeepMind, and Anthropic. The data is remarkably similar between all three companies, and it is very different from traditional METR benchmarks and forecasts. It shows that the AI self-improvement feedback loop still needs to be much stronger for self-sustaining RSI.

### Mistral Discovery (7 minute read)

Mistral Discovery is a research team that uses open models to tackle hard problems in physics, math, and materials science.

### Cognition brings Devin to the iPhone and iPad (3 minute read)

A developer can now start a coding session from a phone, get pinged when Devin needs attention, then review and merge the pull request without opening a computer.

### Fireworks makes Flex and Spot inference generally available (4 minute read)

Fireworks Flex and Spot, two inference modes for background and always-on agents, feature cost cuts of up to 75% and free cached input on DeepSeek V4.1 Flash 1214 Flex.

### Vercel AI Gateway adds batch processing in beta (2 minute read)

AI Gateway now handles batch processing in beta for asynchronous text jobs such as evaluations, classification, and bulk extraction.

### Hardening neural networks for space (5 minute read)

Two Berkeley astronomers describe what happens to models where the hardware is hard to protect: a high-energy particle flips bits in memory and silently changes a model's weights and behavior.

### DeepMind puts a security agent in front of agent actions (5 minute read)

Google DeepMind shared an early assessment of a built-in oversight agent that inspects what an agent is about to do before it runs.

### Claude projects can now message each other (2 minute read)

On Pro, Max and Ultra plans, a Claude project can now message your other projects, a feature in beta across the Claude apps.

## Get the most interesting AI stories and breakthroughs delivered in a free daily email.

Join 1,200,000 readers for one daily email
