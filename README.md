# Hi, I'm Ugur

I'm the AI Lead at the UK Government Office for Science. Before that, I did data science and machine learning work at the University of Cambridge.

Most of my work can't be shared because of data protection and confidentiality, so what you see here is the public part: my own projects and my recent open-source work.

A few things I've built, all on made-up data so anyone can try them:

- [agent-guardrails](https://github.com/dsugurtuna/agent-guardrails): rules for AI agents that can send messages or change data. It can block an action, ask a person first, or stop everything, and its log shows if anyone changes it.
- [evidence-synthesis-eval](https://github.com/dsugurtuna/evidence-synthesis-eval): checks whether AI summaries of research stay true to their sources, with people marking the answers blind.
- [ai-assurance-kit](https://github.com/dsugurtuna/ai-assurance-kit): keeps an AI system's safety paperwork as code, with 26 automatic checks against UK and US guidance.
- [ai-systems-architecture](https://github.com/dsugurtuna/ai-systems-architecture): designs for running AI models where the rules are strict, and what each option costs.

My recent public contributions are mostly bug fixes in open-source AI tools, especially Google's. Some of the ones merged so far:

- [Google Qwix](https://github.com/google/qwix/pull/516): `int8` quantized convolutions failed on GPU. I reported the bug, then made integer convolutions fall back to the slower path that works, and added tests.
- [Google DeepMind MuJoCo Warp](https://github.com/google-deepmind/mujoco_warp/pull/2085): in static scenes with zero velocity degrees of freedom, the kinetic energy sensor produced `NaN` instead of `0.0`. I fixed the zero-velocity path to match `mj_forward` and added regression tests.
- [Agent Development Kit recipes](https://github.com/google/adk-recipes/pull/2919): a quality-checking agent counted checks that never actually ran as passes. I made them show up as errors instead, and added tests.
- [Google MCP Security](https://github.com/google/mcp-security/pull/364): an example script for Google SecOps crashed when unpacking nested search results. I fixed the unpacking logic and verified it against the SecOps test suite.
- [Gemini cookbook](https://github.com/google-gemini/cookbook/pull/1662): three examples linked to sample videos and images that no longer loaded. I found working links, checked each one, and updated the examples.

I also tested Google DeepMind's CellGemma model, which predicts how cells respond to drugs and gene changes, over hundreds of runs. I found two cases where its answers quietly change when they shouldn't, and [reported them on its Hugging Face page](https://huggingface.co/google/cellgemma-e4b/discussions/9). My full test is in [cellgemma-chemistry-bench](https://github.com/dsugurtuna/cellgemma-chemistry-bench).

Several more are in review. The full list of merged ones is [here](https://github.com/search?q=author%3Adsugurtuna+is%3Apr+is%3Amerged+-user%3Adsugurtuna&type=pullrequests).

How I work: AI coding tools, mostly Claude Code, write much of my code. I decide the design and what "done" means, and I review and test every change before it goes in.

I write short essays at [dsugurtuna.github.io](https://dsugurtuna.github.io) on measuring AI in real use, keeping AI agents in check, and what cheap models really cost.

[Website](https://ugurtuna.com) · [LinkedIn](https://www.linkedin.com/in/ugurtuna) · [Hugging Face](https://huggingface.co/Apparro)
