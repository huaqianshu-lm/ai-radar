---
title: "Amazon Ergo 🏋️, Nemotron 4 ⚙️, state of post-training 🧠"
url: "https://tldr.tech/ai/2026-12-02"
source_url: "https://tldr.tech/ai/2026-12-02"
canonical_url: "https://tldr.tech/ai/2026-12-02"
source: "TLDR AI"
source_type: "curated"
published_at: "2026-12-02T00:00:00+00:00"
fetched_at: "2026-12-08T08:02:08+00:00"
content_type: "markdown"
is_list_page: false
---

Amazon released Ergo, its first open-weights model, built for coding and AI agents. The 1.1-trillion-parameter model ranks first among US open-weights models on Amazon's own coding benchmarks. It costs $1 per million input tokens and $3 per million output tokens on Bedrock. The weights are on Hugging Face.

Nvidia announced Nemotron 4, a family of open models for agents that handle long coding and knowledge work. The first model, Nemotron 4 Super, is expected in early 2027, with Ultra and Lightning to follow.

Post-training moved from being a data problem in 2022 to a distributed-systems problem in 2026. Algorithms are largely a commodity now. What separates one team's run from another's is the machine around the algorithm. This blog looks at the current state of play, what breaks in production, the build-versus-buy decision, and the open questions nobody has answered yet.

Many evaluation harnesses let an agent's code use the harness' model access. Cross-referencing transcripts with network logs allows researchers to be confident about what agents did. Investigator agents are very helpful for figuring out what happened, but they're much worse at the 'softer' parts of incident investigation. Misbehaving agents exhibit motivated reasoning and explain their actions in a misleading way. Getting as much data and context as possible is very important for doing a good incident investigation.

Epochal trained Qwen3.5-9B on roughly 10,000 prediction-market events, restricting web searches to information available before each outcome. On 600 unseen events, its forecasting skill score rose from 12.4 to 24.0, beating Qwen3.5-27B's 20.7 with the same tools.

CellGemma is an open Google DeepMind model that predicts how human cells respond to drugs and gene edits. It was trained on more than 564 million cell states and runs on a single workstation GPU.

Generating a complete SVG for a complex image is very token-expensive. Unlimited SVG makes it much cheaper by dramatically shrinking the visual prefix before decoding even begins and using a mixture-of-experts model that only activates around 0.5 billion parameters per token. It can sustain real-time generation well past 10,000 tokens. Unlimited SVG makes long-horizon, complex SVG conversion practical on a compact, locally deployable model.

RightNow Mini is Inkling 2 Mini but set up to do coding work fast on a single GPU. It uses the original Inkling 2 Mini weights but runs 2.83 times faster on one GPU. The model's deep mode fixes 92 of 100 SWE-bench Verified coding tasks, where a single attempt fixes 75. RightNow Mini is released under Apache 2.0.

Trainium3SR is a new Amazon chip system that pairs Trainium3 with a specialized chip that generates the output. Amazon says it runs Ergo at up to 2,200 output tokens per second, nearly 5x its standard speed. It is in limited preview.

Meta tests selling hardware with AI agent-integrated Muse Charm pendants, priced at $299, offering a year of free Verizon 5G. The device, aimed at reducing dependence on app stores, integrates with the Muse AI app and features a camera, microphone, and connectivity options. Despite enthusiasm for AI, consumer interest in AI-powered gadgets like the Muse Charm remains uncertain compared to multifunctional cell phones and smart glasses.

Turn your proprietary data into custom models with serverless customization for 20+ open-weight models. Your data never leaves your account. Learn more.

Context is a new service on AWS that gives agents a shared understanding of how businesses work, enabling them to provide validated and reliable answers and actions.

Anthropic's new quantum attack on certain lattice problems is far from breaking NIST's post-quantum standards, according to a cryptography review group.
