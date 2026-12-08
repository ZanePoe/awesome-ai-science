# Awesome AI Science [![Awesome](https://awesome.re/badge.svg)](https://github.com/sindresorhus/awesome)

> Colección de recursos de código abierto para la investigación científica automatizada por IA (v1, edición de consolidación con saldo cero de la ventana 2, 2026-11-30). Referencia de línea base: el estilo de clasificación de synthetic-sciences/openscience y lobehub/awesome-rsi (la categoría Safety se excluyó por ahora por falta de candidatos fiables en el primer lote).
> stars/licencia/idioma/fechas de push transcritos literalmente de las respuestas medidas por la REST API de GitHub/arXiv (verificación independiente de doble canal + triple comprobación del responsable; las marcas de tiempo están en la auditoría acompañante `data/catalog-audit.json`); la frase de posicionamiento de una línea toma como referencia el texto original de la description medida por la API. [Archived] = archived=true según la API, o último push anterior a 2024-11-27 (más de 2 años).
> Los metadatos de las entradas de esta lista se publican bajo CC0-1.0; cada repositorio incluido se rige por su propia licencia de código abierto.

🌐 [简体中文](../../README.md) · [English](../en/README.md) · **Español** · [Français](../fr/README.md) · [हिन्दी](../hi/README.md)
## Contenido

