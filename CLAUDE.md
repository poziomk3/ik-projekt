# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project status

Early-stage university project for the course *Interfejsy konwersacyjne* (conversational interfaces), done by Karol Zając and Kacper Tomczyk. The repository currently contains **no code, build system, or tests** — only `polecenie.md` (the assignment brief). Do not invent build/test commands; add them to this file once a stack is chosen.

## Assignment requirements

- The project spans **7 class sessions**; `polecenie.md` is incomplete and is being updated incrementally by the instructors/students as stages are announced. Re-read it at the start of each session — it is the source of truth for deliverables.
- Currently defined: **Stage 1 — problem analysis and requirements** (final approval of the concept). Tasks: choose topic and goal of the interface, define target group and user needs, analyse existing solutions and available technologies, define functional scope and requirements, define main usage scenarios. Deliverable: concept description, functional requirements, preliminary list of usage scenarios.
- **Stage 2 — interaction and dialogue design**: interaction model, dialogue flow and utterance structure, user intents and required information (slots), handling of errors/ambiguity/exceptional situations, interface prototype and sample dialogues. Deliverable: dialogue design, conversation scenarios, interface mockup, short presentation.
- Graded checkpoints (from `../IK-TTS/warunki zaliczenia.md`): Stage I 03.12, Stage II 17.12, Stage III 14.01, final version 28.01.27 (with a live demo). Each stage needs a short presentation and an incremental report.
- Mandatory technical elements: **TTS** (text-to-speech), **STT** (speech-to-text), and a **conversational interface** that solves a concrete problem. A **RAG** component is expected to be useful.

## Direction

Chosen topic (draft, pending instructor approval): a **voice advisor for selecting smart-home hardware, in Polish** — multi-turn dialogue gathering requirements (flat size, budget, ecosystem), RAG over a knowledge base of products/standards (Zigbee, Matter, Thread, Z-Wave, Wi-Fi), compatibility checks, and recommendation of a device set. Controlling real devices via Home Assistant is an optional extension. Stage reports: `raport-etap1.md`, `raport-etap2.md` (dialogue design: frame-based slot filling with mixed initiative, 6 dialogue phases, intent and slot tables, error handling incl. section 5.5 on returning customers with complaints — hybrid: hard handoff gates, otherwise ≤3 diagnostic questions before any new recommendation; 9 annotated sample dialogues; new requirements F11–F13). `makieta/index.html` is a static, offline clickable mockup that replays those dialogues (`?scenariusz=N&krok=K` fast-forwards, `&bez-nlu` hides annotations); keep its scenarios in sync with chapter 6 of `raport-etap2.md`. `prezentacja-etap2.pptx` is built on the PWr template (`../IK-TTS/pwr template.potx`); its speaker script lives both in the slide notes and in `prezentacja-etap2-skrypt.md` (keep them identical). The instructor does not want text-input fields: the mockup has no text box (user lines are replayed by clicking the mic, the next-line bubble or quick-reply chips), and the fallback when STT fails is choosing from on-screen buttons. The assistant persona is "Iskra" and uses feminine verb forms, matching the Piper `pl_PL-gosia-medium` voice chosen in exercise 2. The tech stack (STT/TTS/LLM/vector DB) is still undecided; Whisper (larger or Polish fine-tuned) and Piper are the leading candidates for Polish STT/TTS.

## Conventions

- The conversational interface itself must work in **Polish**: STT, dialogue/RAG, and TTS must all handle Polish. Check Polish-language support when choosing STT/TTS models and the embedding/LLM models for RAG, and write prompts, knowledge-base content, and test utterances in Polish.
- Documents and the working language of the team are **Polish**; write project docs (concept, requirements, scenarios) in Polish unless told otherwise.
- The project is intended for a Windows/PyCharm environment (parent folder `PycharmProjects/studying`), so Python is the likely implementation language, but this is unconfirmed.
