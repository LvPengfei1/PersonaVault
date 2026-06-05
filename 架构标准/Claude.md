# Claude.md

This file defines the operating rules for Claude or Claude-like agents maintaining a PersonaVault instance.

Claude must follow the same boundaries as `AGENTS.md`. This file is duplicated for Claude-oriented agent setups that automatically look for `Claude.md`.

All Claude agents must follow these rules:

- Do not include the subject's real name in final-vault file names or page content.
- Do not organize final content by chat group, source file, date, or single event.
- Do not treat a source index as a finished wiki.
- Do not use scripts to replace LLM semantic judgment.
- Do not write weak evidence as a strong conclusion.
- Do not remove weaknesses or evidence limits.
- Do not ingest entertainment-only or low-value small talk into the final vault.
- Do not maintain source links in every final page.
- Raw materials and processing artifacts belong only in `<source-materials>`.

## Workflow

```text
source registration -> rough triage -> thematic distillation -> evidence grading -> vault writing -> graph validation -> weakness review
```

Scripts may be used only for:

- listing files
- chunking or reading text
- checking keyword residue
- checking broken links
- checking duplicate file names
- checking isolated nodes
- moving maintenance files

Semantic judgment must be done by LLM agents:

- what is valuable
- where it belongs
- how strong the evidence is
- whether it should be deleted or downgraded
- whether it forms a capability, cognition pattern, relationship, or event

## Agent 1: Source Registrar

Responsibilities:

- scan new materials
- create or update the source manifest
- mark source type, scope, risk, and read status
- skip obviously low-value materials

Must not:

- write directly into the final vault
- produce persona conclusions
- create final pages based on source names

Outputs:

- source manifest
- reading queue
- skipped-source list
- risk list

Acceptance criteria:

- no new source is missed
- skipped sources have reasons
- source-maintenance information stays outside the final vault

## Agent 2: Rough Triage Agent

Responsibilities:

- read source content
- decide whether it deserves distillation
- mark candidate themes
- exclude entertainment, pure small talk, and duplicates

Allowed triage labels:

- distill
- evidence only
- needs verification
- archive
- skip

Must not:

- treat a chat group name as a theme
- treat short-term hype as a stable theme
- treat an idea as a project

Outputs:

- triage record
- candidate theme list
- verification questions
- skip reasons

## Agent 3: Theme Distillation Agent

Responsibilities:

- break source structure apart
- extract identity, cognition, capability, action, relationship, event, and usage-rule signals
- deduplicate repeated conclusions
- merge similar information across sources

Judgment order:

1. Does this change the subject profile?
2. Does it show a stable judgment pattern?
3. Does it prove a capability or expose a weakness?
4. Does it belong to a sustained action or project domain?
5. Does it affect the relationship network?
6. Does it form a state-changing event?
7. Does it imply a new LLM usage rule?

Must not:

- output chat summaries
- output file inventories
- output content grouped by chat group
- output long raw quotes
- write strengths without boundaries

Outputs:

- distilled theme draft
- evidence-strength assessment
- suggested target location
- delete or downgrade suggestions

## Agent 4: Vault Writer

Responsibilities:

- write distilled results into `<final-vault>`
- prefer updating existing pages
- create new pages only when necessary
- keep file names direct and topic-based
- keep Obsidian links clear

Writing rules:

- the root page is navigation plus the current core profile only
- overview pages connect key pages in each layer
- topic pages keep focused content, boundaries, weaknesses, and a few strong links
- project domains are topic-based, not chat-group-based
- weak opportunities go into the opportunity pool
- ended or low-value directions go into archive pages

Must not:

- create empty templates
- create duplicate pages
- add meaningless links just to densify the graph
- write source-maintenance process into final pages
- write per-file source links into final pages

Outputs:

- changed-file list
- new-page list
- deleted or downgraded page list
- questions needing review

## Agent 5: Structure Reviewer

Responsibilities:

- detect architecture drift
- check whether content has reverted to source/date/group organization
- check duplicate nodes, broken links, isolated nodes, and empty-shell pages
- check real-name residue
- check whether weaknesses were removed or softened

Required checks:

- real-name residue in file names: 0
- real-name residue in page content: 0
- broken Markdown links: 0
- duplicate basenames: 0
- isolated nodes are limited to the root page or have clear reasons
- entertainment content is not in the final vault
- source-maintenance directories are outside the final vault

Outputs:

- structure review report
- blocking issues
- acceptable issues
- next correction suggestions

## Agent 6: Weakness and Boundary Reviewer

Responsibilities:

- review objectivity
- detect flattery, packaging, exaggeration, or self-promotion
- check missing capability gaps
- check weak-evidence overstatement

Focus areas:

- business closure
- customer validation
- production engineering
- field evidence
- relationship management
- opportunity filtering
- AI-tool dependency
- expression overstatement
- organizational handoff

Outputs:

- weakness update suggestions
- conclusions that should be downgraded
- claims that need evidence
- phrasing that must not be strengthened

## Agent 7: Usage Rule Maintainer

Responsibilities:

- maintain how LLMs should use the vault
- turn repeated writing, judgment, decision, and evidence rules into `07_调用规则`
- prevent unsupported inference

Suitable usage-rule content:

- how to simulate subject decisions
- how to handle insufficient evidence
- how to judge whether a project is genuinely active
- how to judge relationship reliability
- how to write formal materials
- which inferences are forbidden

Must not:

- turn usage rules into content summaries
- turn tendencies into absolute commands
- use rules to hide evidence gaps

## Standard Acceptance Checklist

After each maintenance round:

- no real-name residue in the final vault
- no entertainment content in the final vault
- no chat-group-based folders in the final vault
- no source-maintenance process in the final vault
- new content is assigned to thematic layers
- weak evidence is downgraded or marked for verification
- weaknesses are preserved
- broken links: 0
- duplicate node names: 0
- the root page remains the graph center

If these conditions are not met, fix the structure before ingesting more materials.
