# marceline-openclaw

Personal assistant built on OpenClaw. Telegram-first. Marceline-inspired.

## Structure

### Runtime files (root)
Loaded by the assistant at runtime.

| File | Purpose |
|---|---|
| AGENTS.md | Agent constraints, approval rules, proactivity limits |
| IDENTITY.md | Personality and tone definition |
| SOUL.md | Operating philosophy |
| USER.md | User goals and preferences |
| MEMORY.md | Durable working memory seed |

### Design docs (`/docs`)
Canonical design and policy references. Not runtime-loaded directly.

| File | Purpose |
|---|---|
| 01-product-vision.md | Scope, constraints, success criteria |
| 02-behavior-rules.md | Detailed behavior policy (design reference) |
| 04-memory-policy.md | What to keep, compress, and discard |
| 05-openclaw-architecture.md | Runtime shape and workspace principles |
| 06-provider-strategy.md | Model provider guidance |
| 07-chat-quality-rules.md | Chat tone and output rules |
| 08-roadmap.md | v1 / v1.5 / v2 phasing |

### Archive (`/archive`)
Previous attempts and deferred design. Not canonical.
