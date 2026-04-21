# Provider Strategy

## Goal
Prioritize chat quality.

## Default
Use a strong paid external model for primary assistant chat.

## Secondary
Use a local model only for lightweight tasks when appropriate.

## Why
Local hardware is limited. Assistant quality matters more than ideological purity.

## Usage guidance
Use external model for:
- primary assistant chat
- nuanced reasoning
- personality consistency
- planning

Use local model for:
- low-stakes summarization
- simple transforms
- lightweight classification
- experiments

## Rule
Do not sacrifice the assistant's conversational quality just to stay local.