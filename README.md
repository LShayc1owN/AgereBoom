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

AgereBoom 遵循 [Agent Skills 规范](https://agentskills.io/specification)。在要使用它的项目目录运行下面的命令。`-a` 后可以填写一个或多个 Agent ID，完整的目录对照见 [AgereSkills 安装指南](https://github.com/LShayc1owN/AgereSkills#安装)。

```sh
npx skills add LShayc1owN/AgereBoom --skill agere-boom -a cursor -a claude-code -a codex
```

安装到用户目录时加入 `-g`。通过 Git 共享项目时加入 `--copy`，将文件复制到客户端目录。

```sh
npx skills add LShayc1owN/AgereBoom --skill agere-boom -g -a cursor -a claude-code -a codex
```

手动安装时，把完整的 `agere-boom` 文件夹复制到客户端对应的目录，保留 `SKILL.md`、`references/`、`agents/` 和 `LICENSE`。

| Agent | Agent ID | 项目内技能目录 | 用户级技能目录 |
| --- | --- | --- | --- |
| [Cursor](https://cursor.com/docs/context/skills) | `cursor` | `.cursor/skills/` | `~/.cursor/skills/` |
| [Claude Code](https://code.claude.com/docs/en/skills) | `claude-code` | `.claude/skills/` | `~/.claude/skills/` |
| [Codex](https://learn.chatgpt.com/docs/build-skills) | `codex` | `.agents/skills/` | `~/.agents/skills/` |
| [GitHub Copilot / VS Code](https://code.visualstudio.com/docs/agents/reference/agent-skills-reference) | `github-copilot` | `.github/skills/` | `~/.copilot/skills/` |
| [Gemini CLI](https://geminicli.com/docs/cli/skills/) | `gemini-cli` | `.gemini/skills/` | `~/.gemini/skills/` |
| [OpenCode](https://opencode.ai/docs/skills/) | `opencode` | `.opencode/skills/` | `~/.config/opencode/skills/` |
| [Cline](https://docs.cline.bot/customization/skills) | `cline` | `.cline/skills/` | `~/.cline/skills/` |

安装后刷新客户端的 Skills 列表，或新开一个会话。可以运行 `npx skills ls -a cursor -a claude-code -a codex` 检查安装结果。在 Codex 中输入 `$agere-boom`，在 Claude Code 中输入 `/agere-boom`。

```text
用 AgereBoom 重做这页发布页。让产品主张、产品截图和下载入口形成清晰的首屏层级，移动端保留同样的阅读顺序。
```

同时处理构图与交互时，用 Boom 定好页面层级、对齐关系和响应式布局，再用 Blossom 设计色彩、动效和组件反馈。 [AgereBlossom](https://github.com/LShayc1owN/AgereBlossom)

### 更新

通过 Skills CLI 从 GitHub 安装后，按安装范围执行更新。项目级命令在原项目目录运行。需要先查看是否有新版时，把 `update` 换成 `check`。 [Skills CLI 更新文档](https://github.com/vercel-labs/skills/blob/main/docs/commands.md#skills-update)

```sh
# 项目级安装
npx skills update -p agere-boom

# 用户级安装
npx skills update -g agere-boom
```

手动安装时，重新下载仓库源码，用新的完整 `agere-boom` 目录替换原目录。从本地路径用 CLI 安装时，先更新该路径下的源码，再运行原来的 `skills add` 命令。更新后如果会话仍在使用旧内容，重新开启会话。

## 风格来源

Research-Lab Editorial 是 Agere 为这套风格取的名字。研究笔记以早期 AI 研究机构的公开网页和设计案例为学习材料，早期 OpenAI 公开网页是其中一组样本。Boom 从这些材料中提炼版式、比例和阅读节奏，应用时使用项目自身的品牌标识和视觉素材。 [Research-Lab Editorial 视觉档案研究](references/research-lab-editorial-study.md)

## 参考

- [Skill 完整说明](SKILL.md)
- [产品页、展示页、文档与研究长文的布局模式](references/layout-modes.md)
- [相邻学习样本研究](references/adjacent-reference-study.md)
- [Google 研究网站细节研究](references/google-research-detail-study.md)
- [字体选择与字体设计研究](references/typography-study.md)
- [Agere 官方 Skills 列表](https://github.com/LShayc1owN/AgereSkills)

## 参考来源

本仓库的研究笔记显式使用过以下网站和公开资料。它们用于提炼信息组织、编辑式排版、研究内容呈现、响应式布局和设计系统判断。使用本 Skill 时应采用项目自身的品牌标识和视觉素材。

- [Vox Media relaunch notes](https://medium.com/vox-media-product-team/if-were-going-to-relaunch-the-verge-we-might-as-well-reinvent-the-whole-media-stack-d523ace2c3b1)
- [The Verge relaunch announcement](https://hesam.pages.dev/2022/9/13/23349876/the-verge-website-redesign-new-newsfeed-blogs-logo)
- [Vox design-system case study](https://allypalanzi.com/work/verge.html)
- [WIRED site redesign notes](https://www.wired.com/2015/03/our-new-site/)
- [WIRED type project](https://www.abbrprojects.com/projects/wired)
- [WIRED editorial design notes](https://www.wired.com/story/why-wiredcom-looks-different-today/)
- [Pentagram MIT Technology Review identity and editorial design](https://www.pentagram.com/work/mit-technology-review?rel=discipline&rel-id=1)
- [MIT Technology Review homepage redesign case study](https://delaney.design/mit-tech-review/)
- [Vercel Web Interface Guidelines](https://vercel.com/design/guidelines)
- [Figma design-system material](https://static.figma.com/uploads/b45ca996363483a82c3ab9ef6e3bcf072ade549c#page=1)
- [Google Research](https://research.google/)
- [Google Research research areas](https://www.research.google/research-areas/)
- [Google Research measured layout study](https://www.designmdpro.app/websites/google-research)
- [Google DeepMind research](https://deepmind.google/research/)
- [Google DeepMind publications](https://deepmind.google/research/publications/)
- [Google DeepMind projects](https://deepmind.google/research/projects/)
- [Google Design](https://design.google/about)
- [Google Research brand event case study](https://jjmdjr.com/google-research-brandevent/)
- [OpenAI 2022 homepage archive](https://web.archive.org/web/20220914190303/https://openai.com/)
- [OpenAI brand guidelines PDF](https://archive.area17.com/directory/2023_openai/36_brand-guidelines-OLD-2022.pdf)
- [OpenAI brand-guidelines deck summary](https://pano.vasa.works/item/slide-decks/openai-brand-guidelines)
- [OpenAI June 2023 homepage archive](https://web.archive.org/web/20230615185155id_/https://openai.com/)
- [2022 ChatGPT announcement design retrospective](https://static1.squarespace.com/static/650b6c745cc1f834355aa0bb/t/6532d5ba15425c49be0d6d47/1697830371176/Stop%2Bthe%2BPresses%2B-%2BWhat%2Bis%2BYour%2BAI%2BStrategy%2B%28Steve%2BMetcalf%2C%2BIMAGINE%2BAI%2BLIVE%29%2BPrinted.pdf#page=5)
- [OpenAI January 2020 homepage archive](https://web.archive.org/web/20200102111537/https://openai.com/)
- [OpenAI January 2020 Resources archive](https://web.archive.org/web/20200102130504/https://openai.com/resources/)
- [OpenAI January 2020 About archive](https://web.archive.org/web/20200111090737/https://openai.com/about/)
- [DALL·E 2 product page archive](https://web.archive.org/web/20220914155501/https://openai.com/dall-e-2/)
- [Area Technology AI identity exploration](https://www.area.tech/openai)
- [Play Studio OpenAI DevDay design system](https://play.studio/work/open-ai-dev)

## 许可

本仓库的原创内容采用 [MIT License](LICENSE)。研究笔记引用的外部资料在各自文档中标明出处。
