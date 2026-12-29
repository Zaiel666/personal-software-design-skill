# 个人软件设计工作流 Skill（Personal Software Design Skill）

一套面向 **Web、产品界面与 Windows 桌面客户端** 的 AI 编程规范 Skill（`v2.0.0`），用于让 AI 编程智能体（Codex / Antigravity / Claude Code / Cursor / GPT）在开发、改版或修 Bug 前，自动守住 **设计基线、微交互动效、高 DPI 自适应、客户端更新器安全红线与发版前自动化体检门禁**。

---

## 核心覆盖能力

1. **先锁定真实基线**：核对版本、路径与运行状态，四项任务约定，不凭猜测改动；
2. **界面与动效硬性规范**：单一 Design Token 基线、严禁旧样式 `!important` 堆叠、离线自足、只对合成属性做动画、`prefers-reduced-motion` 覆盖；
3. **自适应、高 DPI 与明暗主题闭环**：宽屏/标准屏/最窄窗三档实测、`100%/125%/150%` 缩放实测、原生标题栏与窗口底色全链路同步、`z-index` 层级闭环；
4. **桌面更新程序与安装器红线**：零硬编码路径、分层热更新优先、跳过大媒体库备份、冷启动 500ms 即时反馈、校验失败原子回退；
5. **交付前自动体检门禁**：视觉、动效、缩放、离线、打包、diff 逐项自检。

---

## 快速使用

```bash
git clone https://github.com/Zaiel666/personal-software-design-skill.git
```

将目录放入你的 AI 编程工具 Skills 路径（例如 `~/.codex/skills/personal-software-design/` 或 `~/.gemini/config/skills/personal-software-design/`），或在对话中直接指定 `SKILL.md` 路径即可生效。
