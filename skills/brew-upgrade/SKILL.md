---
name: brew-upgrade
description: 在 macOS 上批量升级 Homebrew 管理的软件，检查剩余更新并清理旧版本和缓存。适用于用户要求更新所有 brew 包时。
---

请先运行 brew update，成功后运行 brew upgrade 升级所有可升级的 Homebrew 包，再用 brew outdated 检查是否还有待升级的包，最后运行 brew cleanup 清理旧版本和过期的下载缓存。
