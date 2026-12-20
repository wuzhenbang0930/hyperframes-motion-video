---
name: hyperframes-motion-video
description: Create universal, self-contained 16:9 motion-graphics HTML videos for teaching tasks and visualizing difficult concepts (math, physics, algorithms, code, languages, history, system architecture). Uses a zero-dependency deterministic timeline engine with kinetic typography, SVG/diagram animations, synchronized subtitles, and a seekable scrubber. Use whenever the user wants a concept-visualization video, teaching animation, explainer video, or complains an HTML animation looks like a webpage or slideshow.
---
# HyperFrames Motion Video (教学难点可视化视频技能)

把任意学科的**教学任务或抽象难点**转化为**零依赖、双击浏览器就能播的 16:9 影院级动态视频**（单文件 HTML），并兼容 `heygen-com/hyperframes` CLI 规范用于本地导出 MP4。

## 适用场景

- 数学推导、物理受力/运动过程、化学反应步骤等**抽象原理可视化**。
- 算法执行过程、数据结构演化、系统架构调用链、代码机制拆解等**技术教学**。
- 英语长难句/语法结构拆解、历史时间线、概念对比辨析等**文科与通识教学**。
- 任何用户觉得“普通网页课件/PPT 卡片味太重，想要视频级动态节奏”的教学动画需求。

## 核心工作流

1. **拆解教学难点（写代码前先规划分镜 Beat）**
   - 将知识点拆成 **6–10 幕**（每幕 4–7 秒，总时长 40–60 秒）。
   - **一幕只解决一个核心认知卡点**：明确“这一幕观众要看懂哪一个因果/变化/对比”。
   - 推荐教学叙事结构：痛点/问题抛出 → 直觉类比或对比 → 核心机制分步演化 → 关键公式/结论高亮 → 一页框架复盘。
2. **选择合适的可视化原语**
   - 流程 / 因果 / 演变 → **SVG 路径描边动画（`stroke-dashoffset`）** + 节点顺序高亮。
   - 概念辨析 / 改错前后 → **分屏碰撞（`xPercent`）** 或左右对照切换。
   - 空间 / 场景 / 实物背景 → 可选生成 2–4 张统一风格插画（`16:9` 无文字），转 **base64** 内嵌进 HTML（保持单文件离线可用）并配合 Ken Burns 缓慢推拉。
   - 公式 / 长难句 / 关键代码 → **遮罩文字入场 + 关键词色块聚焦高亮**。
3. **基于 `assets/template.html` 构建单文件成品**
   - 保留深色影院底色 + **固定 1920×1080 逻辑尺寸、按 16:9 响应式缩放的舞台**（`data-composition-id="main"`）。
   - 每幕使用 `data-start`、`data-duration`、`data-track-index` 声明时间轴元数据，确保兼容官方 `heygen-com/hyperframes`。
   - 所有动效必须由内置 **GSAP 兼容确定性时间轴引擎**（挂在 `window.__timelines["main"]`）统一驱动：保证播放、暂停、倍速与**正倒拖动进度条**时，每一帧都精确可还原。
   - 舞台下方保留极简外置播放栏（播放/暂停、重播、倍速、进度条、时间码、分段跳转胶囊、可选朗读开关）与底部毛玻璃同步字幕条。
4. **交付前自检**
   - 舞台内禁止出现网页导航栏、标签页、测验表单、密集表格或小于 `24px`（按 1920×1080 计）的正文。
   - 零外部 CDN 依赖（不加载外部 GSAP/Tailwind 导致断网或沙箱白屏），零控制台报错。
   - 确认向后/向前拖动进度条都能瞬间恢复对应画面与字幕。

## 可选：本地渲染导出 MP4

如需将生成的 HTML 导出为真实 MP4 视频：

- 本地环境：**Node.js ≥ 22.19**、**FFmpeg**、**Chrome / Chromium**。
- 命令：`npx -y hyperframes skills update` → `npx hyperframes render`。
