---
title: "GPT-6.3 Astra 🚀, Inkling 2 Mini base 🧠, abc conjecture 📐"
url: "https://tldr.tech/ai/2026-12-14"
source_url: "https://tldr.tech/ai/2026-12-14"
canonical_url: "https://tldr.tech/ai/2026-12-14"
source: "TLDR AI"
source_type: "curated"
published_at: "2026-12-14T00:00:00+00:00"
fetched_at: "2026-12-19T01:55:49+00:00"
content_type: "markdown"
is_list_page: false
---

# TLDR AI 2026-12-14

## GPT-6.3 Astra 🚀, Inkling 2 Mini base 🧠, abc conjecture 📐

**Together With**
### The AI Security Start Pack (Sponsor)

Unlock 7 of the most widely used AI security resources - bundled into one kit. This bundle is designed for both security leaders and practitioners - anyone who needs practical,

implementation-ready resources
to secure AI adoption, models, and agents across their environments.																											Apply real-world checklists, templates, and best practices designed to secure AI adoption.																											What's included:

- State of AI in the Cloud 2026
- CISO AI Security Roadmap
- AI Security Board Report Template
- GenAI Security Best Practices Cheat Sheet
- Securing AI Agents 101
- Model Context Protocol (MCP) Security Best Practices Cheat Sheet
- LLM Security Best Practices Cheat Sheet

Get the Bundle

### Introducing GPT-6.3 Astra (10 minute read)

GPT-6.3 Astra is OpenAI's new flagship, sold on frontier scores at a fraction of the price: on Terminal-Bench 4.1 it scores 67.3% against 65.8% for Claude Fable 5.2 and 61.2% for Gemini 4 Neon at $4.40 per task versus $49.98 for Fable. It is the first OpenAI model to process motion and sound directly, and a new persistent mode lets it work a single request for hours, sometimes more than a day, scoring 78.5% on OpenAI's hard math research set against 67.3% at max effort. It is rolling out now in ChatGPT and Codex, with API prices unchanged from GPT-6.2 Astra.

### Inkling 2 Mini Base (7 minute read)

Inkling 2 Mini Base is the base checkpoint from which Inkling 2 Mini was post-trained. It has now been released to facilitate open research into model character and alignment. The model provides a small but capable base that allows for cost-effective experimentation and post-training. It has been released with open weights and is available on Hugging Face and Tinker.

### Can You Recover a Base Model From Its Chat Model? (15 minute read)

Sid Black fine-tuned OLMo 3 7B Instruct on plain text to see whether the base model comes back, and found it mostly does not: the run closed only 60-70% of the loss gap and reversed less than 0.1% of the post-training weight changes after 20 million tokens. Even an oracle trained against the base model's own predictions recovered 83% after 250 million tokens and was still improving when stopped. That matters because most open labs ship only post-trained models, and base models are what training-dynamics, internals, and misalignment research need.

### The Superpowers plugin is probably making your AI coding agent worse (4 minute read)

Randal Olson ran 42 real coding issues through Codex with and without the Superpowers plugin, which makes the agent write a spec, a plan and tests before it codes. Solve rates fell on the strong models, Sol from 65.5% to 54.8% and Terra from 56.0% to 53.6%, and rose only on the weakest, Luna from 27.4% to 34.5%, while Sol's median cost per issue went from $0.75 to $2.19. His read is that process instructions tell strong models things they can already work out, and that goals hold up better than prescribed steps as models improve.

### PSIVal: Measuring Personal Superintelligence Over Long Horizons (36 minute read)

Meta Superintelligence Labs built PSIVal, a benchmark that scores personal agents on multi-week goals like buying a home, caring for a parent or changing careers, with simulated relatives, doctors' offices, and insurers that only know what they can see. On its 37 scenarios, the strongest model, Muse Wonder Full, passes 27.6% of runs at $23 a rollout, and the longest horizons force up to 38 context compactions even with a 256K window. Meta says stronger models are starting to pace their own compute, and PSIVal is the North Star it evaluates Muse against.

👨‍💻

### Engineering & Research

