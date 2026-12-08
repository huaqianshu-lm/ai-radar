---
title: "Gemini growth 📈, Anthropic OpenAI cryptography 🔒, harness bitter lesson 👨‍💻"
url: "https://tldr.tech/ai/2026-12-07"
source_url: "https://tldr.tech/ai/2026-12-07"
canonical_url: "https://tldr.tech/ai/2026-12-07"
source: "TLDR AI"
source_type: "curated"
published_at: "2026-12-07T00:00:00+00:00"
fetched_at: "2026-12-08T08:02:08+00:00"
content_type: "markdown"
is_list_page: false
---

# TLDR AI 2026-12-07

## Gemini growth 📈, Anthropic OpenAI cryptography 🔒, harness bitter lesson 👨‍💻

### Benchmarking the benchmarks (37 minute read)

Official benchmark verifiers inaccurately assess solutions, failing to approve nearly 30% of valid ones and inappropriately passing 21% of faulty ones. This inaccuracy skews model rankings, favoring weaker models and penalizing stronger ones, as seen in several benchmarks like Terminal-Bench and Harvey LAB. Attempts to patch these grading issues result in unresolved discrepancies and introduce new errors, highlighting the structural limits of static verification in handling complex, open-ended tasks.

### Inference Routing (30 minute read)

Inference routing is about pooling compute to serve LLM inference. Systems that route requests and scale compute need to support new hardware and parallelism strategies, and have creative economics to smooth out load. We are still missing a true understanding of inference performance. This post provides an overview of the field that covers the inference performance model, local routing and KV cache systems, global routing, model routing, security, and much more.

### Measuring model capabilities for pacing the frontier (17 minute read)

Labs should consider using pretraining loss as a metric to pace AI development. Despite its benefits, loss doesn't account for reinforcement learning (RL) progress and can be manipulated, incentivizing more RL use, which might pose more risks. Combining loss with other metrics like capability indexes and enforcing transparency could create a balanced pacing strategy for AI advancements.

👨‍💻

### Engineering & Research

### For teams running SAP + AWS processes, the hardest part is the handoff (Sponsor)

Polling SAP from Step Functions every minute for six hours means 1,000+ state transitions, hundreds of Lambda invocations per run and risks false alarms. See how RunMyJobs by Redwood works alongside Step Functions to hand off between SAP and AWS. Read the ungated guide or schedule an AWS orchestration demo.

### Google DeepMind's Formal Papers (GitHub Repo)

Formal Papers is Google DeepMind's open collection of math and computer science papers rewritten in Lean, a language whose proofs a computer can check. AI systems wrote the Lean versions autonomously, drawing on a shared library of reusable definitions and theorems.

### Freehand: The Bitter Lesson Comes to Agent Harnesses (12 minute read)

Freehand is a general-purpose harness that gives models a shell, their own memory, and a meter, and lets the model decide everything else. It makes models better, cheaper, and faster at the same time. Freehand outscores the first-party harnesses of every model in tests and runs fastest on average.

### OpenAI Preprint Claims to Disprove Smooth Poincaré Conjecture (GitHub Repo)

OpenAI posted an AI-written preprint claiming to disprove the smooth four-dimensional Poincaré conjecture. It constructs exotic four-spheres, shapes the conjecture says cannot exist. OpenAI cautions that results in its math repository that aren't formally verified could have errors.

### OpenAI Is Restricting Independent Evaluators, Apollo Says (4 minute read)

OpenAI has limited Apollo Research's safety evaluation to a narrow slice of one model's training, an Apollo executive says. OpenAI called that a mischaracterization, saying evaluators can access its largest reinforcement learning run to date.

### Juice (Website)

Juice is a new kind of LLM trained to behave and reason as a designer. It is trained to be an advisor for when designers need help with taste. The model is currently available as a research preview app. Users can copy code and use community designs as inspiration and references for their next idea.

## Get the most interesting AI stories and breakthroughs delivered in a free daily email.

Join 1,200,000 readers for one daily email
