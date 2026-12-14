# Awesome AI Science [![Awesome](https://awesome.re/badge.svg)](https://github.com/sindresorhus/awesome)

> An awesome list of open-source resources for AI-driven automated scientific research: end-to-end research agents, execution frameworks and harnesses, multi-agent frameworks and orchestration, skill libraries, literature/data and document tools, evolution and self-improvement, benchmarks and evaluation, prompts and methodology, and cross-references.
> [Archived] = API archived=true or long-term unmaintained. Entry metadata is released under CC0-1.0; each included repository follows its own open-source license.

🌐 [简体中文](../../README.md) · **English** · [Español](../es/README.md) · [Français](../fr/README.md) · [हिन्दी](../hi/README.md)
## Contents

- [End-to-End Research Agents (AI R&D)](#end-to-end-research-agents-ai-rd)
- [Execution Frameworks and Harness](#execution-frameworks-and-harness)
- [Multi-Agent Frameworks and Orchestration](#multi-agent-frameworks-and-orchestration)
- [Skill Libraries and Procedural Knowledge](#skill-libraries-and-procedural-knowledge)
- [Literature, Data and Document Tools](#literature-data-and-document-tools)
- [Evolution and Self-Improvement](#evolution-and-self-improvement)
- [Benchmarks and Evaluation](#benchmarks-and-evaluation)
- [Prompts and Methodology](#prompts-and-methodology)

## End-to-End Research Agents (AI R&D)

- [synthetic-sciences/openscience](https://github.com/synthetic-sciences/openscience) — Open-source AI workbench for scientific research (this project's baseline reference and user-note anchor): reads literature, writes code, runs experiments, fully traceable throughout — ⭐ 4468 · `TypeScript` · `Apache-2.0` · push 2026-12-03
- [SakanaAI/AI-Scientist](https://github.com/SakanaAI/AI-Scientist) — Fully automated open-ended scientific discovery agent "The AI Scientist" — ⭐ 15072 · `Jupyter Notebook` · `NOASSERTION` · push 2025-12-19
- [SakanaAI/AI-Scientist-v2](https://github.com/SakanaAI/AI-Scientist-v2) — v2 achieving workshop-level automated scientific discovery via agentic tree search — ⭐ 7581 · `Python` · `NOASSERTION` · push 2025-12-19
- [Kaimen-Inc/Co-Scientist](https://github.com/Kaimen-Inc/Co-Scientist) — Open-source reimplementation of Google DeepMind Co-Scientist — ⭐ 297 · `Python` · `Apache-2.0` · push 2026-12-01

## Execution Frameworks and Harness

- [anomalyco/opencode](https://github.com/anomalyco/opencode) — Open-source coding agent (the upstream spiritual source declared in the openscience README) — ⭐ 230845 · `TypeScript` · `MIT` · push 2026-12-03
- [OpenHands/OpenHands](https://github.com/OpenHands/OpenHands) — AI-driven software development agent platform — ⭐ 94823 · `TypeScript` · `MIT` · push 2026-12-03
- [Significant-Gravitas/AutoGPT](https://github.com/Significant-Gravitas/AutoGPT) — Vision project to make AI agents usable and buildable by everyone — ⭐ 188266 · `Python` · `NOASSERTION` · push 2026-12-03

## Multi-Agent Frameworks and Orchestration

- [microsoft/autogen](https://github.com/microsoft/autogen) — Agentic AI programming framework — ⭐ 61969 · `Python` · `CC-BY-4.0` · push 2026-11-12 **[Archived]** (API archived=true)
- [FoundationAgents/MetaGPT](https://github.com/FoundationAgents/MetaGPT) — Multi-agent framework "First AI Software Company" — ⭐ 71567 · `Python` · `MIT` · push 2026-01-21
- [OpenBMB/ChatDev](https://github.com/OpenBMB/ChatDev) — ChatDev 2.0: LLM multi-agent collaboration-driven software development — ⭐ 34921 · `Python` · `Apache-2.0` · push 2026-11-06

## Skill Libraries and Procedural Knowledge

- [K-Dense-AI/scientific-agent-skills](https://github.com/K-Dense-AI/scientific-agent-skills) — Skill library for research agents (self-described 177 verified skills + 100+ science databases), companion paper arXiv:[2609.00065](https://arxiv.org/abs/2609.00065) (companion paper, dual-channel verification consistent, the two entities counted only once) — ⭐ 59447 · `Python` · `MIT` · push 2026-11-30
- [K-Dense-AI/claude-scientific-writer](https://github.com/K-Dense-AI/claude-scientific-writer) — General-purpose scientific writing tool — ⭐ 2621 · `Python` · `MIT` · push 2026-11-11
- [Orchestra-Research/AI-Research-SKILLs](https://github.com/Orchestra-Research/AI-Research-SKILLs) — AI research skills library for any AI model (primary language measured live as TeX) — ⭐ 14994 · `TeX` · `MIT` · push 2026-10-11
- [huggingface/skills](https://github.com/huggingface/skills) — Skill library that hands Hugging Face ecosystem capabilities to agents — ⭐ 11469 · `Python` · `Apache-2.0` · push 2026-12-02
- [anthropics/skills](https://github.com/anthropics/skills) — Official public repository of Agent Skills — ⭐ 203965 · `Python` · `Anthropic-terms` (API measured live: license field null) · push 2026-12-03
- [NVIDIA-BioNeMo/bionemo-agent-toolkit](https://github.com/NVIDIA-BioNeMo/bionemo-agent-toolkit) — Turns agents into life-science experts with BioNeMo skills (CC-BY-4.0 skills / Apache-2.0 code, API measured live NOASSERTION) — ⭐ 517 · `HTML` · `CC-BY-4.0/Apache-2.0` · push 2026-12-03
- [O0000-code/meta-analysis-skill](https://github.com/O0000-code/meta-analysis-skill) — Publication-grade systematic-review and meta-analysis research-workflow skill package callable by any SKILL.md agent (Claude Code / Codex, etc.); measured in-repo: 5 SKILL.md + 18 R scripts (red-flag computations such as metafor/psychmeta/metaSEM), human sign-off gates and PRISMA 2020/GRADE/AMSTAR 2 methodology — ⭐ 15 · `HTML` · `NOASSERTION` (measured in-repo dual license: code PolyForm Noncommercial 1.0.0 + docs CC BY-NC-SA 4.0, **both non-commercial**) · push 2026-07-07

## Literature, Data and Document Tools

- [Future-House/paper-qa](https://github.com/Future-House/paper-qa) — High-precision citation-style RAG question answering over scientific documents — ⭐ 9734 · `Python` · `Apache-2.0` · push 2026-11-30
- [microsoft/markitdown](https://github.com/microsoft/markitdown) — Python tool for converting files and Office documents to Markdown — ⭐ 199648 · `Python` · `MIT` · push 2026-12-03
- [google-deepmind/formal-papers](https://github.com/google-deepmind/formal-papers) — Lean 4 machine-checkable formalization collection of math/CS papers open-sourced by Google DeepMind + PaperLib public theorem library (proofs generated by AI and checked by the Lean kernel; the official Expect Mistakes statement says definitions/propositions may still be mis-stated; the 42 era sub-repositories are not git submodules; agent workflow specs live in AGENTS.md/.agents rather than a callable toolchain) — ⭐ 1128 · `Lean` · `Apache-2.0` · push 2026-12-05

## Evolution and Self-Improvement

- [algorithmicsuperintelligence/openevolve](https://github.com/algorithmicsuperintelligence/openevolve) — Open-source implementation of AlphaEvolve — ⭐ 7935 · `Python` · `Apache-2.0` · push 2026-12-03

## Benchmarks and Evaluation

- [openai/mle-bench](https://github.com/openai/mle-bench) — Benchmark measuring the machine-learning engineering capability of AI agents — ⭐ 1810 · `Python` · `NOASSERTION` · push 2026-04-24
- [Future-House/LAB-Bench](https://github.com/Future-House/LAB-Bench) — Evaluation suite testing AI systems' basic biological research capability — ⭐ 136 · `Python` · `CC-BY-SA-4.0` · push 2026-10-13

## Prompts and Methodology

- [Shoko-official/Claude-Science-System-Prompts](https://github.com/Shoko-official/Claude-Science-System-Prompts) — System prompts, modular fragments and skills of the Claude Science research workbench — ⭐ 11 · `Python` · `Apache-2.0` · push 2026-08-09

## Cross-References

- [microsoft/RD-Agent](https://github.com/microsoft/RD-Agent) — Primary listing in the stocks & quantitative trading collection ([ZanePoe/awesome-quant-trading](https://github.com/ZanePoe/awesome-quant-trading)); cross-referenced here only, not listed twice.
