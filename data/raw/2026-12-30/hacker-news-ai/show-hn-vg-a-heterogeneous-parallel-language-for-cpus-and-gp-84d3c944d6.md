---
title: "Show HN: VG – A heterogeneous parallel language for CPUs and GPUs"
url: "https://github.com/Kaiyao-Ge/vg-api"
source_url: "https://news.ycombinator.com/item?id=51113247"
canonical_url: "https://github.com/Kaiyao-Ge/vg-api"
source: "Hacker News AI"
source_type: "discovery"
published_at: "2026-12-30T02:00:08+00:00"
fetched_at: "2026-12-30T03:16:43+00:00"
content_type: "markdown"
is_list_page: false
---

HN story: https://news.ycombinator.com/item?id=51113247
Original URL: https://github.com/Kaiyao-Ge/vg-api
Author: virtualkyrie
Score: 5

Hi HN, I'm developing a new programming language called VG, which I hope it allows user to comfortably writing both CPU and GPU codes.
At very begining I was just tormented by CG homework, because I really don't like the way GL pass data between CPU and GPU. I want a language which can pass data by argument, and easily enough to use, at least easier than vulkan. I really think exiting GPU programming model always ask users to determine something they don't need. VG is tring to make programmer just focus on algorithms, other questions like where needs sync and which datas should keep in VRAM, are more naturally to be answered by the complier.
So VG attempt to clearly define parallel semantics to make complier knows what is the best way to organize data storage and execution process. Changing how a matrix is   accessed, the compiler can re-evaluate its physical layout; breaking a single function into multiple functions, the compiler can re-combine the underlying computations; using computation results for rendering, the compiler can manage resource binding and sync; repeatedly calling the same function each loop, the compiler can determine which results can be reused. Writing CPU/GPU codes in one language is more like a "Free gift" now.
Of course VG is still a long way from fully achieving this goal, sometimes it just perform closly to CUDA or Taichi, sometimes it's even slower. But I am still tring to balance the good habbit of coding an high performance computing, HPC shouldn't be such hard in codes.
