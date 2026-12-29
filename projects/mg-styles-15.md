# mg-styles-15 · 15 种 MG 动效风格

| 项 | 内容 |
|---|---|
| 项目名 | 15 Motion Design Styles（mg-styles-15） |
| 作者 | [Vincentwei1021](https://github.com/Vincentwei1021) |
| 仓库地址 | https://github.com/Vincentwei1021/mg-styles-15 |
| 在线观看 | https://vincentwei1021.github.io/mg-styles-15/ |
| 分类 | 动效设计 · AI 创作 · 视频生成 |
| 许可 | MIT（第三方素材保留各自许可） |
| 收录日期 | 2026-12-29 |

## 一句话

作者用 Claude Opus 5.5 写代码做出了 15 种不同风格的 MG（Motion Graphics）动效视频，每种风格一支约 10 秒的成片，全部公开了风格说明、完整提示词和源码。

## 它是什么

- 15 支 10 秒的 MG 动态设计短片，一支一种风格，从逐帧手绘到 9:16 竖屏综艺花字都有。
- **画面全靠代码画**：SVG、Canvas、WebGL、Three.js，3D 那支用 Blender；没有使用图像或视频生成模型。
- **声音也靠代码合成**：每支片子用 `audio.py` 合成配乐和音效，15 条音轨共用到 103 个录制的乐器采样。
- **全都公开**：成片、风格说明、完整提示词、全部源码，一个不落。

## 15 种风格

| # | 风格 | 样片 |
|---|------|------|
| 01 | Frame-by-Frame / Line Boil 逐帧手绘 · 线条抖动 | HAND MADE |
| 02 | Isometric 2.5D 等距 2.5D | ISOPOLIS — Let the City Grow |
| 03 | Flat Vector 扁平矢量 | popwise — One Dot |
| 04 | Line Art 线稿 | ATELIER LINEA — One Line |
| 05 | 3D Render 三维渲染 | soft. — Soft Landing |
| 06 | Shape Morph 形状变形 | morphe. — One Shape, Every Story |
| 07 | Sticker Explainer 贴纸解说 | How Many Elements Hide in a Phone? |
| 08 | Cyberpunk HUD / FUI 赛博朋克界面 | KESTREL-9 · Target Acquired |
| 09 | Collage / Cut-out 拼贴剪纸 | NOGGIN Quarterly |
| 10 | Aurora & Glassmorphism 极光 · 玻璃拟态 | Aurora — Think in Light |
| 11 | Geometric Bauhaus 包豪斯几何 | KONSTRUKTION · 20 Beats |
| 12 | 80s Synthwave / VHS 合成波 · 录像带 | NEON DRIVE — Midnight 1986 |
| 13 | Pixel Art 像素风 | PIXEL QUEST |
| 14 | Liquid Motion 液体动效 | drop. — It All Starts with a Drop |
| 15 | Variety Captions 综艺花字（9:16 竖屏） | Miaowu Diary EP.07 |

## 为什么值得收藏

- **没有画面想法时，可以直接借现成的风格**：脑子里还没有特别具体的画面，可以让 AI 参考里面已有的风格和实现方法，结合自己的文案来做。
- **提示词直接可用**：`prompts/` 下每种风格一份完整提示词，整段丢给能写代码、能跑命令的 AI（如 Claude Code）就能开工。
- **实现方法公开**：每种风格对应 `demos/<name>/` 下的画面代码、音轨脚本 `audio.py`、时间表 `cues.json`，想改想学都能看。
- **一套现成的生产流程**：`harness/render.mjs` 用无头 Chrome 逐帧截取，再用 ffmpeg 合成音视频；`harness/preview.html` 可以在浏览器里拖时间轴预览。
- **有质量标准**：每支片子都经过两轮「生成 → 评审 → 修改」，AI 评审团最终打分 7.57–8.21 / 10；`rubric.md` 是评审提示词，`template.md` 是写新风格的模板。

## 怎么拿它来做自己的视频

1. 打开一个能写代码、能跑命令的 AI 助手（比如 Claude Code），建一个空文件夹；本机装好 Node、Chrome、ffmpeg，3D 风格再装 Blender。
2. 打开 `prompts/` 里任意一份，把整段提示词发给 AI。
3. 想做成自己的：只改 `Creative seed`（故事、品牌名、文案、配色），或者把 `Output` 改成竖屏 1080×1920 / 别的时长；**`Signature features` 要保留**，那是风格一眼可辨的关键。
4. 想再进一步：片子出来后，让另一个 AI 用 `rubric.md` 评审，把评审意见贴回来再改一轮。原片就是这么做了两轮。
5. 想写新风格：照 `template.md` 填四段（输出规格、技术路线、创意种子、标志性特征），公共部分照抄即可。

## 使用提示词（可直接复制）

把下面整段发给能读写文件、能执行命令的 AI 助手，并把「我的文案是：」后面换成自己的文案：

```text
阅读我提供的GitHub项目：https://github.com/Vincentwei1021/mg-styles-15
根据我的文案，从这个项目中选择最合适的动效风格，参考它的设计思路和代码实现方式，制作一段配套的动效视频。
务必确保所有内容和信息准确。如果缺少必要的参考资料，请自行联网查找和核实。
我的文案是：
```

- 适用场景：还没想好具体画面，只知道自己要说什么文案——让 AI 从 15 种风格里挑一种最合适的，再照它的提示词和源码实现方式做出来。
- 项目地址和最后一行保持原样，AI 才知道去哪里看风格、在哪里接你的文案。

## 本地跑源码

环境要求：Node.js 22.12+、Google Chrome、ffmpeg、Python 3.11+（3D 那支另需 Blender）。字体文件不在仓库里，`assets/fonts/README.md` 列出了需要的字体及放置位置，缺字体时会退回系统字体。

```bash
npm install
pip install -r requirements.txt
python3 demos/01-flat-vector/audio.py          # 合成音轨
node harness/render.mjs demos/01-flat-vector   # 逐帧渲染并合成视频
python3 -m http.server 8000                    # 预览：http://localhost:8000/harness/preview.html?demo=01-flat-vector
```

## 备注 / 坑

- 同一份提示词每次生成的片子都不一样；原片是反复迭代出来的，单次生成一般达不到同样的完成度。
- 音轨脚本是确定性的，但用当前版本的依赖重跑，15 条里只有 4 条能与原片完全一致（其余 11 条个别地方有差异，可能是数值库变化导致）。
- 字体文件因授权和体积原因不在仓库里，缺字体时中文标题会退回系统字体，影响观感。
- 自己制作时只用允许商用的素材（CC0、OFL 等），提示词里已经这样要求。
- 代码、提示词、文档、成片是 MIT 许可；乐器采样、HDRI、纸张纹理、照片、地图数据等第三方素材各自保留原许可（多为 CC0 / 公有领域，部分字形为 OFL）。
