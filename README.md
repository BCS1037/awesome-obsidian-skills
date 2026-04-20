# Awesome Obsidian Skills

> 🌟 精选的 Obsidian Claude Code Skills 资源集合 | A curated list of awesome Claude Code Skills for Obsidian

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

## 📖 简介 | Introduction

本仓库收集整理互联网上优质的与 Obsidian 相关的 Claude Code Skills。这些 Skills 可以帮助 Claude Code 更好地理解和操作 Obsidian 笔记库，实现智能化的笔记管理、插件开发辅助、可视化图表生成等功能。

This repository collects high-quality Claude Code Skills related to Obsidian from the internet. These skills help Claude Code better understand and operate Obsidian vaults, enabling intelligent note management, plugin development assistance, visual diagram generation, and more.

## 📂 仓库结构 | Repository Structure

```
skills/
├── kepano-obsidian-skills/    # 官方 Obsidian Skills (Markdown/Base/Canvas)
├── claudian/                   # Claude Agent 侧边栏插件
├── obsidian-visual-skills/     # 可视化技能包 (Canvas/Excalidraw/Mermaid)
├── obsidian-eslint-plugin/     # Obsidian 插件开发 ESLint 规则
└── obsidian-claude-code/       # Claude Code CLI 集成插件
```


---

## 🎯 核心 Skills | Core Skills

> 💡 以下 Skills 已下载到本仓库的 `skills/` 目录中，可直接使用！


### 1. Obsidian Skills (官方推荐)

