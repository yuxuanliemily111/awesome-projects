# 好用项目收藏夹

> 收藏我觉得真正好用的开源项目、工具与素材。每一个都写清楚：**是什么、好在哪里、适合什么场景、原地址在哪**。

[![项目数量](https://img.shields.io/badge/项目数量-2-blue)](#索引) [![License](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

## 索引

| # | 分类 | 项目 | 一句话介绍 | 地址 |
|---|------|------|------------|------|
| 01 | 动效 · AI 创作 | **mg-styles-15**（15 Motion Design Styles） | 15 种 MG 动效风格，每种一支 10 秒成片，全部由 Claude Opus 5.5 写代码完成，附完整提示词和源码 | [GitHub](https://github.com/Vincentwei1021/mg-styles-15) · [在线观看](https://vincentwei1021.github.io/mg-styles-15/) |
| 02 | 提示词 · UI 重建 | **截图重建UI提示词** | 用三张截图 1:1 精确还原界面，并生成一段像有人实时操作该界面的动画 | [详情](projects/ui-rebuild-from-screenshots.md) |

## 项目列表

### 01 · mg-styles-15 — 15 种 MG 动效风格，提示词 + 源码全公开

**地址**：[GitHub](https://github.com/Vincentwei1021/mg-styles-15) · **在线观看**：https://vincentwei1021.github.io/mg-styles-15/  
**作者**：Vincentwei1021 · **许可**：MIT

作者用 Claude Opus 5.5 写代码做了 15 种不同风格的 MG（Motion Graphics）动效视频，每种风格一支约 10 秒的成片，每一种都提供了对应的提示词和完整源码。涵盖逐帧手绘、等距 2.5D、扁平矢量、线稿、3D 渲染、形状变形、贴纸解说、赛博朋克 HUD、拼贴、极光玻璃拟态、包豪斯几何、80 年代合成波 VHS、像素风、液体动效、综艺花字 15 种风格。

- **适合这个场景**：脑子里还没有特别具体的画面——直接让 AI 参考里面已有的风格和实现方法，结合自己的文案来做。
- **画面和声音都是代码**：SVG / Canvas / WebGL / Three.js（3D 那支用 Blender）逐帧绘制，`audio.py` 合成配乐与音效，没有用图像或视频生成模型。
- **拿来就用**：把 `prompts/` 里对应风格的提示词整段发给能写代码的 AI（如 Claude Code），只改 `Creative seed`（故事 / 品牌 / 文案 / 配色）或 `Output`（竖屏、时长），保留 `Signature features` 即可。

**使用提示词**（复制后，把文案接在最后一行冒号后面）：

```text
阅读我提供的GitHub项目：https://github.com/Vincentwei1021/mg-styles-15
根据我的文案，从这个项目中选择最合适的动效风格，参考它的设计思路和代码实现方式，制作一段配套的动效视频。
务必确保所有内容和信息准确。如果缺少必要的参考资料，请自行联网查找和核实。
我的文案是：
```

👉 详细笔记：[projects/mg-styles-15.md](projects/mg-styles-15.md)

### 02 · 截图重建UI提示词 — 看截图 1:1 还原界面，并生成实时操作动画

**地址**：提示词类条目，无外链 · **详情**：[projects/ui-rebuild-from-screenshots.md](projects/ui-rebuild-from-screenshots.md)

一条给 AI 的提示词：发三张截图（第一张是整个视频的脚本，第二、三张展示脚本中对应段落所描述的效果），让 AI 1:1 精确还原界面——界面的右半部分是一块自由画布——并根据脚本制作一段动画，模拟其中涉及的操作过程，让它看起来就像有人正在实时操作这个界面一样。

**使用提示词**（连同三张截图一起发给 AI）：

```text
我发的第一张图是整个视频的脚本。目前我还没有收到音频文件。第二张和第三张图展示的是脚本中对应段落所描述的效果。我希望你能 1:1 精确还原这个界面。界面的右半部分是一块自由画布。请根据脚本制作一段动画，模拟其中涉及的操作过程，让它看起来就像有人正在实时操作这个界面一样。
```

## 收录标准

- 我自己看过 / 用过，确实觉得好用
- 有公开可访问的地址，或本身是一份可直接复用的提示词
- 记录的内容对「以后的我」有用：能复用、能少踩坑

## 如何新增一个项目

1. 复制 [`projects/_TEMPLATE.md`](projects/_TEMPLATE.md) 为 `projects/<项目名>.md`，按模板填写
2. 在上面的「索引」表格加一行，在「项目列表」加一段简介
3. 提交 commit，格式：`add: <项目名>`

## 目录结构

```
├── README.md                            # 总索引与快速导览
├── LICENSE                              # MIT
└── projects/
    ├── _TEMPLATE.md                     # 新项目笔记模板
    ├── mg-styles-15.md                  # 01 · mg-styles-15 详细笔记
    └── ui-rebuild-from-screenshots.md   # 02 · 截图重建UI提示词
```
