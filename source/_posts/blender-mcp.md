---
title: 手动给 Codex APP 安装 Blender MCP
date: 2026-12-6
updated: 2026-12-6
categories:
  - 教程
tags:
  - 建模
  - Blender
  - MCP
  - Agent
mathjax: true
---

[ahujasid/mcp-for-blender: Community plugin to control Blender 3D with any LLM of your choice. Not affiliated with the official Blender Foundation.](https://github.com/ahujasid/mcp-for-blender)

不使用 `uv`。

# Codex APP

全局搜索 `codex.exe`，找到如 `AppData\Local\OpenAI\Codex\bin\...\codex.exe` 的 `codex.exe`。切换路径到一个不会被删除的地方（如 `D:`），运行
```bash
git clone https://github.com/ahujasid/blender-mcp.git
codex plugin marketplace add ./blender-mcp/integrations/codex
```

在 Codex 中打开 Plugins - Personal，找到 Blender MCP，点安装即可。

# Blender

下载 [mcp-for-blender/addon.py at main · ahujasid/mcp-for-blender](https://github.com/ahujasid/mcp-for-blender/blob/main/addon.py)，重命名为  `blender_mcp.py`，在 Blender 设置 - 插件中导入 Python 文件即可。
