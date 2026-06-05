# Architecture Standards

This directory defines the reusable standards for maintaining a PersonaVault instance.

It is not the final Obsidian vault and not the source-material layer.

- final vault: `<final-vault>`
- source-material layer: `<source-materials>`
- architecture standards: `<architecture-standards>`

## Reading Order

1. Read `架构骨架.md` to understand the target vault architecture.
2. Read `信息录入与归类规则.md` to decide how new materials should be classified.
3. Read `AGENTS.md` to follow the generic agent responsibilities and boundaries.
4. Read `Claude.md` when the maintainer is Claude or a Claude-compatible agent.
5. Use `录入任务模板.md` before large intake tasks.

## Principle

The final vault stores distilled thematic knowledge, not source structure. Do not create final pages by chat group, file name, date, source path, or single event.

Every page should help future LLM agents understand, simulate, update, and safely use the subject's identity, cognition, capabilities, actions, relationships, events, and boundaries.
