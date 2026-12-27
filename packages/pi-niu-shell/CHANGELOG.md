# Changelog

## 0.1.0 (2026-12-27)

**更新重点 Highlight**

首个 Pi 扩展版本：新增 `niu` 工具，并提供 JSON 配置、`/niu` 管理命令和自动运行时安装。

First Pi extension release: adds the `niu` tool, and provides JSON config, `/niu` commands, and automatic runtime installation.

- **首个版本 / Initial release**: `niu` 工具、运行时管理、配置与提示词引导。
- **Initial release**: `niu` tool, runtime management, config, and prompt guidance.

---

### Features

- add niu tool and pi adapter wiring ([e40d958](https://github.com/gravtide/niu-shell/commit/e40d9580c45ac79cc9482a55a456e5dcecba6aaa))
- add runtime lifecycle and /niu commands ([61ef4a7](https://github.com/gravtide/niu-shell/commit/61ef4a734da64ab830e533689d943c394146b391))
- port host-independent core modules ([bd8c866](https://github.com/gravtide/niu-shell/commit/bd8c866ac0d7ad7755564f1d654fecf7e07376c9))

### Bug Fixes

- correct prompt guidance for Pi built-in bash ([370569f](https://github.com/gravtide/niu-shell/commit/370569fb78ed3491870f6b7dbf13f2bf0f3e96b0))
- honor promptGuidance for tool snippets ([675e5f5](https://github.com/gravtide/niu-shell/commit/675e5f5e1a4f845d5da306787326754c960eacde))

### Documentation

- complete README and changelog ([29bc75c](https://github.com/gravtide/niu-shell/commit/29bc75c486197bbeb0627c482e312402202fb5e5))
