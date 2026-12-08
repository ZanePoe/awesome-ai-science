# Awesome AI Science [![Awesome](https://awesome.re/badge.svg)](https://github.com/sindresorhus/awesome)

> AI 自动化科学研究开源资源合集（v1，2026-11-30 窗口2清零整合版）。基线参考：synthetic-sciences/openscience 与 lobehub/awesome-rsi 分类风格（Safety 类因首批无可靠候选暂裁除）。
> stars/license/语言/推送日期逐字转录自 GitHub/arXiv REST API 实测响应（双通道独立核验 + 负责人三检，时间戳见 companion audit `data/catalog-audit.json`）；一句话定位以 API description 实测原文为准。[Archived] = API archived=true 或最近 push 早于 2024-11-27（超过 2 年）。
> 本清单条目元数据采用 CC0-1.0 发布，各收录仓库遵循其自身开源协议。

🌐 **简体中文** · [English](locales/en/README.md) · [Español](locales/es/README.md) · [Français](locales/fr/README.md) · [हिन्दी](locales/hi/README.md)
## Contents

- [端到端科研代理（AI R&D）](#端到端科研代理ai-rd)
- [执行框架与 Harness](#执行框架与-harness)
- [多智能体框架与编排](#多智能体框架与编排)
- [技能库与流程性知识](#技能库与流程性知识)
- [文献、数据与文档工具](#文献数据与文档工具)
- [进化与自我改进](#进化与自我改进)
- [基准与评测](#基准与评测)
- [提示词与方法论](#提示词与方法论)
- [已裁决关闭的候选](#已裁决关闭的候选窗口22026-11-30)

## 端到端科研代理（AI R&D）

- [synthetic-sciences/openscience](https://github.com/synthetic-sciences/openscience) — 面向科学研究的开源 AI 工作台（本项目基线参考、用户便签锚点），读文献、写代码、跑实验、全程可查 — ⭐ 4468 · `TypeScript` · `Apache-2.0` · push 2026-12-03
- [SakanaAI/AI-Scientist](https://github.com/SakanaAI/AI-Scientist) — 全自动开放式科学发现代理「The AI Scientist」 — ⭐ 15072 · `Jupyter Notebook` · `NOASSERTION` · push 2025-12-19
- [SakanaAI/AI-Scientist-v2](https://github.com/SakanaAI/AI-Scientist-v2) — 通过代理树搜索实现工作坊级自动科学发现的 v2 — ⭐ 7581 · `Python` · `NOASSERTION` · push 2025-12-19
- [Kaimen-Inc/Co-Scientist](https://github.com/Kaimen-Inc/Co-Scientist) — Google DeepMind Co-Scientist 的开源重实现 — ⭐ 297 · `Python` · `Apache-2.0` · push 2026-12-01

## 执行框架与 Harness

- [anomalyco/opencode](https://github.com/anomalyco/opencode) — 开源编码代理（openscience README 声明的上游精神源头） — ⭐ 230845 · `TypeScript` · `MIT` · push 2026-12-03
- [OpenHands/OpenHands](https://github.com/OpenHands/OpenHands) — AI 驱动软件开发代理平台 — ⭐ 94823 · `TypeScript` · `MIT` · push 2026-12-03
- [Significant-Gravitas/AutoGPT](https://github.com/Significant-Gravitas/AutoGPT) — 让所有人可用可构建的 AI 代理愿景项目 — ⭐ 188266 · `Python` · `NOASSERTION` · push 2026-12-03

## 多智能体框架与编排

- [microsoft/autogen](https://github.com/microsoft/autogen) — agentic AI 编程框架 — ⭐ 61969 · `Python` · `CC-BY-4.0` · push 2026-11-12 **[Archived]**（API archived=true）
- [FoundationAgents/MetaGPT](https://github.com/FoundationAgents/MetaGPT) — 多智能体框架「First AI Software Company」 — ⭐ 71567 · `Python` · `MIT` · push 2026-01-21
- [OpenBMB/ChatDev](https://github.com/OpenBMB/ChatDev) — ChatDev 2.0：LLM 多智能体协作驱动软件开发 — ⭐ 34921 · `Python` · `Apache-2.0` · push 2026-11-06

## 技能库与流程性知识

- [K-Dense-AI/scientific-agent-skills](https://github.com/K-Dense-AI/scientific-agent-skills) — 面向科研代理的技能库（自称 177 个已验证技能 + 100+ 科学数据库），配套论文 arXiv:[2609.00065](https://arxiv.org/abs/2609.00065)（companion paper，双通道核验一致，二实体只计一条） — ⭐ 59447 · `Python` · `MIT` · push 2026-11-30
- [K-Dense-AI/claude-scientific-writer](https://github.com/K-Dense-AI/claude-scientific-writer) — 通用科学写作工具 — ⭐ 2621 · `Python` · `MIT` · push 2026-11-11
- [Orchestra-Research/AI-Research-SKILLs](https://github.com/Orchestra-Research/AI-Research-SKILLs) — 面向任意 AI 模型的 AI 科研技能库（主语言实测 TeX） — ⭐ 14994 · `TeX` · `MIT` · push 2026-10-11
- [huggingface/skills](https://github.com/huggingface/skills) — 把 Hugging Face 生态能力交给代理的技能库 — ⭐ 11469 · `Python` · `Apache-2.0` · push 2026-12-02
- [anthropics/skills](https://github.com/anthropics/skills) — Agent Skills 官方公共仓库 — ⭐ 203965 · `Python` · `Anthropic-terms`（API 实测 license 为 null） · push 2026-12-03
- [NVIDIA-BioNeMo/bionemo-agent-toolkit](https://github.com/NVIDIA-BioNeMo/bionemo-agent-toolkit) — 用 BioNeMo 技能把代理变成生命科学专家（CC-BY-4.0 技能 / Apache-2.0 代码，API 实测 NOASSERTION） — ⭐ 517 · `HTML` · `CC-BY-4.0/Apache-2.0` · push 2026-12-03
- [O0000-code/meta-analysis-skill](https://github.com/O0000-code/meta-analysis-skill) — 出版级系统综述与 Meta 分析科研流程技能包，可被任意 SKILL.md 代理（Claude Code / Codex 等）调用；仓内实测 5 个 SKILL.md + 18 个 R 脚本（metafor/psychmeta/metaSEM 等红灯计算），人签核闸门与 PRISMA 2020/GRADE/AMSTAR 2 方法论 — ⭐ 15 · `HTML` · `NOASSERTION`（仓内实测双许可：代码 PolyForm Noncommercial 1.0.0 + 文档 CC BY-NC-SA 4.0，**均非商用**） · push 2026-07-07

## 文献、数据与文档工具

- [Future-House/paper-qa](https://github.com/Future-House/paper-qa) — 面向科学文档的高精度引用式 RAG 问答 — ⭐ 9734 · `Python` · `Apache-2.0` · push 2026-11-30
- [microsoft/markitdown](https://github.com/microsoft/markitdown) — 把文件与 Office 文档转 Markdown 的 Python 工具 — ⭐ 199648 · `Python` · `MIT` · push 2026-12-03
- [google-deepmind/formal-papers](https://github.com/google-deepmind/formal-papers) — Google DeepMind 开源的 Lean 4 机器可检验数学/CS 论文形式化合集 + PaperLib 公共定理库（证明由 AI 生成并经 Lean kernel 核对，官方 Expect Mistakes 声明定义/命题仍可能误述；42 个年代子仓非 git submodule；agent 工作流规范在 AGENTS.md/.agents 而非可调用工具链） — ⭐ 1128 · `Lean` · `Apache-2.0` · push 2026-12-05

## 进化与自我改进

- [algorithmicsuperintelligence/openevolve](https://github.com/algorithmicsuperintelligence/openevolve) — AlphaEvolve 的开源实现 — ⭐ 7935 · `Python` · `Apache-2.0` · push 2026-12-03

## 基准与评测

- [openai/mle-bench](https://github.com/openai/mle-bench) — 衡量 AI 代理机器学习工程能力的基准 — ⭐ 1810 · `Python` · `NOASSERTION` · push 2026-04-24
- [Future-House/LAB-Bench](https://github.com/Future-House/LAB-Bench) — 评测生物学基础研究能力的 AI 系统评测集 — ⭐ 136 · `Python` · `CC-BY-SA-4.0` · push 2026-10-13

## 提示词与方法论

- [Shoko-official/Claude-Science-System-Prompts](https://github.com/Shoko-official/Claude-Science-System-Prompts) — Claude Science 科研工作台的系统提示词、模块片段与技能 — ⭐ 11 · `Python` · `Apache-2.0` · push 2026-08-09

## 交叉引用

- [microsoft/RD-Agent](https://github.com/microsoft/RD-Agent) — 主分类收录于股票与量化交易合集（[ZanePoe/awesome-quant-trading](https://github.com/ZanePoe/awesome-quant-trading)），此处仅交叉引用不重复收录。

## 已裁决关闭的候选（窗口2，2026-11-30）

以下候选当日搜索命中但未完成官方归属核验，已于 2026-11-30 窗口 2 全部复核并剔除关闭，不计入收录条目（详见 `data/catalog-audit.json` 的 `window2_20261130` 节）：

- gaia-benchmark/GAIA — 通用 AI 助理基准 → **剔除关闭**：GitHub 核心 API 直测 404（双通道逐字节一致＋负责人第三通道），GitHub 无该仓。
- ChemCrow 官方仓库 → **剔除关闭**（唯一分歧项，按快照预设归属标准裁定）：top 命中 ur-whitelab/chemcrow-public 为第三方实验室仓（971★/MIT/Python/push 2024-12-19，owner 实测 White Laboratory 组织），不满足论文机构归属标准，前 10 命中无满足标准候选。
- SCIM 官方仓库（alan-turing-institute） → **剔除关闭**：直测 404、搜索 0 命中，无官方归属候选（双通道一致）。

## 维护说明

- 截至窗口 2：共 **22 条收录 + 1 交叉引用 + 0 待核验**（原 3 条待核验已于 2026-11-30 剔除关闭）；无条目触发「push 早于 2 年」的 [Archived] 时间线判定，仅 microsoft/autogen 因 API archived=true 标注。
- 2026-12-04 首巡检：GitHub 核心 API 直测 23/23 全部 200（含 RD-Agent 交叉引用仓），死链 0、API archived=true 仅 microsoft/autogen（维持既有标注）；README 星标/推送日期按实测机械刷新 19 行、3 行零漂移，明细与逐仓响应 sha256 见 `data/catalog-audit.json` 的 `patrol_20261204` 节。
- 2026-12-07 用户直接指定新增 2 条（O0000-code/meta-analysis-skill、google-deepmind/formal-papers），现共 **24 条收录 + 1 交叉引用 + 0 待核验**；两条均经核心 API + 目录树双通道实测（详见 `data/catalog-audit.json` 的 `user_designated_20261207` 节），无新增 [Archived]。
- 核验方法：研究分析员通道 + 独立审查员通道 + 负责人通道交叉比对；stars 跨通道 ±1~6 为抓取间隔自然漂移（明细见 audit），非转录错误。
- 分类骨架按 AISCI 领域裁剪自 lobehub/awesome-rsi 参考结构，Safety 类首批无可靠候选暂空缺。
