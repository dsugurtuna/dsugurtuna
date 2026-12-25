# Hi, I'm Ugur

I'm a dad of four in Cambridge. By day, I work on AI at the UK Gov Science Office. Before that, I helped medical researchers at the University of Cambridge get the data they needed, safely.

Most of that work can't be shared. This page is the part that can.

On GitHub I work on three things: machine learning for medical imaging, health data done carefully, and keeping AI in check.

## Machine learning for medical imaging

A scan goes in, a number comes out. Does the number hold up when you look closely?

- [weigh-the-lung](https://github.com/dsugurtuna/weigh-the-lung): scan the same person a year apart and the lungs can look 10% smaller. Is it the lungs, or the breath? In 26,962 pairs of public CT scans from the same GE, Siemens or Philips scanner model, lung volume moved by more than 10% in a quarter of them. Lung mass did that in 4%. On Toshiba scanners the mass needed a fix first. I also tried to teach CT-FM, a public foundation model, to ignore the breath. My first check said it worked. A harder check on 60 new people said it didn't.
- [one-patient control](https://github.com/dsugurtuna/weigh-the-lung/tree/main/one_patient_control): how many patients does a model need? I trained the same small model on 256 people, on one person, and on a CT scan of a plastic chest. Then it had to find the same person in a later scan. It got 87%, 86% and 84%. So that exam says little about how many patients a model needs.
- [rider-airway-audit](https://github.com/dsugurtuna/rider-airway-audit): scan the same person twice on the same day. Does an AI model trace the same airways? In 26 people, 2.5 mm slices hid about a quarter of the airway tree and 5 mm slices about three quarters. Breathing moved a good part of the rest. I locked my rules first. Read the [summary](https://github.com/dsugurtuna/rider-airway-audit/blob/main/docs/TECHNICAL_SUMMARY.md) or [cite it](https://doi.org/10.5281/zenodo.25367789).
- [quiet-lung](https://github.com/dsugurtuna/quiet-lung): in some people the healthy looking part of the lung is patchy. They did worse, in six groups with Covid or cancer. The effect is small. Every check that failed is there too. Read it on [one page](https://huggingface.co/spaces/dsugurtuna/quiet-lung), or open the [paper](https://github.com/dsugurtuna/quiet-lung/blob/main/paper/paper.pdf) and the [tables](https://huggingface.co/datasets/dsugurtuna/quiet-lung).
- [delta-read](https://github.com/dsugurtuna/delta-read): two AI models measure the airways on the same scan. Which one is closer to the truth? This picks the few pieces a person has to draw to find out. I trained four 3D networks to test it. With 15% of the pieces drawn, the error was less than half of what random picking gives. It's a small study on nine scans.

## Health data, done carefully

Built from scratch on made-up data. No real patient records and no employer code.

- [genomic-cohort-delivery-pipeline](https://github.com/dsugurtuna/genomic-cohort-delivery-pipeline): builds a genetic dataset for a study from several batches. It takes out people who withdrew, and stops if one of them slips back in. Every file gets a fingerprint, so the researcher can check that what arrived is what was sent.
- [clinical-cohort-ai-platform](https://github.com/dsugurtuna/clinical-cohort-ai-platform): a small sample platform for hospital records. It finds mentions of blood clots in written reports, flags counts so small they could point to one person, and joins records to genetic samples. Some parts are stand-ins, and the README says which.
- [hla-pipeline-manager](https://github.com/dsugurtuna/hla-pipeline-manager): plans, checks and releases batches of genetic results. If a copy comes out damaged, it puts the old release back.

## Tools for keeping AI in check

They all run on made-up or public data, so anyone can try them.

- [agent-guardrails](https://github.com/dsugurtuna/agent-guardrails): checks what an AI agent is about to do, before it sends a message or changes data. It can block it, turn it into a draft, ask a person, or stop everything. Its log shows if anyone tampers with it.
- [evidence-synthesis-eval](https://github.com/dsugurtuna/evidence-synthesis-eval): did an AI summary of research stick to its sources? What did it miss? People mark the answers blind.
- [ai-assurance-kit](https://github.com/dsugurtuna/ai-assurance-kit): AI safety paperwork, kept as code and checked automatically against UK and US guidance.
- [ai-systems-architecture](https://github.com/dsugurtuna/ai-systems-architecture): where should your AI run when the rules are strict, and what will each option really cost?

## Other things I've tested

- [cellgemma-chemistry-bench](https://github.com/dsugurtuna/cellgemma-chemistry-bench): Google DeepMind's CellGemma predicts how cells respond to drugs. I ran it more than 900 times. Its answers changed when I wrote the same molecule a different way, or swapped the order of two drugs. [Here is what I found](https://huggingface.co/google/cellgemma-e4b/discussions/9).
- [mcptox-wire-eval](https://github.com/dsugurtuna/mcptox-wire-eval): some attacks hide orders inside the description of a tool an AI can use. I reran a published set through real tool connections. The usual text test can be far off.
- [trackbounds](https://github.com/dsugurtuna/trackbounds): software that tracks cells makes one best guess about which cell is which. This gives the lowest and highest answer that physics allows, and warns you when a result hangs on that guess. It won't replace a tracker.

## Fixes merged into other people's projects

When I find a bug, I try to fix it. These fixes were merged:

- [Inspect](https://github.com/UKGovernmentBEIS/inspect_ai/pull/7353), the UK AI Security Institute's tool for testing AI models: scoring a saved run again could jumble its record. Now it stays in order.
- [Google Qwix](https://github.com/google/qwix/pull/516): some quantized models failed on GPUs. I added a slower path that works, with tests.
- [MuJoCo Warp](https://github.com/google-deepmind/mujoco_warp/pull/2085): an energy sensor said "not a number" when nothing could move. Now it says zero. I also [made its touch sensor tests stronger](https://github.com/google-deepmind/mujoco_warp/pull/2084).
- [gbench](https://github.com/google-deepmind/gbench/pull/26): a multilingual test threw away valid answers when the same letter was stored in two ways. Now they match.
- [MCP Toolbox for Databases](https://github.com/googleapis/mcp-toolbox/pull/4714): whole numbers from sign-in tokens came in as 5.0 and were turned away. Now they get through. Real fractions still don't.
- [ADK recipes](https://github.com/google/adk-recipes/pull/2919): a quality-checking agent counted checks that never ran as passes. Now they show up as errors.
- [Google MCP Security](https://github.com/google/mcp-security/pull/364): an example script crashed on nested search results. I fixed it and ran the project's tests.
- [Gemini cookbook](https://github.com/google-gemini/cookbook/pull/1662): three examples pointed to videos and images that no longer loaded. I found working links.
- [Gemma cookbook](https://github.com/google-gemma/cookbook/pull/464): the Gemma 4 example notebooks broke after a library update. I got them running again.

More are in review. [Every merged one is here](https://github.com/search?q=author%3Adsugurtuna+is%3Apr+is%3Amerged+-user%3Adsugurtuna&type=pullrequests).

## How I work

I choose the question, set the rules before I look at the answer, and decide what "done" means. AI coding tools, mostly Claude Code, write much of the code. I review and test every change before it goes in.

I write short, plain essays about using AI well in [my notebook](https://dsugurtuna.github.io). The rest of my story is at [ugurtuna.com](https://ugurtuna.com).

[About me](https://ugurtuna.com) · [Notebook](https://dsugurtuna.github.io) · [LinkedIn](https://www.linkedin.com/in/ugurtuna) · [Hugging Face](https://huggingface.co/dsugurtuna)
