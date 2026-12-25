---
name: bun-upgrade-global
description: 在 macOS 上将 Bun 全局安装的顶层包逐个更新到 latest 并核对版本。适用于批量更新 Bun 全局工具，不涉及项目依赖或 Bun 本身。
---

请运行 bun pm ls -g 列出全局安装的顶层包，再逐个执行 bun add -g <包名>@latest 更新到各自的 latest 版本，单个包更新失败时记录原因并继续，最后核对安装版本。
