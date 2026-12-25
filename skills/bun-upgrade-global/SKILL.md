---
name: bun-upgrade-global
description: 在 macOS 上批量升级 Bun 全局包并核对安装版本。
---

1. 运行 `bun pm ls -g`，记录全局安装的顶层包及其版本。
2. 逐个运行 `bun add -g <包名>@latest`，保留完整包名（如 `@scope/tool`）。若更新失败，记录包名和原因，继续更新下一个包。
3. 再次运行 `bun pm ls -g`，核对安装版本，汇总版本变化和失败原因。
