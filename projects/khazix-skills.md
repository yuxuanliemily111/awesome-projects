# 写作skill · khazix-skills（数字生命卡兹克开源的 AI Skills 合集）

| 项 | 内容 |
|---|---|
| 项目名 | khazix-skills（写作skill） |
| 作者 | 数字生命卡兹克（[@KKKKhazix](https://github.com/KKKKhazix)） |
| 仓库地址 | https://github.com/KKKKhazix/khazix-skills |
| 在线体验 | 无（本地 Skill 合集） |
| 分类 | 写作 · AI Skill · Agent Skills |
| 许可 | MIT |
| 语言 | Python |
| Stars | 约 2.5 万（2026-12-29 查得 24,926，forks 2,559） |
| 收录日期 | 2026-12-29 |

## 一句话

数字生命卡兹克把自己每天在用的 AI Skill 开源出来的合集，共 7 个，其中 **khazix-writer（卡兹克写作）** 能让 Agent 用他的口吻和节奏写公众号长文。

## 它是什么

- 一个 AI Skills 合集：每个 Skill 都是 Agent 能直接加载的结构化指令集，遵循 [Agent Skills](https://agentskills.io) 开放标准，Claude Code、Codex、Qoder、Kimi Code、iFlow、CodeBuddy、Cursor 等 40+ 支持该标准的 Agent 都能装。
- 作者说明：都是在自己项目里跑通了一段时间、确实省事才开源出来的，目前维护 7 个 Skill。
- 老教程里提过的 `skill-manage`／自演进管理器三件套不在这个仓库分发。

## 7 个 Skill

| Skill | 一句话 |
|---|---|
| ✍️ **khazix-writer**（卡兹克写作） | 装上之后，Agent 用作者的口吻和节奏写公众号长文 |
| 🎭 **agent-cast**（多模型协作） | 让你正在用的 AI 助手叫电脑上装的其他 AI 工具过来一起出方案、看方案、干活、审改动 |
| 🧭 **leader**（领导） | 把一句模糊的想法定义成一个清晰的目标，让 AI 拿着自己跑几个小时到完成（任务书可配合 `/goal` 使用） |
| 💽 **storage-analyzer**（清理垃圾） | 一句话扫描 Mac / Windows / Linux 整机磁盘，三色分级给出清理决策，网页上一键移废纸篓 |
| 🔥 **aihot**（AI HOT 资讯查询） | 用一句话拿到 aihot.news 每天的 AI HOT 日报和全部 AI 动态，无需 API Key |
| 🧹 **neat-freak**（洁癖） | 干完活跑一下 `/neat`，自动对齐项目文档、CLAUDE.md、Agent 记忆，并审计规则有没有被执行 |
| 🔭 **hv-analysis**（横纵分析法） | 想搞懂一个产品 / 公司 / 概念，丢给它，出一份万字 PDF 研究报告（默认 PDF + Markdown 源稿） |

## 重点：khazix-writer（卡兹克写作）

- 作者自己写公众号「数字生命卡兹克」用的那套写作 Skill：装上后 Agent 写出来的东西就是他的口吻、节奏、禁忌词。
- 包含：完整的写作风格规则（节奏、叙事、判断、修辞）、四层自检体系（硬性规则、风格一致性、内容质量、活人感终审）、一套风格示例库。
- 有立场：**拒绝**「赋能、抓手、闭环」，**拒绝**「首先…其次」，**拒绝**「在当今 AI 快速发展的时代」，**拒绝**「说白了 / 本质上 / 换句话说」。
- 不替你编经历：素材里没给的亲身经历、实测和对话它不瞎编，真需要补你的真实细节时会留一行括号提醒。
- 定位区分：作者另有一个单独维护的通用中文写作 Skill [human-writing](https://github.com/KKKKhazix/human-writing)，和这里的 `khazix-writer`（个人写作风格）不是同一个。
- 适合：看过「数字生命卡兹克」的文章、想让 AI 照这个调子写东西——丢一篇 PDF / 一段语音转文字 / 一个新闻链接，让它写成长文。
- 常见触发词：`帮我写篇文章`、`把这个素材写成长文`、`按我的风格写一下`、`帮我续写`。

## 安装方式

**方式一：让 Agent 自己装**（Claude Code、Codex 等支持 Agent Skills 的工具里直接说）：

```text
帮我安装这个 skill：https://github.com/KKKKhazix/khazix-skills/tree/main/<skill-name>
```

把 `<skill-name>` 换成想装的那个，比如 `khazix-writer`、`agent-cast`、`neat-freak`。

**方式二：手动安装**（把整个 Skill 目录放进 Agent 读取的 skills 目录）：

| 工具 | 所有项目可用 | 只在某个项目里用 |
|---|---|---|
| Claude Code | `~/.claude/skills/<skill-name>/` | `.claude/skills/<skill-name>/` |
| Codex、Gemini CLI、GitHub Copilot 等 | `~/.agents/skills/<skill-name>/` | `.agents/skills/<skill-name>/` |

**方式三：作为插件一次装齐 7 个**：

```bash
# Claude Code 里输入
/plugin marketplace add KKKKhazix/khazix-skills
/plugin install khazix-skills@khazix-skills

# Codex 在终端运行
codex plugin marketplace add KKKKhazix/khazix-skills
codex plugin add khazix-skills@khazix-skills
```

插件装出来的 Skill 会带 `khazix-skills:` 前缀（比如 `khazix-skills:leader`）。想直接下压缩包或看历史版本，去仓库的 Releases。

## 备注 / 坑

- **别只复制单个 `SKILL.md`**：里面还带着配套脚本和参考资料，要整个 Skill 文件夹一起装，光看文字干不了活。
- 扫硬盘、联网调研、生成文件这类能力需要 Agent 有读写文件和上网权限，纯网页聊天框用不了。
- 插件和手动复制**选一种就行**，两边都装列表里会出现两份一样的。
- 第三方市场可能同步慢或漏掉里面的脚本和资料，完整版以仓库和 Release 为准。
- `aihot/` 是 AIHOT 官方发行文件的镜像（两边逐字节一致），其余六个 Skill 在本仓库直接维护。
- `agent-cast` 的只读场景靠提示约束加事后比对目录，不是系统级硬隔离，**别拿它去审来历不明的外部代码或陌生仓库**；它要叫来配合的工具必须先装好命令行版并登录。
- `storage-analyzer` 全程只读扫描，网页上每次清理都会弹窗二次确认；黄灯只给「在访达打开 / 移废纸篓」，红灯永远不给删除按钮。