- [Agentes de investigación científica de extremo a extremo (AI R&D)](#agentes-de-investigación-científica-de-extremo-a-extremo-ai-rd)
- [Frameworks de ejecución y Harness](#frameworks-de-ejecución-y-harness)
- [Frameworks multiagente y orquestación](#frameworks-multiagente-y-orquestación)
- [Bibliotecas de habilidades y conocimiento procesal](#bibliotecas-de-habilidades-y-conocimiento-procesal)
- [Herramientas de literatura, datos y documentos](#herramientas-de-literatura-datos-y-documentos)
- [Evolución y auto-mejora](#evolución-y-auto-mejora)
- [Benchmarks y evaluación](#benchmarks-y-evaluación)
- [Prompts y metodología](#prompts-y-metodología)
- [Candidatos cerrados por decisión](#candidatos-cerrados-por-decisión-ventana-2-2026-11-30)

## Agentes de investigación científica de extremo a extremo (AI R&D)

- [synthetic-sciences/openscience](https://github.com/synthetic-sciences/openscience) — plataforma de trabajo de IA de código abierto para la investigación científica (referencia de línea base de este proyecto, ancla de nota del usuario): lee literatura, escribe código, ejecuta experimentos, con todo el proceso verificable — ⭐ 4468 · `TypeScript` · `Apache-2.0` · push 2026-12-03
- [SakanaAI/AI-Scientist](https://github.com/SakanaAI/AI-Scientist) — agente de descubrimiento científico abierto totalmente autónomo «The AI Scientist» — ⭐ 15072 · `Jupyter Notebook` · `NOASSERTION` · push 2025-12-19
- [SakanaAI/AI-Scientist-v2](https://github.com/SakanaAI/AI-Scientist-v2) — v2 de descubrimiento científico automático de nivel de workshop mediante búsqueda en árbol agéntica — ⭐ 7581 · `Python` · `NOASSERTION` · push 2025-12-19
- [Kaimen-Inc/Co-Scientist](https://github.com/Kaimen-Inc/Co-Scientist) — reimplementación de código abierto del Co-Scientist de Google DeepMind — ⭐ 297 · `Python` · `Apache-2.0` · push 2026-12-01

## Frameworks de ejecución y Harness

- [anomalyco/opencode](https://github.com/anomalyco/opencode) — agente de programación de código abierto (fuente espiritual aguas arriba declarada por el README de openscience) — ⭐ 230845 · `TypeScript` · `MIT` · push 2026-12-03
- [OpenHands/OpenHands](https://github.com/OpenHands/OpenHands) — plataforma de agentes de desarrollo de software impulsada por IA — ⭐ 94823 · `TypeScript` · `MIT` · push 2026-12-03
- [Significant-Gravitas/AutoGPT](https://github.com/Significant-Gravitas/AutoGPT) — proyecto visionario de agentes de IA accesibles y construibles por todos — ⭐ 188266 · `Python` · `NOASSERTION` · push 2026-12-03

## Frameworks multiagente y orquestación

- [microsoft/autogen](https://github.com/microsoft/autogen) — framework de programación agéntica de IA — ⭐ 61969 · `Python` · `CC-BY-4.0` · push 2026-11-12 **[Archived]** (archived=true según la API)
- [FoundationAgents/MetaGPT](https://github.com/FoundationAgents/MetaGPT) — framework multiagente «First AI Software Company» — ⭐ 71567 · `Python` · `MIT` · push 2026-01-21
- [OpenBMB/ChatDev](https://github.com/OpenBMB/ChatDev) — ChatDev 2.0: desarrollo de software impulsado por la colaboración multiagente de LLM — ⭐ 34921 · `Python` · `Apache-2.0` · push 2026-11-06

## Bibliotecas de habilidades y conocimiento procesal

- [K-Dense-AI/scientific-agent-skills](https://github.com/K-Dense-AI/scientific-agent-skills) — biblioteca de habilidades para agentes de investigación científica (autodeclarada: 177 habilidades verificadas + 100+ bases de datos científicas), paper acompañante arXiv:[2609.00065](https://arxiv.org/abs/2609.00065) (companion paper, verificación de doble canal consistente, las dos entidades cuentan una sola vez) — ⭐ 59447 · `Python` · `MIT` · push 2026-11-30
- [K-Dense-AI/claude-scientific-writer](https://github.com/K-Dense-AI/claude-scientific-writer) — herramienta de escritura científica de propósito general — ⭐ 2621 · `Python` · `MIT` · push 2026-11-11
- [Orchestra-Research/AI-Research-SKILLs](https://github.com/Orchestra-Research/AI-Research-SKILLs) — biblioteca de habilidades de investigación de IA para cualquier modelo de IA (idioma principal medido: TeX) — ⭐ 14994 · `TeX` · `MIT` · push 2026-10-11
- [huggingface/skills](https://github.com/huggingface/skills) — biblioteca de habilidades que entrega a los agentes las capacidades del ecosistema Hugging Face — ⭐ 11469 · `Python` · `Apache-2.0` · push 2026-12-02
- [anthropics/skills](https://github.com/anthropics/skills) — repositorio público oficial de Agent Skills — ⭐ 203965 · `Python` · `Anthropic-terms` (license null según medición de la API) · push 2026-12-03
- [NVIDIA-BioNeMo/bionemo-agent-toolkit](https://github.com/NVIDIA-BioNeMo/bionemo-agent-toolkit) — convierte agentes en expertos en ciencias de la vida mediante habilidades BioNeMo (habilidades CC-BY-4.0 / código Apache-2.0, NOASSERTION verificado por la API) — ⭐ 517 · `HTML` · `CC-BY-4.0/Apache-2.0` · push 2026-12-03
- [O0000-code/meta-analysis-skill](https://github.com/O0000-code/meta-analysis-skill) — paquete de habilidades de flujo de investigación para revisiones sistemáticas y metaanálisis de calidad de publicación, invocable por cualquier agente que soporte SKILL.md (Claude Code / Codex, etc.); medición dentro del repositorio: 5 SKILL.md + 18 scripts en R (cálculos de banderas rojas con metafor/psychmeta/metaSEM, entre otros), compuerta de firma humana y metodología PRISMA 2020/GRADE/AMSTAR 2 — ⭐ 15 · `HTML` · `NOASSERTION` (doble licencia medida en el repositorio: código PolyForm Noncommercial 1.0.0 + documentación CC BY-NC-SA 4.0, **ambas no comerciales**) · push 2026-07-07

## Herramientas de literatura, datos y documentos

- [Future-House/paper-qa](https://github.com/Future-House/paper-qa) — preguntas y respuestas RAG con citas de alta precisión para documentos científicos — ⭐ 9734 · `Python` · `Apache-2.0` · push 2026-11-30
- [microsoft/markitdown](https://github.com/microsoft/markitdown) — herramienta de Python para convertir archivos y documentos de Office a Markdown — ⭐ 199648 · `Python` · `MIT` · push 2026-12-03
- [google-deepmind/formal-papers](https://github.com/google-deepmind/formal-papers) — colección de papers de matemáticas/CS formalizados y verificables por máquina en Lean 4 publicada por Google DeepMind + biblioteca pública de teoremas PaperLib (las pruebas las genera una IA y las comprueba el kernel de Lean; la declaración oficial Expect Mistakes advierte que definiciones/propuestas aún podrían estar mal enunciadas; los 42 subrepositorios por época no son submódulos de git; las normas del flujo de trabajo del agente están en AGENTS.md/.agents, no en una cadena de herramientas invocable) — ⭐ 1128 · `Lean` · `Apache-2.0` · push 2026-12-05

## Evolución y auto-mejora

- [algorithmicsuperintelligence/openevolve](https://github.com/algorithmicsuperintelligence/openevolve) — implementación de código abierto de AlphaEvolve — ⭐ 7935 · `Python` · `Apache-2.0` · push 2026-12-03

## Benchmarks y evaluación

- [openai/mle-bench](https://github.com/openai/mle-bench) — benchmark que mide la capacidad de ingeniería de machine learning de los agentes de IA — ⭐ 1810 · `Python` · `NOASSERTION` · push 2026-04-24
- [Future-House/LAB-Bench](https://github.com/Future-House/LAB-Bench) — conjunto de evaluación de sistemas de IA para capacidades de investigación básica en biología — ⭐ 136 · `Python` · `CC-BY-SA-4.0` · push 2026-10-13

## Prompts y metodología

- [Shoko-official/Claude-Science-System-Prompts](https://github.com/Shoko-official/Claude-Science-System-Prompts) — prompts de sistema, fragmentos modulares y habilidades del workspace de investigación científica Claude Science — ⭐ 11 · `Python` · `Apache-2.0` · push 2026-08-09

## Referencias cruzadas

- [microsoft/RD-Agent](https://github.com/microsoft/RD-Agent) — catalogado principalmente en la colección de acciones y trading cuantitativo ([ZanePoe/awesome-quant-trading](https://github.com/ZanePoe/awesome-quant-trading)); aquí solo figura como referencia cruzada, sin duplicar la entrada.

## Candidatos cerrados por decisión (ventana 2, 2026-11-30)

Los siguientes candidatos arrojaron coincidencias de búsqueda ese día pero no completaron la verificación de atribución oficial; el 2026-11-30, en la ventana 2, fueron revisados en su totalidad y descartados/cerrados, y no cuentan como entradas incluidas (ver la sección `window2_20261130` de `data/catalog-audit.json`):

- gaia-benchmark/GAIA — benchmark general de asistentes de IA → **descartado y cerrado**: la prueba directa al API core de GitHub devolvió 404 (coincidencia byte a byte por doble canal + tercer canal del responsable); GitHub no tiene ese repositorio.
- Repositorio oficial de ChemCrow → **descartado y cerrado** (único caso con discrepancia, resuelto según el criterio de atribución preestablecido en la instantánea): el principal resultado, ur-whitelab/chemcrow-public, es el repositorio de un laboratorio tercero (971★/MIT/Python/push 2024-12-19, owner medido: organización White Laboratory), no cumple el criterio de afiliación institucional del paper; entre los 10 primeros resultados no hubo ningún candidato que cumpliera el criterio.
- Repositorio oficial de SCIM (alan-turing-institute) → **descartado y cerrado**: prueba directa 404 y búsqueda con 0 coincidencias, sin candidatos de atribución oficial (doble canal consistente).

## Notas de mantenimiento

- Hasta la ventana 2: en total **22 entradas incluidas + 1 referencia cruzada + 0 pendientes de verificación** (las 3 pendientes originales se descartaron y cerraron el 2026-11-30); ninguna entrada activó la determinación de línea temporal [Archived] de «push anterior a hace 2 años», y solo microsoft/autogen está marcado por archived=true según la API.
- Primera inspección del 2026-12-04: pruebas directas al API core de GitHub 23/23 todas 200 (incluido el repositorio de la referencia cruzada RD-Agent), 0 enlaces muertos, archived=true solo en microsoft/autogen (se mantiene la marca existente); las estrellas/fechas de push del README se actualizaron mecánicamente según la medición real en 19 líneas, con 3 líneas de deriva cero; los detalles y los sha256 de las respuestas por repositorio están en la sección `patrol_20261204` de `data/catalog-audit.json`.
- 2026-12-07: el usuario designó directamente 2 entradas nuevas (O0000-code/meta-analysis-skill, google-deepmind/formal-papers); total actual **24 entradas incluidas + 1 referencia cruzada + 0 pendientes de verificación**; ambas verificadas con medición real por doble canal (API core + árbol de directorios) (ver la sección `user_designated_20261207` de `data/catalog-audit.json`); sin nuevos [Archived].
- Método de verificación: comparación cruzada entre el canal del analista de investigación, el canal del revisor independiente y el canal del responsable; la desviación de ±1~6 estrellas entre canales es deriva natural por el intervalo de captura (detalles en la auditoría), no un error de transcripción.
- El esqueleto de clasificación se recortó de la estructura de referencia de lobehub/awesome-rsi para el dominio AISCI; la categoría Safety queda vacante por ahora al no haber candidatos fiables en el primer lote.
