# PersonaVault

[中文说明](README.zh-CN.md)

PersonaVault is a framework for building a personal virtual persona knowledge base.

It is not a chat archive, a file index, or an automated self-description generator. Its purpose is to turn scattered personal materials into a structured, evidence-aware, reusable knowledge base that can be read by humans and used by LLM agents.

Obsidian is the recommended frontend for browsing, editing, and managing the vault. LLM agents handle reading, distillation, classification, writing, and review; Obsidian handles Markdown editing, backlinks, graph view, and day-to-day knowledge navigation.

## What This Project Is For

PersonaVault is designed for materials such as:

- chat exports
- work notes
- project materials
- meeting notes
- career documents
- personal notes
- public references
- long-term conversations with LLMs

The output is not a collection of source files. It is a virtual persona database that helps answer:

- Who is the subject?
- What roles does the subject hold in different contexts?
- How does the subject judge projects, opportunities, risks, and relationships?
- What capabilities are proven, and what still needs improvement?
- What is currently active, and what has been archived?
- Which relationships affect resources, projects, and real-world decisions?
- Which events changed the subject's current state?
- What boundaries should an LLM follow when simulating decisions or writing in context?

## Why Obsidian

PersonaVault uses Obsidian as the frontend because:

- Markdown is durable, portable, and easy to version.
- Backlinks are useful for connecting identity, cognition, capabilities, projects, relationships, and events.
- Graph view helps identify isolated nodes, duplicate topics, and structural drift.
- Local-first storage avoids dependence on a specific cloud service.
- The vault can be edited manually or maintained by agents.

Recommended Obsidian vault:

```text
成品库
```

Do not open the whole repository as an Obsidian vault. `来源资料` and `架构标准` are maintenance layers and should not be mixed into the final knowledge graph.

## Repository Structure

```text
PersonaVault
  README.md
  README.zh-CN.md
  GIT_UPLOAD_CHECKLIST.md
  成品库
  来源资料
  架构标准
  tools
```

### 成品库

The Obsidian vault skeleton.

For the public repository, this directory contains only empty architecture folders. Real distilled pages must not be committed.

Recommended internal structure:

```text
成品库
  主体.md
  资料目录.md
  00_人格核心
  01_身份系统
  02_认知系统
  03_能力系统
  04_行动与领域
  05_关系网络
  06_事件与演化
  07_调用规则
```

### 来源资料

Placeholder for local source-material maintenance.

In real use, this layer may contain source manifests, source cards, reading progress, quality reports, and temporary evidence maps. None of those files should be published.

### 架构标准

Reusable standards for maintaining a PersonaVault instance:

- architecture skeleton
- intake and classification rules
- agent roles
- task template
- review and optimization guidelines

These files are intentionally generic and should not contain local paths or private facts.

### tools

Optional tools and tool notes.

Tools may help with extraction, format conversion, batch reading, backlink checks, duplicate-node checks, and sensitive-term checks. Tools must not replace LLM-based semantic judgment.

## Core Principles

### 1. Do not organize by source

Chat groups, file names, dates, and source paths are raw-material metadata. They should not become the final vault structure.

Distilled information should be reorganized into identity, cognition, capability, action, relationship, event, and usage-rule layers.

### 2. Do not publish raw streams

The final vault is not a transcript archive. Long quotes, chat summaries, raw file lists, and processing logs belong in the source-material layer, not in the final vault.

### 3. Grade evidence strength

Every conclusion should respect evidence strength:

- Strong evidence: repeated across materials, supported by formal documents, linked to action results, or tied to state changes.
- Medium evidence: supported by clear discussion, trial usage, draft plans, or early action, but not yet closed-loop.
- Weak evidence: a single chat, idea, forwarded link, vague plan, or emotional expression.

Weak evidence must not be written as a stable conclusion.

### 4. Keep weaknesses visible

A persona database is not a self-promotion package. Capability gaps, evidence limits, project risks, relationship constraints, and overstatement risks should remain visible.

### 5. Keep the vault usable by LLMs

Each page should help future LLM use:

- understand the subject's state
- simulate decision preferences
- avoid unsupported inference
- write in a context-aware way
- identify what still needs verification

If a page does not serve these goals, merge it, downgrade it, or remove it.

## Agent Workflow

Recommended workflow:

```text
source registration -> rough triage -> thematic distillation -> evidence grading -> vault writing -> graph validation -> weakness review
```

Recommended agent roles:

- Source Registrar
- Rough Triage Agent
- Theme Distillation Agent
- Vault Writer
- Structure Reviewer
- Weakness and Boundary Reviewer
- Usage Rule Maintainer

Detailed rules:

```text
架构标准/AGENTS.md
架构标准/Claude.md
```

## Usage

1. Prepare source materials locally.
2. Register sources in the source-material layer.
3. Use LLM agents to read and distill the material.
4. Write distilled content into the Obsidian vault.
5. Open `成品库` in Obsidian.
6. Review backlinks, graph structure, duplicate nodes, isolated nodes, and unsupported claims.

## Privacy and Publishing

Before publishing, check that the repository does not include:

- real names or identifiers
- phone numbers, WeChat IDs, email addresses, or addresses
- raw chat logs
- unauthorized third-party materials
- company-internal documents
- customer, contract, or project-sensitive content
- identifiable relationship details
- actual distilled persona pages

The public repository should contain the framework, standards, agent definitions, placeholders, and optional generic tools only.

The upload scope is defined in `GIT_UPLOAD_CHECKLIST.md`. By default, do not upload any actual personal data, raw source records, evidence maps, quality reports, Obsidian pages, or local tool checkouts.

## What PersonaVault Is Not

PersonaVault is not for:

- publishing private chat logs
- converting files to Markdown without distillation
- generating unreviewed persona judgments
- turning weak evidence into capability claims
- profiling other people without authorization

## License

MIT License is recommended for a lightweight documentation-and-template framework.

Apache-2.0 may be preferable if the project later adds substantial tooling or service components.
