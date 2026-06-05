# Tools

This directory documents optional tools used around PersonaVault.

The tools layer is only for extraction, format conversion, batch reading, and mechanical checks. It must not perform semantic analysis, persona judgment, theme classification, or evidence-strength grading. Those decisions should be made by LLM agents based on the material.

## Tool Referenced by This Project

### CipherTalk

Purpose:

- extract WeChat chat records
- export chat records into files that can later be reviewed and distilled
- provide raw input for the source-material layer

GitHub:

https://github.com/ILoveBingLu/CipherTalk

PersonaVault does not include or redistribute CipherTalk. If you need it, use the original repository and follow its installation guide, usage notes, and license.

## Suitable Tools for This Directory

- source manifest generators
- Markdown backlink checkers
- duplicate node-name checkers
- sensitive-term or real-name residue checkers
- Obsidian isolated-node checkers
- batch format conversion utilities

## Tools That Do Not Belong Here

- scripts that automatically decide persona conclusions
- scripts that automatically rank source value
- scripts that generate final persona profiles without review
- raw chat records
- copied third-party tool repositories

## Boundary

Tool output is only an aid. It should not be written directly into `成品库`.

If a tool generates intermediate files, put them in the source-material layer or a local temporary workspace first, then let LLM agents read, distill, classify, and review them.
