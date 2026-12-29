---
title: "Show HN: Stem Fission, a new music source separation model"
url: "https://github.com/facebookresearch/stem-fission"
source_url: "https://news.ycombinator.com/item?id=51094636"
canonical_url: "https://github.com/facebookresearch/stem-fission"
source: "Hacker News AI"
source_type: "discovery"
published_at: "2026-12-28T21:28:47+00:00"
fetched_at: "2026-12-29T04:34:31+00:00"
content_type: "markdown"
is_list_page: false
---

HN story: https://news.ycombinator.com/item?id=51094636
Original URL: https://github.com/facebookresearch/stem-fission
Author: Reubend
Score: 84

Hello all! I’m Reuben, and I lead the team that made Stem Fission, a new music source separation model. It takes a song and separates out the vocals/drums/bass/other instruments inside of it.
Some of you might remember Demucs, a previous separation model published by Meta (although that was made by a different team). The field has advanced a lot since that was published, and we worked hard to see how far we could push the quality boundary now.
Stem Fission achieves a new state-of-the-art result on the MUSDB18-HQ benchmark. But the result I'm personally most excited about is from our blind listening test. We collected hundreds of ratings from human listeners on the quality of vocal stems, and people rated the outputs of our model just as highly as the ground truth stems (and much higher than prior models).
We recently published a research paper on this, and now we’re extremely happy to be open sourcing the weights + inference code under the MIT license! I'd love to hear what you think, what you end up using it for, and if it falls short of other models for anything. Happy to answer questions!
Paper:
https://arxiv.org/abs/2612.27694
GitHub:
https://github.com/facebookresearch/stem-fission
Hugging Face:
https://huggingface.co/facebook/stem-fission
