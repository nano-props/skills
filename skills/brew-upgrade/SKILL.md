---
name: brew-upgrade
description: 在 macOS 上批量升级 Homebrew 软件并清理旧版本和缓存。
---

1. 运行 `brew update`，失败时报告原因并停止。
2. 运行 `brew upgrade` 升级所有可升级的包。若有失败，记录原因并继续。
3. 运行 `brew outdated`，列出仍待升级的包。
4. 最后运行 `brew cleanup`，清理旧版本和过期的下载缓存。
