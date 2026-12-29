# 好用项目收藏夹

> 收藏我觉得真正好用的开源项目、工具与素材。每一个都写清楚：**是什么、好在哪里、适合什么场景、原地址在哪**。

[![项目数量](https://img.shields.io/badge/项目数量-7-blue)](#索引) [![License](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

## 索引

| # | 分类 | 项目 | 一句话介绍 | 地址 |
|---|------|------|------------|------|
| 01 | 动效 · AI 创作 | **mg-styles-15**（15 Motion Design Styles） | 15 种 MG 动效风格，每种一支 10 秒成片，全部由 Claude Opus 5.5 写代码完成，附完整提示词和源码 | [GitHub](https://github.com/Vincentwei1021/mg-styles-15) · [在线观看](https://vincentwei1021.github.io/mg-styles-15/) |
| 02 | 提示词 · UI 重建 | **截图重建UI提示词** | 用三张截图 1:1 精确还原界面，并生成一段像有人实时操作该界面的动画 | [详情](projects/ui-rebuild-from-screenshots.md) |
| 03 | 提示词 · 代码动画 × AI 素材 | **代码动画和视频生成结合提示词** | 让 AI 主导创意，把代码动画与 AI 生成素材结合做短动画：三个分屏木偶戏小角色 + 打破第四面墙的巨人男孩 | [详情](projects/code-animation-video-prompt.md) |
| 04 | 提示词 · 配乐 | **配乐提示词** | 口播视频开场音乐提示词：火力全开 → 突然跌落 → 迅速拉升，危机四伏，主旋律律动偏 Funk | [详情](projects/music-prompt.md) |
| 05 | 写作 · AI Skill | **写作skill**（khazix-skills） | 数字生命卡兹克开源的 7 个 AI Skills 合集，含用他口吻写公众号长文的 khazix-writer，支持 Claude Code、Codex 等 40+ Agent | [GitHub](https://github.com/KKKKhazix/khazix-skills) |
| 06 | 提示词 · 3D 网页 | **生成3D html提示词** | 一句话生成单文件 Three.js 可自由浏览的 3D 场景：纯代码建模贴图、鼠标旋转缩放、有氛围光照雾气、加载进度、组件化 | [详情](projects/threejs-scene-prompt.md) |
| 07 | 提示词 · 视觉评审 | **模型审片prompt** | 让子 Agent 只看截图、不看代码，以挑剔美术指导的视角按严重程度列画面问题，改到只剩小问题为止 | [详情](projects/visual-review-prompt.md) |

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

### 03 · 代码动画和视频生成结合提示词 — 代码动画 × AI 素材，让 AI 主导创意规划

**地址**：提示词类条目，无外链 · **详情**：[projects/code-animation-video-prompt.md](projects/code-animation-video-prompt.md)

一条用于「代码动画 + AI 生成素材」混合制作的创意提示词：用三个小角色配合脚本做一段短动画——开场是大小不一的三个分屏，每个分屏一个角色演木偶戏风格的循环小动画来展现性格；把参考图里的男孩做成 3D 角色；接着打破第四面墙，背景布景轰然倒下，露出身后像特摄片巨人一样高大的男孩，他低头看着三个小家伙，伸手探入画面拿起其中一个，放进另一个独立的办公室场景。最后请 AI 主导创意设计，规划哪些部分用 AI 生成、哪些部分用代码实现动画。

**使用提示词**（连同角色图、参考图与脚本一起发给 AI）：

```text
我想用这三个小角色，配合脚本做一段短动画。我目前脑海里的画面是这样的：开场时，画面被分成大小不一的三个分屏，每个分屏里分别放一个我之前发给你的角色。每个角色都做一组木偶戏风格的循环小动画，通过各自的动作展现性格特点。我还想把之前发给你的参考图里的那个男孩做成一个 3D 角色。然后，我们来一次彻底打破第四面墙的演出。整个背景布景轰然倒下，露出站在三个小家伙身后的男孩。他就像特摄片里的巨人一样，身形无比高大。他低头看着这三个小家伙，伸手探入画面，拿起其中一个，再把它放到另一个独立的办公室场景里。目前我想到的就是这些。我想把你之前制作视频的方式，和我这边提供的 AI 生成素材结合起来。你能来主导这次的创意设计，帮我一起规划一下，哪些部分适合用 AI 生成，哪些部分适合用代码来实现动画吗？
```

### 04 · 配乐提示词 — 口播视频开场音乐：戏剧性大起大落 + Funk 律动

**地址**：提示词类条目，无外链 · **详情**：[projects/music-prompt.md](projects/music-prompt.md)

一条给 AI 的口播视频开场配乐提示词：开场音乐要极具戏剧性和紧张感，突然大起大落——一上来就火力全开，然后突然跌落，紧接着迅速拉升，营造危机四伏、一波未平一波又起的感觉；主旋律的律动偏向 Funk（放克）风格。

**使用提示词**（整段发给能生成音乐 / 配乐的 AI 工具）：

```text
我正在制作一条口播视频，希望开场音乐极具戏剧性和紧张感，充满突然的大起大落。我希望音乐一上来就火力全开，然后突然跌落，紧接着又迅速拉升。要营造出一种危机四伏、一波未平一波又起的感觉。主旋律的律动方面，我希望更偏向 Funk（放克）风格，因为我个人非常喜欢这种音乐。
```

### 05 · 写作skill（khazix-skills）— 卡兹克开源的 AI Skills 合集，含「卡兹克写作」

**地址**：[GitHub](https://github.com/KKKKhazix/khazix-skills) · **作者**：数字生命卡兹克（[@KKKKhazix](https://github.com/KKKKhazix)） · **许可**：MIT

数字生命卡兹克开源的 AI Skills 合集，共 7 个 Skill，遵循 Agent Skills 开放标准，Claude Code、Codex、Cursor 等 40+ 支持该标准的 Agent 都能装：**khazix-writer**（卡兹克写作，用他的口吻和节奏写公众号长文）、agent-cast（多模型协作）、leader（领导）、storage-analyzer（清理垃圾）、aihot（AI HOT 资讯查询）、neat-freak（洁癖）、hv-analysis（横纵分析法）。

- **写作重点**：khazix-writer 内置完整的写作风格规则、四层自检体系和风格示例库；有立场——拒绝「赋能、抓手、闭环」这类词，也不替你编造经历。
- **安装**：对 Agent 说「帮我安装这个 skill：https://github.com/KKKKhazix/khazix-skills/tree/main/<skill-name>」，或用插件方式一次装齐 7 个（`/plugin marketplace add KKKKhazix/khazix-skills`）。
- **触发**：「帮我写篇文章」「把这个素材写成长文」「按我的风格写一下」「帮我续写」。

👉 详细笔记：[projects/khazix-skills.md](projects/khazix-skills.md)

### 06 · 生成3D html提示词 — 一句话生成单文件 Three.js 3D 场景

**地址**：提示词类条目，无外链 · **详情**：[projects/threejs-scene-prompt.md](projects/threejs-scene-prompt.md)

一条让 AI 生成单文件 HTML 网页的提示词：用 Three.js 实现一个可以自由浏览的 3D 场景，画面内容自己填（比如重庆洪崖洞夜景）；要求所有模型和贴图都用代码生成、不引用外部图片和模型，支持鼠标拖动旋转视角和滚轮缩放，有光照、雾气和色调营造氛围，普通笔记本也流畅并带加载进度，主要物体做成独立组件方便单独修改；备注补充：人、动物这类曲线多的模型纯代码不够精细时，可先用 Blender、Tripo 建好再让 AI 放进网页。

**使用提示词**（把【】里的画面换成自己想要的场景后发给 AI）：

```text
帮我做一个单文件的HTML网页，用Three.js实现一个可以自由浏览的3D场景。场景是：【你想要的画面，越具体越好。比如：重庆洪崖洞的夜景，层层叠叠的吊脚楼亮着暖黄色的灯，前面是嘉陵江，江上有游船，旁边是千厮门大桥，远处是城市的楼群】要求：1.所有模型和贴图都用代码生成，不要引用任何外部的图片和模型文件。2.支持鼠标拖动旋转视角、滚轮缩放。3.画面要有氛围感，重点处理光照、雾气和色调。4.在普通的笔记本上也要流畅，加载的时候显示进度。5.主要物体，都做成独立的组件，方便我后面单独修改。
备注：当然，你觉得纯代码做出来的模型不够精细，特别是人、动物这种曲线多的东西，也可以用Blender、Tripo先把模型做好，再让AI放进网页里。
```

### 07 · 模型审片prompt — 只看截图、不看代码的「挑剔美术指导」审片循环

**地址**：提示词类条目，无外链 · **详情**：[projects/visual-review-prompt.md](projects/visual-review-prompt.md)

一条给 AI 的审片流程提示词：每改完一版，用浏览器打开它，从几个固定角度各截一张图；再开一个子 Agent，只给它看截图、不给它看代码，让它以挑剔美术指导的角度按严重程度列出画面问题；按意见修改，一直改到只剩小问题为止。

**使用提示词**（改完一版后整段发给 AI）：

```text
每改完一版，用浏览器打开它，从几个固定的角度各截一张图。再开一个子Agent，只给它看截图，不给它看代码，让它以一个挑剔的美术指导的角度，按严重程度列出画面问题。你按它的意见改，一直改到它只剩小问题为止。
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
    ├── ui-rebuild-from-screenshots.md   # 02 · 截图重建UI提示词
    ├── code-animation-video-prompt.md   # 03 · 代码动画和视频生成结合提示词
    ├── music-prompt.md                  # 04 · 配乐提示词
    ├── khazix-skills.md                 # 05 · 写作skill（khazix-skills）
    ├── threejs-scene-prompt.md          # 06 · 生成3D html提示词
    └── visual-review-prompt.md          # 07 · 模型审片prompt
```