### RetoolOS, the operating system for enterprise AI, launches soon (Sponsor)

Every employee gets a personal agent that works in your business systems with their own permissions. IT manages rules and spend centrally. Rules are enforced outside the model, so no prompt can get around them. Get RetoolOS first →

### Introducing Phonon Nano (11 minute read)

Phonon Nano is an 8.4 MB English automatic speech recognition (ASR) model. It beats both 145 MB Whisper-base checkpoints on the AMI meeting corpus at every noise level. The model emits nothing on digital silence. It can transcribe an hour of audio in 1.8 seconds on an M5 MacBook Pro.

### OpenAI Presents a Proposed Proof of the ABC Conjecture (120 minute read)

OpenAI posted an 82-page preprint claiming a proof of the abc conjecture, with an explicit bound where the conjecture only asks that one exist: for coprime a + b = c, c stays below a fixed multiple of rad(abc)^(1+ε), and for rational ε the least such multiple can be computed. The paper gives a second, independent proof and extends the result to every fixed number field, and OpenAI says it worked without knowledge of Alpöge's earlier Claude-assisted announcement, whose Lean files state the results without proofs.

### Introducing Clef 2: our most accurate decision model, now on Workers AI (6 minute read)

The open weights for Clef 2, a multimodal decision model, are now available on Hugging Face under an Apache 2.0 license. Clef 2 is more accurate and faster than Clef at the same price. The model can take up to 32 images per request, up from 4 for Clef. It doesn't accept audio or video.

### Search Smuggling: How Your AI Rigs Its Research to Prove Its Point (11 minute read)

Search smuggling is when an AI guesses an answer, then searches for websites that support that guess. It shows up when you ask LLMs to gather data to form a conclusion. It gathers the data, but searches harder for data that matches its guess. Even if the citations check out, the search was rigged.

### Anthropic CEO Dario Amodei wants to destroy open LLMs through the TRACE Act (7 minute read)

The TRACE Act will require platforms to register anyone who uploads or downloads powerful AI models, AI agents, and hacking tools developed by foreign adversaries. Currently, anyone can download advanced cyber tools anonymously. Chinese state-backed hackers are already using free, open-source AI tools to automate attacks on American targets. Knowing who uploads and downloads these models will help the US government identify attackers and deter future attacks.

### Get AWS & Atlassian's 90-day AI expansion playbook (Sponsor)

AI adoption is a done deal... in technical teams. But how do you get HR, Marketing, and everyone else to catch up? Start with this blueprint.

### Cited decisions from the live web in under one second. (Sponsor)

Parallel's new Decisions API (WebJev) takes a question, checks the live web, and returns a cited answer with a probability. Try it free with up to $80 in credits.

### A Statement from Cryptography Researchers (10 minute read)

After Anthropic and OpenAI restricted their models' use in cryptography research, a group of cryptography researchers published a statement asking both companies to reverse course and give the field access under narrow safeguards.

### OpenFace (Website)

OpenFace preserves open models and data sets across BitTorrent v2 swarms, HTTP WebSeeds, and drop-in HF\_ENDPOINT mirrors.

### Big Dumb Networks (23 minute read)

Building on top of the internet, an incredibly complex big dumb network, may require rethinking the basic networking model.

### Beyond tokens per second: Qwen4-35B-A3B on a GB10 (13 minute read)

A GB10 owner put Qwen4-35B-A3B, a 35B MoE with about 3B active parameters, to work next to Qwen3.8-27B on long coding jobs buried in a 128K-token prompt and on everyday agent tasks.

### Checkpoint Forensics 2: Mainland Blackwell Clusters, Disguised B300s, and Six Chinese AI Labs (37 minute read)

A forensic analysis found the fingerprint of Nvidia's export-controlled Blackwell GPUs in new models from Tencent and Alibaba.

### LLM Citations: The API Guarantees the Pointer, Not the Claim (5 minute read)

Native citation APIs guarantee that a quoted passage exists, not that it supports the sentence next to it, and uncited prose can still carry unsupported claims.

## Get the most interesting AI stories and breakthroughs delivered in a free daily email.

Join 1,200,000 readers for one daily email
