> **DEPRECATED** — This describes the original `pa-marceline` architecture (n8n + Ollama + Postgres). Superseded by the current OpenClaw-based implementation. Kept for historical reference only.

---

# pa-marceline

Telegram-first personal assistant bot — n8n orchestration, local LLM via Ollama, Postgres state, ask-before-action approval flow.

---

## Overview

Marceline is a self-hosted PA bot that receives messages on Telegram, classifies intent using a local LLM, and routes to structured workflows for task capture, note-taking, commitment tracking, daily briefings, and conversational chat. Every proposed action is gated behind an explicit approval step before execution.

```
Telegram
  → CT 200: n8n (workflow orchestration)
  → CT 200: LLM proxy (TypeScript, port 3001)
  → CT 201: Ollama (local LLM inference, GPU)
  ← CT 200: Postgres (tasks, notes, commitments, logs)
  ← Telegram: reply
```

---

## Repository Layout

```
pa-marceline/
├── README.md                    ← you are here
├── .gitignore
├── .github/
│   └── workflows/
│       └── build.yml            ← TypeScript build check on push
│
├── docs/                        ← design documents (source of truth)
│   ├── 00-repo-structure.md
│   ├── 01-product-vision.md
│   ├── 02-behavior-rules.md
│   ├── 03-world-model.md
│   ├── 04-memory-policy.md
│   ├── 05-n8n-architecture.md
│   ├── 06-db-schema.md
│   ├── 07-prompt-contracts.md
│   ├── 08-workflow-specs.md
│   ├── 09-roadmap.md
│   └── 10-llm-server.md
│
└── pa-bot/                      ← deployable application
    ├── README.md                ← full setup & operations guide
    ├── .env.example
    ├── migrations/
    │   └── 001-initial-schema.sql
    ├── n8n/
    │   └── workflows/           ← n8n workflow JSON exports
    └── server/                  ← TypeScript LLM proxy
        ├── src/
        ├── package.json
        └── tsconfig.json
```

**For setup and deployment instructions, see [pa-bot/README.md](pa-bot/README.md).**

---

## Infrastructure

| Container | ID | IP | Role |
|---|---|---|---|
| marceline | CT 200 | 192.168.1.110 | n8n, LLM proxy, Postgres, Redis |
| ollama | CT 201 | 192.168.1.65 | Ollama LLM inference (GPU) |

Host: Proxmox at `192.168.1.199`

---

## Design Docs

| # | Document | Topic |
|---|---|---|
| 00 | [repo-structure](00-repo-structure.md) | Folder layout and conventions |
| 01 | [product-vision](01-product-vision.md) | Goals and scope |
| 02 | [behavior-rules](02-behavior-rules.md) | Bot personality and rules |
| 03 | [world-model](03-world-model.md) | Data model and entities |
| 04 | [memory-policy](04-memory-policy.md) | Conversation and context handling |
| 05 | [n8n-architecture](05-n8n-architecture.md) | Workflow design |
| 06 | [db-schema](06-db-schema.md) | Postgres schema |
| 07 | [prompt-contracts](07-prompt-contracts.md) | LLM prompt specs |
| 08 | [workflow-specs](08-workflow-specs.md) | Workflow-level specs |
| 09 | [roadmap](09-roadmap.md) | Planned work |
| 10 | [llm-server](10-llm-server.md) | LLM proxy API reference |
