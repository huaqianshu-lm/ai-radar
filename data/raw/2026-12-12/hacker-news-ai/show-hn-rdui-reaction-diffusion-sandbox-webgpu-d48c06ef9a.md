---
title: "Show HN: RDUI – Reaction Diffusion Sandbox (WebGPU)"
url: "https://rdui.app"
source_url: "https://news.ycombinator.com/item?id=50862399"
canonical_url: "https://rdui.app"
source: "Hacker News AI"
source_type: "discovery"
published_at: "2026-12-12T03:38:42+00:00"
fetched_at: "2026-12-12T12:11:32+00:00"
content_type: "markdown"
is_list_page: false
---

HN story: https://news.ycombinator.com/item?id=50862399
Original URL: https://rdui.app
Author: danwills
Score: 17

I had this playful dream of making a UI toolkit that uses reaction-diffusion as its building blocks. I imagined organic window-blobs that press into each other and stick together like soap bubbles, and solitons emitted when you click things, scurrying around and triggering things to happen. Fluid sims and all kinds of solitons, waves and ripples are normal fixtures in the reaction-diffusion world. It's not a heaps serious idea, but I think it could be really fun!
I've contributed to GollyGang/Ready, a VTK/OpenCL app that runs RD simulations from .vti scene files. With Claude Code, I turned a lot of my Ready scenes into a web app, so now we can play with RD on any desktop (best with a GPU) or a newish phone. It is still licensed with GPL3, same as Ready.
The source is here:
https://github.com/danwills/rdui
And there's a landing-page with clips here:
https://danwills.github.io/rdui/
The magnifying-glass in the 'Rules' menu finds anything by name.. some of the interesting experiments are:
- Saturable Schrödinger: Has some lovely oscillating solitons. The Stamp tool has a soliton maker for this rule, so you can place them and collide them.. for example in "Schrödinger soliton collisions" - super fun, and it genuinely improved my intuition about how waves can behave like particles when trapped in a soliton!
- Sand: the series ended with some (IMO) very beautiful results.
- U cavity 6 (empties its cavity sooner): run at 512px or bigger, it reliably keeps cycling through its planned events!
WebGPU should work by default in Chrome and Edge on Windows, Mac and Android. Firefox works but is slower, and Safari should work from iOS/macOS 26. Chrome on Linux needs flags, so here's a command that opens it in its own profile:
google-chrome-stable --user-data-dir=$HOME/.config/chrome-webgpu --enable-unsafe-webgpu --use-angle=vulkan --enable-features=Vulkan,VulkanFromANGLE,DefaultANGLEVulkan --new-window "https://rdui.app"
I'd love to hear any thoughts or ideas! And I'd also love to collaborate with anyone who's interested! (email in my profile)
