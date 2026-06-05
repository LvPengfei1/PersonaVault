# Git 上传清单

本清单用于准备 PersonaVault 开源仓库。原则是：只上传框架、规则、空结构和工具说明，不上传任何实际个人资料、聊天记录、蒸馏结果或来源内容。

## 允许上传

```text
README.md
GIT_UPLOAD_CHECKLIST.md
.gitignore
成品库/
来源资料/
架构标准/
tools/
```

## 成品库上传规则

`成品库` 只上传架构空文件夹，不上传任何实际 Markdown 内容。

允许保留：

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

禁止上传：

- `成品库/**/*.md`
- `成品库/.obsidian/`
- `成品库/.trash/`
- 任何已经蒸馏出的个人画像、关系、项目、事件、能力、认知内容

## 来源资料上传规则

`来源资料` 只上传占位说明，不上传任何真实来源资料。

允许上传：

```text
来源资料/README.md
来源资料/.gitkeep
```

禁止上传：

- 原始聊天记录
- 微信导出的 JSON
- 来源卡
- 证据地图
- 质量报告
- 读取进度
- 任何包含真实人物、公司、项目、联系方式、聊天内容的文件

## 架构标准上传规则

`架构标准` 可以上传，因为它是通用 agent 设定和维护规范，不包含实际个人资料。

上传前仍需检查：

- 不包含真实姓名
- 不包含本机绝对路径
- 不包含私人项目事实
- 不包含来源资料内容

## tools 上传规则

`tools` 只上传说明文件或通用脚本。

当前允许上传：

```text
tools/README.md
```

禁止上传：

- 第三方工具完整仓库
- CipherTalk 本体代码
- 导出的微信记录
- 针对个人资料写死的脚本
- 工具生成的中间文件

## 根目录禁止上传

根目录下当前存在大量聊天导出 JSON，这些文件不得上传。

禁止上传：

```text
*.json
CipherTalk/
```

## 提交前检查命令

提交前建议运行：

```bash
git status --short
git check-ignore -v *.json
git check-ignore -v CipherTalk
```

预期结果：

- `git status --short` 只出现 README、清单、架构标准、tools 说明、空目录占位文件。
- 所有聊天 JSON 都被 `.gitignore` 排除。
- `CipherTalk/` 被 `.gitignore` 排除，只在 `tools/README.md` 中保留原始 GitHub 地址。

## 最终判断

如果某个文件包含真实资料内容，不管是否已经脱敏，都不要上传。

开源仓库只发布 PersonaVault 的方法、结构和 agent 规则，不发布个人数据库本体。
