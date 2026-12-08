# Awesome AI Science [![Awesome](https://awesome.re/badge.svg)](https://github.com/sindresorhus/awesome)

> Recueil de ressources open source sur la recherche scientifique automatisée par IA (v1, version d'intégration « remise à zéro » de la fenêtre 2, 2026-11-30). Référence de base : synthetic-sciences/openscience et le style de catégorisation de lobehub/awesome-rsi (la catégorie Safety a été retirée provisoirement faute de candidats fiables dans le premier lot).
> Les champs stars/licence/langage/dates de push sont transcrits mot pour mot depuis les réponses réellement mesurées de l'API REST GitHub/arXiv (double canal de vérification indépendant + troisième contrôle du responsable, horodatages dans l'audit compagnon `data/catalog-audit.json`) ; la position en une phrase suit le texte original mesuré du champ description de l'API. [Archived] = API archived=true ou dernier push antérieur au 2024-11-27 (plus de 2 ans).
> Les métadonnées des entrées de cette liste sont publiées sous CC0-1.0 ; chaque dépôt inclus suit sa propre licence open source.

🌐 [简体中文](../../README.md) · [English](../en/README.md) · [Español](../es/README.md) · **Français** · [हिन्दी](../hi/README.md)

## Sommaire

- [Agents scientifiques de bout en bout (IA R&D)](#agents-scientifiques-de-bout-en-bout-ia-rd)
- [Cadres d'exécution et Harness](#cadres-dexécution-et-harness)
- [Cadres multi-agents et ordonnancement](#cadres-multi-agents-et-ordonnancement)
- [Bibliothèques de compétences et connaissances procédurales](#bibliothèques-de-compétences-et-connaissances-procédurales)
- [Outils pour la littérature, les données et les documents](#outils-pour-la-littérature-les-données-et-les-documents)
- [Évolution et auto-amélioration](#évolution-et-auto-amélioration)
- [Benchmarks et évaluation](#benchmarks-et-évaluation)
- [Prompts et méthodologie](#prompts-et-méthodologie)
- [Candidats fermés après arbitrage (fenêtre 2, 2026-11-30)](#candidats-fermés-après-arbitrage-fenêtre-2-2026-11-30)

## Agents scientifiques de bout en bout (IA R&D)

- [synthetic-sciences/openscience](https://github.com/synthetic-sciences/openscience) — Espace de travail IA open source pour la recherche scientifique (référence de base de ce projet, ancre de la note utilisateur) : lit la littérature, écrit du code, exécute des expériences, avec traçabilité complète de bout en bout — ⭐ 4468 · `TypeScript` · `Apache-2.0` · push 2026-12-03
- [SakanaAI/AI-Scientist](https://github.com/SakanaAI/AI-Scientist) — Agent de découverte scientifique ouverte entièrement automatique « The AI Scientist » — ⭐ 15072 · `Jupyter Notebook` · `NOASSERTION` · push 2025-12-19
- [SakanaAI/AI-Scientist-v2](https://github.com/SakanaAI/AI-Scientist-v2) — v2 atteignant une découverte scientifique automatisée de niveau atelier grâce à la recherche arborescente d'agents — ⭐ 7581 · `Python` · `NOASSERTION` · push 2025-12-19
- [Kaimen-Inc/Co-Scientist](https://github.com/Kaimen-Inc/Co-Scientist) — Réimplémentation open source de Google DeepMind Co-Scientist — ⭐ 297 · `Python` · `Apache-2.0` · push 2026-12-01

## Cadres d'exécution et Harness

- [anomalyco/opencode](https://github.com/anomalyco/opencode) — Agent de codage open source (source d'inspiration amont déclarée par le README d'openscience) — ⭐ 230845 · `TypeScript` · `MIT` · push 2026-12-03
- [OpenHands/OpenHands](https://github.com/OpenHands/OpenHands) — Plateforme d'agents de développement logiciel pilotés par IA — ⭐ 94823 · `TypeScript` · `MIT` · push 2026-12-03
- [Significant-Gravitas/AutoGPT](https://github.com/Significant-Gravitas/AutoGPT) — Projet visionnaire visant à rendre les agents IA accessibles et construisibles par tous — ⭐ 188266 · `Python` · `NOASSERTION` · push 2026-12-03

## Cadres multi-agents et ordonnancement

- [microsoft/autogen](https://github.com/microsoft/autogen) — Framework de programmation agentique IA — ⭐ 61969 · `Python` · `CC-BY-4.0` · push 2026-11-12 **[Archived]** (API archived=true)
- [FoundationAgents/MetaGPT](https://github.com/FoundationAgents/MetaGPT) — Framework multi-agents « First AI Software Company » — ⭐ 71567 · `Python` · `MIT` · push 2026-01-21
- [OpenBMB/ChatDev](https://github.com/OpenBMB/ChatDev) — ChatDev 2.0 : développement logiciel piloté par la collaboration multi-agents LLM — ⭐ 34921 · `Python` · `Apache-2.0` · push 2026-11-06

## Bibliothèques de compétences et connaissances procédurales

- [K-Dense-AI/scientific-agent-skills](https://github.com/K-Dense-AI/scientific-agent-skills) — Bibliothèque de compétences pour agents scientifiques (auto-déclare 177 compétences validées + 100+ bases de données scientifiques), article compagnon arXiv:[2609.00065](https://arxiv.org/abs/2609.00065) (companion paper, double canal de vérification concordant, les deux entités ne comptent qu'une seule fois) — ⭐ 59447 · `Python` · `MIT` · push 2026-11-30
- [K-Dense-AI/claude-scientific-writer](https://github.com/K-Dense-AI/claude-scientific-writer) — Outil généraliste de rédaction scientifique — ⭐ 2621 · `Python` · `MIT` · push 2026-11-11
- [Orchestra-Research/AI-Research-SKILLs](https://github.com/Orchestra-Research/AI-Research-SKILLs) — Bibliothèque de compétences de recherche scientifique IA pour tout modèle IA (langage principal mesuré TeX) — ⭐ 14994 · `TeX` · `MIT` · push 2026-10-11
- [huggingface/skills](https://github.com/huggingface/skills) — Bibliothèque de compétences qui met les capacités de l'écosystème Hugging Face à disposition des agents — ⭐ 11469 · `Python` · `Apache-2.0` · push 2026-12-02
- [anthropics/skills](https://github.com/anthropics/skills) — Dépôt public officiel des Agent Skills — ⭐ 203965 · `Python` · `Anthropic-terms` (license mesurée null via l'API) · push 2026-12-03
- [NVIDIA-BioNeMo/bionemo-agent-toolkit](https://github.com/NVIDIA-BioNeMo/bionemo-agent-toolkit) — Transforme les agents en experts des sciences de la vie grâce aux compétences BioNeMo (compétences CC-BY-4.0 / code Apache-2.0, NOASSERTION mesuré via l'API) — ⭐ 517 · `HTML` · `CC-BY-4.0/Apache-2.0` · push 2026-12-03
- [O0000-code/meta-analysis-skill](https://github.com/O0000-code/meta-analysis-skill) — Pack de compétences de flux de recherche pour revues systématiques et méta-analyses de niveau publication, appelable par tout agent compatible SKILL.md (Claude Code / Codex, etc.) ; mesuré dans le dépôt : 5 SKILL.md + 18 scripts R (calculs d'alerte rouge via metafor/psychmeta/metaSEM, etc.), portails de validation humaine et méthodologie PRISMA 2020/GRADE/AMSTAR 2 — ⭐ 15 · `HTML` · `NOASSERTION` (double licence mesurée dans le dépôt : code PolyForm Noncommercial 1.0.0 + documentation CC BY-NC-SA 4.0, **ni l'une ni l'autre sous licence commerciale**) · push 2026-07-07

## Outils pour la littérature, les données et les documents

- [Future-House/paper-qa](https://github.com/Future-House/paper-qa) — Question-réponse RAG à haute précision avec citations pour documents scientifiques — ⭐ 9734 · `Python` · `Apache-2.0` · push 2026-11-30
- [microsoft/markitdown](https://github.com/microsoft/markitdown) — Outil Python convertissant fichiers et documents Office en Markdown — ⭐ 199648 · `Python` · `MIT` · push 2026-12-03
- [google-deepmind/formal-papers](https://github.com/google-deepmind/formal-papers) — Collection Google DeepMind open source de formalisation Lean 4 de mathématiques/informatique (articles vérifiables par machine) + bibliothèque publique de théorèmes PaperLib (preuves générées par IA puis vérifiées par le noyau Lean ; la déclaration officielle Expect Mistakes définit que définitions/propositions peuvent rester erronées ; les 42 sous-dépôts temporels ne sont pas des sous-modules git ; la norme de workflow agent figure dans AGENTS.md/.agents plutôt que dans une toolchain appelable) — ⭐ 1128 · `Lean` · `Apache-2.0` · push 2026-12-05

## Évolution et auto-amélioration

- [algorithmicsuperintelligence/openevolve](https://github.com/algorithmicsuperintelligence/openevolve) — Implémentation open source d'AlphaEvolve — ⭐ 7935 · `Python` · `Apache-2.0` · push 2026-12-03

## Benchmarks et évaluation

- [openai/mle-bench](https://github.com/openai/mle-bench) — Benchmark mesurant la capacité d'ingénierie machine learning des agents IA — ⭐ 1810 · `Python` · `NOASSERTION` · push 2026-04-24
- [Future-House/LAB-Bench](https://github.com/Future-House/LAB-Bench) — Ensemble d'évaluation de systèmes IA pour les capacités de recherche biologique fondamentale — ⭐ 136 · `Python` · `CC-BY-SA-4.0` · push 2026-10-13

## Prompts et méthodologie

- [Shoko-official/Claude-Science-System-Prompts](https://github.com/Shoko-official/Claude-Science-System-Prompts) — Prompts système, fragments modulaires et compétences de l'espace de travail scientifique Claude Science — ⭐ 11 · `Python` · `Apache-2.0` · push 2026-08-09

## Références croisées

- [microsoft/RD-Agent](https://github.com/microsoft/RD-Agent) — Classé principalement dans la liste dédiée aux actions et au trading quantitatif ([ZanePoe/awesome-quant-trading](https://github.com/ZanePoe/awesome-quant-trading)), cité ici uniquement en référence croisée, sans doublon d'inclusion.

## Candidats fermés après arbitrage (fenêtre 2, 2026-11-30)

Les candidats ci-dessous ont été touchés par la recherche le jour même mais n'avaient pas terminé la vérification de l'attribution officielle ; ils ont tous été revérifiés et fermés par retrait lors de la fenêtre 2 le 2026-11-30, et ne sont pas comptés comme entrées incluses (voir la section `window2_20261130` de `data/catalog-audit.json`) :

- gaia-benchmark/GAIA — benchmark d'assistants IA généralistes → **fermé par retrait** : test direct de l'API cœur GitHub 404 (double canal identique octet pour octet + troisième canal du responsable), ce dépôt n'existe pas sur GitHub.
- Dépôt officiel ChemCrow → **fermé par retrait** (seul item divergent, tranché selon le critère d'attribution prédéfini de l'instantané) : le premier résultat ur-whitelab/chemcrow-public est le dépôt d'un laboratoire tiers (971★/MIT/Python/push 2024-12-19, owner mesuré comme appartenant à l'organisation White Laboratory), ne satisfait pas le critère d'attribution institutionnelle de l'article ; aucun candidat conforme parmi les 10 premiers résultats.
- Dépôt officiel SCIM (alan-turing-institute) → **fermé par retrait** : test direct 404, recherche 0 résultat, aucun candidat d'attribution officielle (double canal concordant).

## Notes de maintenance

- À la fenêtre 2 : **22 entrées incluses + 1 référence croisée + 0 à vérifier** (les 3 candidates à vérifier initiales ont été retirées et fermées le 2026-11-30) ; aucune entrée ne déclenche le jugement temporel [Archived] « push antérieur à 2 ans », seul microsoft/autogen est annoté car API archived=true.
- Première patrouille 2026-12-04 : API cœur GitHub testée en direct 23/23 toutes 200 (y compris le dépôt de référence croisée RD-Agent), 0 lien mort, API archived=true uniquement pour microsoft/autogen (annotation existante maintenue) ; étoiles/dates de push du README rafraîchies mécaniquement d'après les mesures sur 19 lignes, 3 lignes sans aucune dérive ; détails et sha256 des réponses par dépôt dans la section `patrol_20261204` de `data/catalog-audit.json`.
- 2026-12-07 ajout de 2 entrées sur désignation directe de l'utilisateur (O0000-code/meta-analysis-skill, google-deepmind/formal-papers), total actuel **24 entrées incluses + 1 référence croisée + 0 à vérifier** ; les deux ont été testées via double canal API cœur + arborescence du dépôt (voir la section `user_designated_20261207` de `data/catalog-audit.json`), aucun nouveau [Archived].
- Méthode de vérification : canal analyste de recherche + canal examinateur indépendant + canal du responsable, recoupés en croisé ; les écarts de stars ±1~6 entre canaux sont des dérives naturelles liées à l'intervalle de collecte (détails dans l'audit), et non des erreurs de transcription.
- L'ossature de catégorisation est adaptée de la structure de référence lobehub/awesome-rsi en la taillant pour le domaine AISCI ; la catégorie Safety reste provisoirement vacante, faute de candidats fiables dans le premier lot.
