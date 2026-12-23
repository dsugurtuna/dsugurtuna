# Hi, I'm Ugur

I'm a dad of four in Cambridge. By day, I work on AI at the UK Gov Science Office. Before that, I helped medical researchers at the University of Cambridge get the data they needed, safely.

Most of that work can't be shared. This page is the part that can.

## What I've been testing lately

Each of these asks a simple question: does the result hold up when you look closely?

- [quiet-lung](https://github.com/dsugurtuna/quiet-lung): most tools measure the sick part of the lung. I covered it and measured the rest. In some people the healthy looking part is even, in others it is patchy. People with patchy lungs did worse in five groups of patients, with Covid and with lung cancer. The effect is real, but small. The checks that failed are on the same page. You can [look at the numbers on Hugging Face](https://huggingface.co/datasets/Apparro/quiet-lung).
- [weigh-the-lung](https://github.com/dsugurtuna/weigh-the-lung): scan the same person a year apart and the lungs can look 10% smaller. Did the lungs change, or the breath? I checked 26,962 pairs of public CT scans taken on the same scanner model. Lung volume moved by more than 10% in a quarter of them. Lung mass did that in 4%.
- [rider-airway-audit](https://github.com/dsugurtuna/rider-airway-audit): scan the same person twice on the same day. Does an AI model trace the same airways in their lungs? I tested 26 people from a public CT collection. Thicker slices hid about a quarter of the airway tree, and breathing moved a good part of the rest. I wrote down my rules and locked them before I ran it. You can [cite it](https://doi.org/10.5281/zenodo.25367789).
- [cellgemma-chemistry-bench](https://github.com/dsugurtuna/cellgemma-chemistry-bench): I ran Google DeepMind's CellGemma model 900 times. It predicts how cells respond to drugs. Its answers changed when I wrote the same molecule a different way, or swapped the order of two drugs. I [shared what I found on its Hugging Face page](https://huggingface.co/google/cellgemma-e4b/discussions/9).
- [mcptox-wire-eval](https://github.com/dsugurtuna/mcptox-wire-eval): some attacks hide orders inside the description of a tool an AI can use. I reran a published set of them through real tool connections. The usual text test can be far off.
- [trackbounds](https://github.com/dsugurtuna/trackbounds): cell-tracking software makes one best guess about which cell is which. This looks at every tracking that physics allows and gives the lowest and highest answer, for example how many cells switch a gene on. It won't replace a tracker. It warns you when a result hangs on that one guess.
- [delta-read](https://github.com/dsugurtuna/delta-read): which of two scan models measures volume better? This estimates it from a small sample of slices, so nobody has to check every one. For now it's a small pilot on nine airway scans.

## Fixes merged into other people's projects

When I find a bug in someone else's project, I try to fix it. These fixes were merged:

- [Inspect](https://github.com/UKGovernmentBEIS/inspect_ai/pull/7353), the UK AI Security Institute's tool for testing AI models: scoring a saved test run a second time could jumble its record of what happened. Now everything stays in the order it happened.
- [Google Qwix](https://github.com/google/qwix/pull/516): some quantized models failed on GPUs. I reported the bug, then added a slower path that works, with tests.
- [MuJoCo Warp](https://github.com/google-deepmind/mujoco_warp/pull/2085): in scenes where nothing can move, an energy sensor said "not a number" instead of zero. Now it matches MuJoCo. I also [made its touch sensor tests stronger](https://github.com/google-deepmind/mujoco_warp/pull/2084).
- [gbench](https://github.com/google-deepmind/gbench/pull/26): a multilingual test threw away some valid answers, because the same letter can be stored in two different ways. Now both sides match before they are compared.
- [MCP Toolbox for Databases](https://github.com/googleapis/mcp-toolbox/pull/4714): numbers from sign-in tokens arrived as decimals, like 5.0. Tools that wanted a whole number turned them away. Now whole numbers get through, and real fractions still don't.
- [ADK recipes](https://github.com/google/adk-recipes/pull/2919): a quality-checking agent counted checks that never ran as passes. Now they show up as errors.
- [Google MCP Security](https://github.com/google/mcp-security/pull/364): an example script for Google SecOps crashed on nested search results. I fixed it and ran it against the project's tests.
- [Gemini cookbook](https://github.com/google-gemini/cookbook/pull/1662): three examples pointed to videos and images that no longer loaded. I found working links and checked each one.
- [Gemma cookbook](https://github.com/google-gemma/cookbook/pull/464): the Gemma 4 example notebooks broke after a library update. I got them running again.

More are in review. [Every merged one is here](https://github.com/search?q=author%3Adsugurtuna+is%3Apr+is%3Amerged+-user%3Adsugurtuna&type=pullrequests).

## Tools for keeping AI in check

They all run on made-up data, so anyone can try them.

- [agent-guardrails](https://github.com/dsugurtuna/agent-guardrails): a safety catch for AI agents. Before an agent sends a message or changes data, this checks the action. It can block it, turn it into a draft, ask a person, or stop everything. Its log shows if anyone tampers with it.
- [evidence-synthesis-eval](https://github.com/dsugurtuna/evidence-synthesis-eval): a fact-checker for AI summaries of research. Did the summary stick to its sources? What did it miss? People mark the answers blind.
- [ai-assurance-kit](https://github.com/dsugurtuna/ai-assurance-kit): AI safety paperwork, kept as code and checked automatically against UK and US guidance.
- [ai-systems-architecture](https://github.com/dsugurtuna/ai-systems-architecture): where should your AI run when the rules are strict, and what will each option really cost?

## How I work

AI coding tools, mostly Claude Code, write much of my code. I decide the design and what "done" means. I review and test every change before it goes in.

I write short, plain essays about using AI well in [my notebook](https://dsugurtuna.github.io). The rest of my story is at [ugurtuna.com](https://ugurtuna.com).

[About me](https://ugurtuna.com) · [Notebook](https://dsugurtuna.github.io) · [LinkedIn](https://www.linkedin.com/in/ugurtuna) · [Hugging Face](https://huggingface.co/Apparro)
