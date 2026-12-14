# Hi, I'm Ugur

I'm a dad of four in Cambridge. By day, I work on AI at the UK Government Office for Science. Before that, I helped medical researchers at the University of Cambridge get the data they needed, safely.

Most of that work can't be shared. This page is the part that can.

Here are a few things I've built. They all run on made-up data, so anyone can try them.

- [agent-guardrails](https://github.com/dsugurtuna/agent-guardrails): a safety catch for AI agents. Before an agent sends a message or changes data, this checks the action. It can block it, turn it into a draft, ask a person, or stop everything. Its log shows if anyone tampers with it.
- [evidence-synthesis-eval](https://github.com/dsugurtuna/evidence-synthesis-eval): a fact-checker for AI summaries of research. Did the summary stick to its sources? What did it miss? People mark the answers blind.
- [ai-assurance-kit](https://github.com/dsugurtuna/ai-assurance-kit): AI safety paperwork, kept as code and checked automatically against UK and US guidance.
- [ai-systems-architecture](https://github.com/dsugurtuna/ai-systems-architecture): where should your AI run when the rules are strict, and what will each option really cost?
- [mcptox-wire-eval](https://github.com/dsugurtuna/mcptox-wire-eval): some attacks hide orders inside the description of a tool an AI can use. I reran a published set of them through real tool connections. The usual text test can be far off.

When I find a bug in someone else's project, I try to fix it. These fixes were merged:

- [Google Qwix](https://github.com/google/qwix/pull/516): some quantized models failed on GPUs. I reported the bug, then added a slower path that works, with tests.
- [MuJoCo Warp](https://github.com/google-deepmind/mujoco_warp/pull/2085): in scenes where nothing can move, an energy sensor said "not a number" instead of zero. Now it matches MuJoCo, and tests keep it that way.
- [gbench](https://github.com/google-deepmind/gbench/pull/26): a multilingual test threw away some valid answers, because the same letter can be stored in two different ways. Now both sides match before they are compared.
- [ADK recipes](https://github.com/google/adk-recipes/pull/2919): a quality-checking agent counted checks that never ran as passes. Now they show up as errors.
- [Google MCP Security](https://github.com/google/mcp-security/pull/364): an example script for Google SecOps crashed on nested search results. I fixed it and ran it against the project's tests.
- [Gemini cookbook](https://github.com/google-gemini/cookbook/pull/1662): three examples pointed to videos and images that no longer loaded. I found working links and checked each one.
- [Gemma cookbook](https://github.com/google-gemma/cookbook/pull/464): the Gemma 4 example notebooks broke after a library update. I got them running again.

I also put Google DeepMind's CellGemma model through hundreds of test runs. It predicts how cells respond to drugs and gene changes. I found two cases where its answers quietly change when they shouldn't, and [shared them on its Hugging Face page](https://huggingface.co/google/cellgemma-e4b/discussions/9). The full test is in [cellgemma-chemistry-bench](https://github.com/dsugurtuna/cellgemma-chemistry-bench).

A few more fixes are in review. [Every merged one is here](https://github.com/search?q=author%3Adsugurtuna+is%3Apr+is%3Amerged+-user%3Adsugurtuna&type=pullrequests).

How I work: AI coding tools, mostly Claude Code, write much of my code. I decide the design and what "done" means. I review and test every change before it goes in.

I write short, plain essays about using AI well in [my notebook](https://dsugurtuna.github.io). The rest of my story is at [ugurtuna.com](https://ugurtuna.com).

[About me](https://ugurtuna.com) · [Notebook](https://dsugurtuna.github.io) · [LinkedIn](https://www.linkedin.com/in/ugurtuna) · [Hugging Face](https://huggingface.co/Apparro)
