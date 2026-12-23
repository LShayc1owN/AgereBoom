# AgereBoom

AgereBoom 是 Agere **Research-Lab Editorial**（研究实验室编辑风格）中的排版与构图 Skill。它从页面最需要传达的一件事出发，用字号、比例、网格、留白和媒体裁切建立视觉焦点，再组织支撑信息和阅读顺序。

## 适用场景

- **发布页与产品页** — 用标题、主视觉和行动入口承接首屏的核心信息。
- **展示页** — 用非对称布局、大幅图像或色块组织内容，为阅读和操作留出安静区域。
- **文档与研究长文** — 用章节、图表和正文栏建立稳定的阅读节奏，让层级在窄屏下依然清楚。

## 安装与使用

将仓库内容放到项目的 `.agents/skills/agere-boom/`，或放到 `~/.agents/skills/agere-boom/` 供本机各项目使用。目录应直接包含 `SKILL.md`，并保留 `references/` 和 `agents/`。在 Codex 中输入 `$agere-boom` 调用。 [Codex Skills 文档](https://learn.chatgpt.com/docs/build-skills#where-codex-loads-local-skills)

```text
用 $agere-boom 重做这页发布页。让产品主张、产品截图和下载入口形成清晰的首屏层级，移动端保留同样的阅读顺序。
```

同时处理构图与交互时，用 Boom 定好页面层级、对齐关系和响应式布局，再用 Blossom 设计色彩、动效和组件反馈。 [AgereBlossom](https://github.com/LShayc1owN/AgereBlossom)

## 风格来源

Research-Lab Editorial 是 Agere 为这套风格取的名字。研究笔记以早期 AI 研究机构的公开网页和设计案例为学习材料，早期 OpenAI 公开网页是其中一组样本。Boom 从这些材料中提炼版式、比例和阅读节奏，应用时使用项目自身的品牌标识和视觉素材。 [Research-Lab Editorial 视觉档案研究](references/research-lab-editorial-study.md)

## 参考

- [Skill 完整说明](SKILL.md)
- [产品页、展示页、文档与研究长文的布局模式](references/layout-modes.md)
- [Agere 官方 Skills 列表](https://github.com/LShayc1owN/AgereSkills)

## 许可

本仓库的原创内容采用 [MIT License](LICENSE)。研究笔记引用的外部资料在各自文档中标明出处。
