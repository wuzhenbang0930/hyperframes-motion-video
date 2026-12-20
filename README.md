# HyperFrames Motion Video Skill（教学任务 & 难点可视化视频方案）

一套通用、不限学科的**教学难点可视化视频生成 Skill**。

它让 AI Agent（WorkBuddy、豆包工作板、Claude Code、Codex、Cursor、Gemini 等）直接输出**单文件、零外部依赖、双击浏览器即可播放**的 `16:9` 影院级 HTML 动态视频——包含确定性时间轴引擎、可正倒拖进度条、同步字幕、分段跳转和可选旁白朗读，同时兼容官方 `heygen-com/hyperframes` CLI 导 MP4 规范。

## 目录结构

```text
hyperframes-motion-video/
├── SKILL.md               # 通用教学难点可视化工作流与规范
├── assets/
│   └── template.html      # 零依赖 16:9 影院舞台 + 确定性时间轴播放模板
└── README.md              # 使用与部署说明
```

## 快速使用（不同 Agent）

- **WorkBuddy / 豆包工作板等工作台 Agent**：直接上传整个压缩包（或 `SKILL.md` + `assets/template.html`），并发送：
  > 请读取 `SKILL.md` 和 `assets/template.html`，把【填写教学主题或难点】做成 45 秒、纯 16:9 影院舞台、零外部 CDN 依赖的单文件 HTML 可视化教学视频，保留确定性时间轴进度条、同步字幕与分段跳转，不要写成普通网页或 PPT 卡片。
- **Claude Code / Codex / Cursor**：把 `hyperframes-motion-video` 文件夹放到项目的 `.claude/skills/`（或全局 `~/.claude/skills/`），新开会话即可触发。
- **Gemini 技能**：在技能管理中导入或上传本目录 / `SKILL.md`。

## 前置条件

- **仅生成、预览、录屏使用**：**无任何本地环境要求**，任意现代浏览器双击 `.html` 即可播放。
- **用官方 CLI 导出 MP4**：需本机安装 **Node.js ≥ 22.19**、**FFmpeg** 与 **Chrome / Chromium**。
