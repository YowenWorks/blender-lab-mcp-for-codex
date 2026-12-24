[English](README.md) | [简体中文](README.zh-CN.md)

<div align="center">
  <img src="plugins/blender-lab-mcp-for-codex/assets/blender_icon.png" width="112" alt="Blender 图标">
  <h1>Blender Lab MCP for Codex</h1>
  <p>面向 Codex Desktop、连接 Blender Lab 官方 MCP 的桌面插件。</p>
</div>

## 项目定位

这个仓库打包的是一个 **Codex Desktop 插件**：它通过 stdio 启动 Blender Lab 官方 MCP Server，并连接 Blender 中运行的 Blender Lab 官方插件。它不是 Blender 插件本体，也不使用社区版 `mcp-for-blender` 实现。

插件固定使用 Blender Lab 官方 `v1.0.3` 服务；仓库不打包或修改 Blender Lab 服务端源码。

## 连接结构

```mermaid
flowchart LR
    Codex["Codex Desktop<br/>本项目插件"] -->|"stdio"| Server["uvx · blender-mcp<br/>Blender Lab 官方服务"]
    Server -->|"TCP · 127.0.0.1:9876"| Addon["Blender Lab MCP<br/>Blender 内的插件"]
    Addon --> Scene["Blender 5.1+<br/>当前打开的场景"]
```

## 安装与连接

### 1. 安装 Blender Lab 官方插件

使用 Blender 5.1 或更新版本。按照 [Blender Lab 官方 MCP 安装说明](https://www.blender.org/lab/mcp-server/)添加 Blender Lab 扩展源、安装 **MCP** 插件并启用。官方说明中的拖放方式是：先把插件链接拖进 Blender 添加扩展源，再拖一次安装插件。

### 2. 在 Blender 中启动服务

打开 Blender，并在插件控件中启动 Blender Lab MCP Server。保持 Blender 运行。默认本地地址为 `127.0.0.1:9876`。

### 3. 安装 `uvx`

安装 [`uv`](https://docs.astral.sh/uv/getting-started/installation/)，并在终端确认 `uvx --version` 可运行。插件首次启动时会用 `uvx` 获取 Blender Lab 官方服务。

### 4. 将仓库加入 Codex 本地插件市场

在仓库根目录运行：

```powershell
codex plugin marketplace add .
codex plugin add blender-lab-mcp-for-codex --marketplace blender-lab-mcp-for-codex
```

安装后重启 Codex。打开本地对话，选择 **Blender Lab MCP for Codex**，然后让 Codex 检查当前场景。

### 5. 验证连接

确认 Blender 已打开且 Blender Lab 插件中的服务已启动，再让 Codex总结当前场景。如果连接失败，检查 Blender Lab 插件是否启用、服务是否运行，然后重启 Blender 和 Codex。

## 安全与审批

Blender Lab 官方服务会在 Blender 中执行 Python 代码，并拥有当前用户的访问权限。请只对可信提示和 `.blend` 文件使用它。Codex 可以将 MCP 写入类工具设为需要审批。

## 项目结构

- `plugins/blender-lab-mcp-for-codex/` — Codex 插件包：清单、MCP 配置、图标和技能说明。
- `.agents/plugins/marketplace.json` — 仓库级 Codex 插件市场清单。
- `LICENSE` — 本项目自有包装代码、配置和文档的 MIT 许可。
- `NOTICE.md` 与 `LICENSES/` — Blender Lab 服务及图标来源和许可说明。

## 许可与商标

本项目的插件包装、清单、MCP 配置和技能说明采用 MIT 许可。Blender 图标来自 Blender Lab MCP 官方 `v1.0.3` 包，单独适用 GPL-3.0-or-later。Blender Lab MCP 官方服务由插件在运行时从上游获取，并继续遵循其 GPL-3.0-or-later 许可。

这是独立的社区项目。Blender、Blender Lab、Codex 名称和标识归各自权利人所有；本项目不代表 Blender Foundation、Google 或 OpenAI，也未获得其背书。

GitHub 源码仓库可以独立公开。向 Codex 公共插件目录发布本地 MCP 插件则是另一条仅桌面端的提交流程，需要 OpenAI 合作方批准并将提交组织加入 allowlist。