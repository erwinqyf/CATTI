# CATTI Practice Platform · CATTI 二级笔译 AI 辅导

A personal, browser-based CATTI Level 2 translation practice platform: AI-generated exam passages, timed practice, auto-scoring with explanations, mistake tracking and knowledge-point extraction.

![CATTI Practice Platform](docs/preview.png)

**Author:** [Yanfeng Qian · github.com/erwinqyf](https://github.com/erwinqyf)

**Deployment:** self-hosted since May 2026. <!-- Add the public live demo URL here when available -->

> Personal project. API keys are not included in this repository; bring your own key in the settings panel.

## Features

- **Two practice modes** — practice mode and timed exam mode
- **Smart question generation** — multiple topics (economics, society, technology, culture) and language directions
- **AI scoring & explanations** — prompt separation: generation and evaluation use separate prompts and models; side-by-side comparison with the reference translation and CATTI-style scoring notes
- **Multi-LLM adapter** — one interface across 5 providers, including DeepSeek and Kimi; switch model per stage (generation / evaluation)
- **Mistake book** — save questions from grading results, track weaknesses, review by terminology, sentence patterns and highlights
- **Knowledge-point extraction** — automatic extraction of terms, sentence patterns and expressions from reference translations
- **Local persistence** — practice records and scoring history are stored in the browser via `localStorage`

## Tech stack

- Vanilla JavaScript SPA (HTML + CSS + JS), no build step
- `localStorage` for local history and mistake book
- OpenAI-compatible APIs for DeepSeek, Kimi, Qwen/DashScope, Zhipu and other providers
- Optional PHP backend (`php-app/`) for deployment

## Prompt design

- [`prompt_for_generation.md`](prompt_for_generation.md) — question generation
- [`prompt_for_evaluation.md`](prompt_for_evaluation.md) — scoring, explanation and knowledge-point extraction

## Changelog

### 260519
- added model customization feature

### 260518
- published on the internet

### 260507 Update
- fixed api return message: message.content before message.reasoning_content

### 260427 Update
- Updated new DeepSeek models (DeepSeek-V4-Flash and DeepSeek-V4-Pro)
- Added thinking and non-thinking

### 260423 Update
- added color mark in **错题集**
- happy every day, except for CATTI

### 260417 Update
- added **错题集** (Mistakes Collection) - track weaknesses and review later
- improved **批改 prompt** - added comparative analysis requirements
- added **对照格式显示** (Comparative Display) - side-by-side user vs reference translation with CATTI scoring explanations
- added **知识点自动提取** (Auto Knowledge Extraction) - term compilation, sentence patterns, expressions from reference translations
- enhanced **批改历史** - added delete button for individual records
- improved **错题集联动** - one-click add from grading results, organized by terminology, sentence patterns, highlights

### 260415 Update
- added exam mode
- added more topics
- split source frame into 2 parts and optimized prompt to better fit CATTI requirements

### 260414 Update
- separated prompts for generation and evaluation (context length)
- added trackable function on tested practice
- added language pair selection button

### 260413 Initial update
- first version of CATTI practice platform: source text generation and target text evaluation
