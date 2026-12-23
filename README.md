# AgereBoom

AgereBoom 是 Agere **Research-Lab Editorial**（研究实验室编辑风格）中的排版与构图 Skill。它从页面最需要传达的一件事出发，用字号、比例、网格、留白和媒体裁切建立视觉焦点，再组织支撑信息和阅读顺序。

## 设计立场

> 设计其实最需要的不是约束，而是约束之前的考虑，应该引导模型往哪个方向去想。

AgereBoom 会先让模型理解页面要传达什么、什么内容是证据、哪个对象是主角，以及哪些区域应该保持安静，再决定网格、比例和排版数值。规则服务于设计判断，页面内容可以决定最终的实现方式。

## 适用场景

- **发布页与产品页** — 用标题、主视觉和行动入口承接首屏的核心信息。
- **展示页** — 用非对称布局、大幅图像或色块组织内容，为阅读和操作留出安静区域。
- **文档与研究长文** — 用章节、图表和正文栏建立稳定的阅读节奏，让层级在窄屏下依然清楚。

## 安装与使用

在目标项目目录运行。下方以 Cursor 为例，使用 Claude Code 时指定 `--agent claude-code`，使用 Codex 时指定 `--agent codex`。 [Skills CLI 文档](https://github.com/vercel-labs/skills/blob/main/docs/commands.md)

```bash
npx skills add LShayc1owN/AgereBoom --skill agere-boom --agent cursor
```

手动安装时，将 Skill 文件放到客户端的发现目录下，保留 `SKILL.md`、`references/` 和 `agents/`。例如 Cursor 使用项目的 `.cursor/skills/agere-boom/`，Claude Code 使用 `.claude/skills/agere-boom/`，Codex 使用 `.agents/skills/agere-boom/`。其他客户端及用户级目录见 [AgereSkills 安装指南](https://github.com/LShayc1owN/AgereSkills#安装)。

在 Codex 中用 `$agere-boom`，在 Claude Code 中用 `/agere-boom`。其他客户端可以从技能列表选择，或在提示词里明确指定技能名称。

```text
用 AgereBoom 重做这页发布页。让产品主张、产品截图和下载入口形成清晰的首屏层级，移动端保留同样的阅读顺序。
```

同时处理构图与交互时，用 Boom 定好页面层级、对齐关系和响应式布局，再用 Blossom 设计色彩、动效和组件反馈。 [AgereBlossom](https://github.com/LShayc1owN/AgereBlossom)

## 风格来源

Research-Lab Editorial 是 Agere 为这套风格取的名字。研究笔记以早期 AI 研究机构的公开网页和设计案例为学习材料，早期 OpenAI 公开网页是其中一组样本。Boom 从这些材料中提炼版式、比例和阅读节奏，应用时使用项目自身的品牌标识和视觉素材。 [Research-Lab Editorial 视觉档案研究](references/research-lab-editorial-study.md)

## 参考

- [Skill 完整说明](SKILL.md)
- [产品页、展示页、文档与研究长文的布局模式](references/layout-modes.md)
- [相邻学习样本研究](references/adjacent-reference-study.md)
- [Google 研究网站细节研究](references/google-research-detail-study.md)
- [Agere 官方 Skills 列表](https://github.com/LShayc1owN/AgereSkills)

## 许可

本仓库的原创内容采用 [MIT License](LICENSE)。研究笔记引用的外部资料在各自文档中标明出处。