| 项目 | 详情 |
|------|------|
| **名称** | obsidian-skills |
| **作者** | kepano (Steph Ango, Obsidian CEO) |
| **地址** | [github.com/kepano/obsidian-skills](https://github.com/kepano/obsidian-skills) |
| **功能** | Obsidian 官方推荐的 Agent Skills，支持 Claude Code 和 Codex CLI |

**主要特性：**
- ✅ 支持 Obsidian Flavored Markdown 语法
- ✅ 创建和编辑 Obsidian Bases (.base 文件) - 动态视图、过滤器、公式
- ✅ 创建和编辑 JSON Canvas (.canvas 文件) - 可视化思维导图和流程图
- ✅ 由 Obsidian CEO 亲自维护

**安装方式：**
```bash
# 将内容下载到 Obsidian 库的 /.claude 文件夹中
# 或使用 Claude 命令
/plugin marketplace add kepano/obsidian-skills
```

---

### 2. Obsidian Plugin Development Skill

| 项目 | 详情 |
|------|------|
| **名称** | obsidian-plugin-development-docs |
| **作者** | Obsidian 社区 |
| **地址** | [github.com/obsidianmd/eslint-plugin](https://github.com/obsidianmd/eslint-plugin) |
| **功能** | 帮助 Claude 理解 Obsidian 插件开发规范和最佳实践 |

**主要特性：**
- ✅ 包含 27 条 ESLint 规则 (eslint-plugin-obsidianmd)
- ✅ 官方插件开发指南
- ✅ 社区插件目录提交要求
- ✅ 内存管理、安全性、跨平台兼容性最佳实践

---

### 3. Visual Skills Pack (可视化技能包)

| 项目 | 详情 |
|------|------|
| **名称** | obsidian-visualize-skills |
| **作者** | ai-yang |
| **地址** | [github.com/ai-yang/obsidian-visualize-skills](https://github.com/ai-yang/obsidian-visualize-skills) |
| **功能** | 让 Claude Code 根据文本自动生成可视化图表 |

**主要特性：**
- ✅ 生成 Obsidian Canvas 画布
- ✅ 生成 Excalidraw 手绘风格图表
- ✅ 生成 Mermaid 语法图表
- ✅ 完整支持中文文本处理

---

### 4. Obsidian Theme Designer

| 项目 | 详情 |
|------|------|
| **名称** | obsidian-theme-designer |
| **作者** | XiangyuSu611 |
| **地址** | [github.com/XiangyuSu611/obsidian-theme-designer](https://github.com/XiangyuSu611/obsidian-theme-designer) |
| **功能** | 通过可视化偏好驱动的工作流为 Obsidian 设计自定义主题 |

**主要特性：**
- ✅ 浏览器内预览：风格、配色、字体的实时样张
- ✅ 中英文双语支持（偏好问答 + 文档）
- ✅ 根据用户交互迭代收集风格方向 → 配色方案 → 字体选择
- ✅ 生成即插即用的 CSS 片段，拖入 `.obsidian/snippets/` 即可
- ✅ Windows 自动下载并安装 Google Fonts

---

## 🔌 Obsidian 插件集成 | Plugin Integrations

### 5. Claudian

| 项目 | 详情 |
|------|------|
| **名称** | Claudian |
| **作者** | YishenTu |
| **地址** | [github.com/YishenTu/claudian](https://github.com/YishenTu/claudian) |
| **功能** | 在 Obsidian 中嵌入 Claude Agent 侧边栏 |

**主要特性：**
- ✅ 完整的 Agent 能力：文件读写、搜索、Bash 命令执行
- ✅ 上下文感知：自动附加当前笔记，支持 @ 提及文件
- ✅ 视觉支持：拖拽/粘贴图片进行分析
- ✅ 行内编辑：直接在笔记中编辑，支持词级差异预览
- ✅ 自定义指令和斜杠命令
- ✅ 支持 Skills 和 Plugins 扩展

---

### 6. Agent Client

| 项目 | 详情 |
|------|------|
| **名称** | Agent Client |
| **作者** | Obsidian 社区 |
| **地址** | [obsidian.md/plugins?id=agent-client](https://obsidian.md/plugins?id=agent-client) |
| **功能** | 集成多种 AI 编码代理，包括 Claude Code |

**主要特性：**
- ✅ 库感知对话：使用 @notename 引用笔记作为上下文
- ✅ 自动提及活动笔记
- ✅ 执行工具操作
- ✅ 导出聊天会话为笔记

---

### 7. CAO (Claude AI for Obsidian)

| 项目 | 详情 |
|------|------|
| **名称** | CAO |
| **作者** | Obsidian 社区 |
| **地址** | [obsidianstats.com - CAO Plugin](https://www.obsidianstats.com/plugins/cao) |
| **功能** | 在 Obsidian 笔记中直接进行 AI 驱动的对话 |

**主要特性：**
- ✅ 创建基于聊天的笔记
- ✅ 管理聊天历史
- ✅ 自定义聊天选项
- ✅ 支持多种 Claude 模型

---

### 8. obsidian-claude-code

| 项目 | 详情 |
|------|------|
| **名称** | obsidian-claude-code |
| **作者** | walkereacho |
| **地址** | [github.com/walkereacho/claude-docs](https://github.com/walkereacho/claude-docs) |
| **功能** | 直接集成 Claude Code CLI |

**主要特性：**
- ✅ 发送当前 Markdown 文档到 Claude 进行 AI 编辑
- ✅ 模型选择：Sonnet、Opus、Haiku
- ✅ 智能检测 Claude 安装

---

## 🔗 MCP 集成 | MCP Integrations

### 9. Claudesidian MCP

| 项目 | 详情 |
|------|------|
| **名称** | Claudesidian MCP Plugin |
| **作者** | LobeHub |
| **地址** | [lobehub.com - Claudesidian MCP](https://lobehub.com/mcp/claudesidian) |
| **功能** | 通过 Model Context Protocol (MCP) 让 AI 与 Obsidian 库交互 |

**主要特性：**
- ✅ AI 可读取和理解整个 Vault
- ✅ 自然语言查询回答
- ✅ 跨多个笔记综合信息
- ✅ 自动化笔记分析和生成洞察

---

## 🛠️ Skills 使用指南 | How to Use Skills

### 基本安装

1. **下载 Skills 文件**到你的 Obsidian 库中的 `/.claude` 文件夹
2. **确保 Claude Code CLI 已安装**
3. **在 Obsidian 库目录中运行 Claude Code**

### 使用终端插件

推荐在 Obsidian 中安装终端插件，以便直接在库中运行 Claude Code 命令：
- Terminal Plugin
- Obsidian Terminal

### Skills 文件结构

```
/.claude/
├── SKILL.md          # 主要指令文件
├── scripts/          # 辅助脚本和工具
├── examples/         # 示例实现
└── resources/        # 其他资源文件
```

---

## 📚 相关资源 | Related Resources

| 资源 | 链接 |
|------|------|
| Obsidian 官方文档 | [obsidian.md](https://obsidian.md/) |
| Claude Code 文档 | [docs.anthropic.com](https://docs.anthropic.com/claude/docs/claude-code) |
| Awesome Claude Skills | [github.com - awesome-claude-skills](https://github.com/anthropics/awesome-claude-skills) |
| Obsidian 中文论坛 | [pkmer.cn](https://pkmer.cn/) |
| Obsidian 开发者文档 | [docs.obsidian.md](https://docs.obsidian.md/) |

---

## 🤝 贡献 | Contributing

欢迎提交 PR 来添加更多优质的 Obsidian Skills！

**提交要求：**
- 提供 Skill 的名称、功能描述和项目地址
- 确保项目处于活跃维护状态
- 提供实际使用案例或截图（可选）

---

## 📜 许可证 | License

[![CC0](https://licensebuttons.net/p/zero/1.0/88x31.png)](https://creativecommons.org/publicdomain/zero/1.0/)

本列表采用 [CC0 1.0 通用](https://creativecommons.org/publicdomain/zero/1.0/) 许可协议发布。

---

## ⭐ Star History

如果这个项目对你有帮助，请给我们一个 Star ⭐

**最后更新：2026-01-22**
