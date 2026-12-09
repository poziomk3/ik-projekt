# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project status

Early-stage university project for the course *Interfejsy konwersacyjne* (conversational interfaces), done by Karol Zając and Kacper Tomczyk. The repository currently contains **no code, build system, or tests** — only `polecenie.md` (the assignment brief). Do not invent build/test commands; add them to this file once a stack is chosen.

## Assignment requirements

- The project spans **7 class sessions**; `polecenie.md` is incomplete and is being updated incrementally by the instructors/students as stages are announced. Re-read it at the start of each session — it is the source of truth for deliverables.
- Currently defined: **Stage 1 — problem analysis and requirements** (final approval of the concept). Tasks: choose topic and goal of the interface, define target group and user needs, analyse existing solutions and available technologies, define functional scope and requirements, define main usage scenarios. Deliverable: concept description, functional requirements, preliminary list of usage scenarios.
- Mandatory technical elements: **TTS** (text-to-speech), **STT** (speech-to-text), and a **conversational interface** that solves a concrete problem. A **RAG** component is expected to be useful.

## Direction

Chosen topic (draft, pending instructor approval): a **voice advisor for selecting smart-home hardware, in Polish** — multi-turn dialogue gathering requirements (flat size, budget, ecosystem), RAG over a knowledge base of products/standards (Zigbee, Matter, Thread, Z-Wave, Wi-Fi), compatibility checks, and recommendation of a device set. Controlling real devices via Home Assistant is an optional extension. The working draft of the Stage 1 report is `raport-etap1.md`. The tech stack (STT/TTS/LLM/vector DB) is still undecided; Whisper (larger or Polish fine-tuned) and Piper are the leading candidates for Polish STT/TTS.

## Conventions

- The conversational interface itself must work in **Polish**: STT, dialogue/RAG, and TTS must all handle Polish. Check Polish-language support when choosing STT/TTS models and the embedding/LLM models for RAG, and write prompts, knowledge-base content, and test utterances in Polish.
- Documents and the working language of the team are **Polish**; write project docs (concept, requirements, scenarios) in Polish unless told otherwise.
- The project is intended for a Windows/PyCharm environment (parent folder `PycharmProjects/studying`), so Python is the likely implementation language, but this is unconfirmed.
