[English](README.md) | [简体中文](README.zh-CN.md)

<div align="center">
  <img src="plugins/blender-lab-mcp-for-codex/assets/blender_icon.png" width="112" alt="Blender icon">
  <h1>Blender Lab MCP for Codex</h1>
  <p>A desktop Codex plugin for the official Blender Lab MCP server.</p>
</div>

## What this project is

This repository packages a **Codex Desktop plugin** that starts Blender Lab's official MCP server over stdio and connects it to the official Blender Lab add-on running inside Blender. It is not a Blender add-on, and it does not use the community `mcp-for-blender` implementation.

The plugin delegates Blender communication to the official server pinned at `v1.0.3`. It does not bundle or modify Blender Lab server source.

## Architecture

```mermaid
flowchart LR
    Codex["Codex Desktop<br/>this plugin"] -->|"stdio"| Server["uvx · blender-mcp<br/>official Blender Lab server"]
    Server -->|"TCP · 127.0.0.1:9876"| Addon["Blender Lab MCP<br/>add-on inside Blender"]
    Addon --> Scene["Blender 5.1+<br/>open scene"]
```

## Install and connect

### 1. Install the Blender Lab add-on

Use Blender 5.1 or newer. Follow the [official Blender Lab MCP setup guide](https://www.blender.org/lab/mcp-server/) to add the Blender Lab extension repository, install the **MCP** add-on, and enable it. The official guide describes the drag-and-drop route: drop its add-on link into Blender once to add the repository, then again to install the add-on.

### 2. Start the add-on in Blender

Open Blender and start the Blender Lab MCP server from the add-on's controls. Keep Blender open. The default local endpoint is `127.0.0.1:9876`.

### 3. Install `uvx`

Install [`uv`](https://docs.astral.sh/uv/getting-started/installation/) and confirm `uvx --version` works in a terminal. The plugin uses `uvx` to fetch the official Blender Lab server on first launch.

### 4. Add this repository as a local Codex marketplace

From the repository root, register and install the plugin:

```powershell
codex plugin marketplace add .
codex plugin add blender-lab-mcp-for-codex --marketplace blender-lab-mcp-for-codex
```

Restart Codex after installation. Open a local chat, select **Blender Lab MCP for Codex**, and ask it to inspect the current scene.

### 5. Verify the connection

With Blender open and the official add-on server started, ask Codex to summarize the current scene. If the server cannot connect, confirm that the Blender Lab add-on is enabled and its server is running, then restart Blender and Codex.

## Security and approvals

The official Blender Lab server executes Python inside Blender with the current user's access. Use trusted prompts and `.blend` files. Codex can require approval for write-capable MCP tools through its server approval policy.

## Project layout

- `plugins/blender-lab-mcp-for-codex/` — Codex plugin package: manifest, MCP config, icon, and skill.
- `.agents/plugins/marketplace.json` — repo-local Codex plugin marketplace.
- `LICENSE` — MIT for this repository's own wrapper/configuration/docs.
- `NOTICE.md` and `LICENSES/` — Blender Lab server and icon provenance/licensing.

## Licensing and trademarks

The plugin wrapper, manifest, MCP config, and skill are MIT licensed. The Blender icon is from the official Blender Lab MCP `v1.0.3` package and is separately covered by GPL-3.0-or-later. The official MCP server is downloaded separately from Blender Lab and remains under its own GPL-3.0-or-later license.

This is an independent community project. Blender, Blender Lab, and Codex names and marks belong to their respective owners; this project is not endorsed by Blender Foundation, Google, or OpenAI.

A GitHub source repository can be public independently of the Codex Plugin Directory. Publishing a local-MCP plugin to the public Codex directory is a separate desktop-only submission path and requires OpenAI partner approval and organization allowlisting.