# Git Upload Checklist

This checklist defines what may be uploaded to the public PersonaVault repository.

Principle: publish the framework, rules, empty structure, and tool notes only. Do not publish real personal data, raw chats, source cards, distilled persona pages, or local working files.

## Allowed to Upload

```text
README.md
GIT_UPLOAD_CHECKLIST.md
.gitignore
成品库/
来源资料/
架构标准/
tools/
```

## Final Vault Rules

`成品库` should be uploaded only as an empty architecture skeleton.

Allowed:

```text
成品库/
  00_人格核心/.gitkeep
  01_身份系统/.gitkeep
  02_认知系统/.gitkeep
  03_能力系统/.gitkeep
  04_行动与领域/.gitkeep
  04_行动与领域/领域/.gitkeep
  04_行动与领域/项目域/.gitkeep
  05_关系网络/.gitkeep
  06_事件与演化/.gitkeep
  07_调用规则/.gitkeep
```

Forbidden:

- `成品库/**/*.md`
- `成品库/.obsidian/`
- `成品库/.trash/`
- any actual distilled identity, relationship, project, event, capability, or cognition page

## Source Material Rules

`来源资料` should be uploaded only as a placeholder.

Allowed:

```text
来源资料/README.md
来源资料/.gitkeep
```

Forbidden:

- raw chat exports
- exported WeChat JSON files
- source cards
- evidence maps
- quality reports
- reading progress
- any file containing real people, organizations, projects, contacts, or chat content

## Architecture Standard Rules

`架构标准` may be uploaded because it contains generic agent definitions and maintenance rules.

Before uploading, check that it contains no:

- real names
- local absolute paths
- private project facts
- source-material content

## Tools Rules

`tools` may contain notes or generic scripts only.

Currently allowed:

```text
tools/README.md
```

Forbidden:

- copied third-party repositories
- the CipherTalk codebase itself
- exported WeChat records
- scripts hardcoded for private personal data
- generated intermediate files

## Root Directory Rules

The local working directory may contain raw exported chat JSON files. They must not be uploaded.

Forbidden:

```text
*.json
CipherTalk/
```

## Pre-Commit Checks

After `git init`, run:

```bash
git status --short
git check-ignore -v *.json
git check-ignore -v CipherTalk
```

Expected result:

- `git status --short` shows only public framework files.
- all chat JSON files are ignored.
- `CipherTalk/` is ignored.
- only the original GitHub URL for CipherTalk appears in `tools/README.md`.

## Final Rule

If a file contains actual personal material, do not upload it, even if it has been partially anonymized.

The public repository publishes the PersonaVault method, structure, and agent rules, not a personal database instance.
