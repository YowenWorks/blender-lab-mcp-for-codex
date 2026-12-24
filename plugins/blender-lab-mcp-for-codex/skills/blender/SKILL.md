---
name: blender-lab
description: Use the official Blender Lab MCP server from Codex to inspect and edit the open Blender scene.
---

Use this plugin's Blender MCP tools when the official Blender Lab add-on is connected.

- Inspect the active scene before editing. Preserve existing objects and organization unless the user asks to change or clear them.
- Create, edit, or delete scene content only within the user's requested scope. Do not save the `.blend` file unless asked.
- Verify scene changes with a fresh scene summary and a viewport screenshot when available.
- If the MCP server is unavailable, ask the user to open Blender and start the official Blender Lab MCP add-on. Do not install or switch to another Blender MCP implementation automatically.
- Never call `bpy.ops.wm.read_factory_settings()`; it unloads the connected add-on.