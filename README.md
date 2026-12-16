<h1 align="center">
  <img src="docs/assets/letoy-runtime-social.png" width="760" alt="letoy-runtime · The Linux base letoy runs on. · letoy 的 Linux 运行时底座">
</h1>

This repository hosts the Linux runtime that [letoy](https://github.com/letoy-dev/letoy) downloads on first launch and during over-the-air (OTA) updates.

本仓库提供 letoy 首次启动和在线更新（OTA）时下载的 Linux 运行时包。应用源码和构建脚本见 [letoy 主仓库](https://github.com/letoy-dev/letoy)。

## Release Assets / 发布产物

Each GitHub Release in this repository publishes the following assets under a dedicated tag (e.g. `r1`, `2026.12.14`), and `letoy` fetches the active release from `/releases/latest/download/`:

| File | Description |
| --- | --- |
| `letoy-runtime.tar.gz` | Ubuntu 24.04 arm64 rootfs + Node.js 24.24.0 (`/opt/node`) + offline `.deb` closure (`openssh-server`, `adb`, `git`, `unzip`, `ca-certificates`, `xz-utils`, `perl-base`) |
| `letoy-runtime.tar.gz.sha256` | SHA-256 checksum verified by the app before extraction |
| `letoy-runtime.tar.gz.version` | Exact single-line version string extracted from `./etc/letoy-release` (`letoy-runtime <VER>`) |
| `workers.json` | Worker Packs v2 manifest used by the app to install optional AI CLIs from upstream registries, configured mirrors or official archives |
| `letoy-runtime.packages.txt` | Full list of installed Ubuntu `.deb` package names and exact versions for license & source traceability |

> **Note**: Third-party AI agent CLIs (`claude`, `codex`, `dsh`, `agy`) are **not** bundled in the default runtime archive. They are installed on demand by the user from registries, configured mirrors or official archives.

## Build from source / 从源码构建

The main repository contains the [build scripts](https://github.com/letoy-dev/letoy/tree/master/runtime) and a [guide to building and verifying the runtime](https://github.com/letoy-dev/letoy/blob/master/docs/release-runtime.md) on ARM64 Linux.

## Licenses & Corresponding Source / 许可证与源码获取

- Repository metadata: [Apache License 2.0](LICENSE) ([NOTICE](NOTICE)).
- Runtime contents: Ubuntu 24.04 arm64 packages (each under its own license, preserved in `/usr/share/doc/<package>/copyright`) and Node.js (MIT, `/opt/node/LICENSE`).
- Corresponding Debian/Ubuntu source packages for any `.deb` listed in `letoy-runtime.packages.txt` can be obtained via `apt-get source <package>=<version>` or <https://launchpad.net/ubuntu/+source/>.
- Full third-party notices: [`docs/licenses/THIRD-PARTY-NOTICES.md`](https://github.com/letoy-dev/letoy/blob/master/docs/licenses/THIRD-PARTY-NOTICES.md).
