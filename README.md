# niu-shell

[![Windows x64][windows-badge]](#兼容性)
[![License][license-badge]](./LICENSE)

> **niu-shell** — 让 Agents 在 Windows 上直接用上原生 Bash。

`niu-shell` 通过 [Niubash](https://unixwin.dev) 提供 Windows 原生的 GNU Bash 5.3，没有 MSYS 模拟层，也不依赖 WSL、Git Bash、MSYS2 或 Cygwin。插件会自动安装并校验运行时，向宿主注册 `niu` 工具，与自带的 shell 工具并行工作。

## 包

| 包                                        | 宿主                    | 说明                                                                        | npm                                           |
| ----------------------------------------- | ----------------------- | --------------------------------------------------------------------------- | --------------------------------------------- |
| [dsh-niu-shell](./packages/dsh-niu-shell) | DeepSeek Harness（DSH） | 注册 `niu` 工具与提示段，带浏览器配置页、运行时管理、DSH 沙箱集成和后台任务 | [![NPM Version][dsh-npm-badge]][dsh-npm-link] |
| [pi-niu-shell](./packages/pi-niu-shell)   | Pi                      | 注册独立的 `niu` 工具，带托管运行时与 `/niu` 命令                           | [![NPM Version][pi-npm-badge]][pi-npm-link]   |

## 安装

### DSH

```sh
dsh plugin --profile web add dsh-niu-shell
```

也可以进入 DSH 的 **Plugins** 页面，点击 **Add plugin** 并输入 `dsh-niu-shell`；安装到其他 profile 时替换 `--profile` 的值。首次加载后，插件会在后台安装经过校验的 Niubash 运行时，完成后工具列表中出现 `niu`。配置项、工具参数与行为说明见 [dsh-niu-shell README](./packages/dsh-niu-shell/README.md)。

### Pi

```sh
pi install npm:pi-niu-shell
```

首次会话启动时，扩展会安装固定版本的 Niubash 运行时。配置、`/niu` 命令与当前限制见 [pi-niu-shell README](./packages/pi-niu-shell/README.md)。

## 兼容性

- 平台：仅 `Windows x64`
- `dsh-niu-shell`：DSH `~0.4.0-0`，Node.js `^24.22.3 || >=26.13.1`
- `pi-niu-shell`：Pi `>=1.10.0`，Node.js `^24.22.3 || >=26.13.1`

## 收录

`dsh-niu-shell` 已被以下市场收录：

- [DSH Market](https://dshmarket.com/)
- [DSH Plugin](https://dsh-plugin.org/) [![Listed on dsh-plugin.org][dsh-plugin-badge]][dsh-plugin-link]

本项目授权 [DSH Plugin](https://dsh-plugin.org/) 收录本仓库，并在该站展示插件信息。

## 文档

- [dsh-niu-shell README](./packages/dsh-niu-shell/README.md) — 安装、配置、工具行为、运行时管理与限制
- [pi-niu-shell README](./packages/pi-niu-shell/README.md) — 安装、配置、`/niu` 命令与限制

## 更新日志

- [dsh-niu-shell CHANGELOG](./packages/dsh-niu-shell/CHANGELOG.md)
- [pi-niu-shell CHANGELOG](./packages/pi-niu-shell/CHANGELOG.md)

## 开发

环境要求：Node.js `^24.22.3 || >=26.13.1`，pnpm `12.31.0`。

```sh
pnpm install
pnpm run build
pnpm run typecheck
pnpm test
pnpm run lint
pnpm run format:check
```

> 真实运行时集成测试默认跳过，设置 `DSH_NIU_IT=1` 或 `PI_NIU_IT=1` 后运行对应包的测试（需先安装对应运行时）。

## 许可证

[Apache License 2.0](./LICENSE)

[windows-badge]: https://img.shields.io/badge/platform-Windows%20x64-0078D4?logo=windows&logoColor=white
[license-badge]: https://img.shields.io/badge/license-Apache--2.0-blue
[dsh-plugin-badge]: https://dsh-plugin.org/badges/listed.svg
[dsh-plugin-link]: https://dsh-plugin.org/
[dsh-npm-badge]: https://img.shields.io/npm/v/dsh-niu-shell
[dsh-npm-link]: https://www.npmjs.com/package/dsh-niu-shell
[pi-npm-badge]: https://img.shields.io/npm/v/pi-niu-shell
[pi-npm-link]: https://www.npmjs.com/package/pi-niu-shell
