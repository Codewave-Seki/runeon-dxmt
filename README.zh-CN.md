# Runeon DXMT

[English](README.md) | [Chinese](README.zh-CN.md) | [Japanese](README.ja.md)

> 英文文档为权威版本。中文与日文文档是为方便阅读提供的完整译本。

Runeon DXMT 是 Runeon 所分发 DXMT 组件的公开源码维护仓库。它包含固定的 [DXMT](https://github.com/3Shain/dxmt) tag 或 commit、回移到该基线上的上游修复、Runeon 自己的修改，以及重建每个已分发组件精确对应源码的脚本。本仓库不作任何广泛的兼容性承诺，也不包含 Runeon App、Steam、游戏或 Apple 私有图形组件。

## 基线与当前版本

- 上游基线：DXMT `main` 的 `f9bff57`（上游 `v0.81` release 之后两个提交），固定于 [`base/dxmt-main-f9bff574.json`](base/dxmt-main-f9bff574.json)；`0.80-runeon.8` 与 `0.80-runeon.9` 使用 `main` 的 `0df8610`，固定于 [`base/dxmt-main-0df86108.json`](base/dxmt-main-0df86108.json)；`0.80-runeon.6` 使用 `main` 的 `3b25259`，固定于 [`base/dxmt-main-3b252590.json`](base/dxmt-main-3b252590.json)；`0.80-runeon.5` 使用 `v0.80`（`589adb7`），固定于 [`base/dxmt-0.80.json`](base/dxmt-0.80.json)
- 当前正式源码：[`0.81-runeon.11`](https://github.com/Codewave-Seki/runeon-dxmt/releases/tag/0.81-runeon.11)：上游 `main` 的 `f9bff57` 与 8 个 Runeon 修改。定义见其 tag 中的 [`patchsets/0.81-runeon.11`](https://github.com/Codewave-Seki/runeon-dxmt/blob/0.81-runeon.11/patchsets/0.81-runeon.11/manifest.json)
- 上游审查范围：至 `f9bff57`；见 [MAINTENANCE.md](MAINTENANCE.md#review-records)

## 仓库结构

| 路径 | 内容 |
|---|---|
| `base/` | 固定的上游仓库、tag、commit 与 submodule commit |
| `patchsets/<id>/` | 一个补丁集的 `series` 与 `manifest.json`；脚本默认使用最新补丁集，可用 `RUNEON_DXMT_PATCHSET_DEFINITION=patchsets/<id>` 选择其他补丁集 |
| `patches/upstream/`、`patches/runeon/` | 上游 DXMT 回移与 Runeon 修改，每个文件一个 commit |
| `scripts/` | 获取、应用、检查与打包脚本 |
| `docs/` | 上游审查记录（英文） |

## 范围与边界

- 不提交 DXMT 源码树、构建产物、组件归档、prefix、用户数据或诊断信息。
- 从不下载、镜像或分发 `D3DMetal.framework`、`libd3dshared.dylib` 与 GPTK 私有 overlay。
- 能干净应用并不意味着上游 commit 会进入补丁集；每个 commit 都要先经过审查。
- Runeon 修改从不按游戏名、Steam AppID 或可执行文件名匹配。
- 每个交付给用户的版本都有一个不可变的正式 Release，包含精确的补丁集 bundle、完整对应源码与 SHA-256 文件。候选版本保持为 Pre-release。tag 与 Release 资产从不移动、替换或删除。
- 组件的打包、签名与分发由 Runeon 产品仓库负责。
- 设置 `DXMT_ENABLE_NVEXT=1` 时，组件的 `nvngx` 把 DLSS 调用转换为 MetalFX。自 `0.80-runeon.9` 起，`DXMT_NVEXT_NGX_PATH` 指定 NGX 加载其核心的目录。Runeon 为分发的 `nvngx.dll` 附加自己的 Authenticode 签名，源码不因此改动。

## 验证与构建

```bash
scripts/static-check.sh
source_root="$(scripts/fetch-source.sh)"
scripts/integration-check.sh "$source_root"
```

`integration-check.sh` 用 `git am` 把每个补丁依次应用到固定基线的临时 worktree 上，并检查结果是否为 manifest 记录的 tree。组件与 Release bundle 的构建见 [BUILDING.md](BUILDING.md)。

## 发布历史

每个 Release 都包含补丁集 bundle、完整对应源码与两个 SHA-256 文件，说明中写有该补丁集新增的内容。

| 补丁集 | 状态 | 说明 |
|---|---|---|
| [`0.81-runeon.11`](https://github.com/Codewave-Seki/runeon-dxmt/releases/tag/0.81-runeon.11) | 正式版，latest | 当前版本 |
| [`0.81-runeon.10`](https://github.com/Codewave-Seki/runeon-dxmt/releases/tag/0.81-runeon.10) | 正式版 | 已由 `0.81-runeon.11` 取代 |
| [`0.80-runeon.9`](https://github.com/Codewave-Seki/runeon-dxmt/releases/tag/0.80-runeon.9) | 正式版 | 已由 `0.81-runeon.10` 取代 |
| [`0.80-runeon.8`](https://github.com/Codewave-Seki/runeon-dxmt/releases/tag/0.80-runeon.8) | 正式版 | 已由 `0.80-runeon.9` 取代 |
| [`0.80-runeon.6`](https://github.com/Codewave-Seki/runeon-dxmt/releases/tag/0.80-runeon.6) | 正式版 | 已由 `0.80-runeon.8` 取代 |
| [`0.80-runeon.5`](https://github.com/Codewave-Seki/runeon-dxmt/releases/tag/0.80-runeon.5) | 正式版 | 已被接替，保留；在本仓库建立前已构建并分发 |

## 文档

- [BUILDING.md](BUILDING.md)：构建组件与 Release bundle
- [MAINTENANCE.md](MAINTENANCE.md)：上游审查、补丁准入与发布策略
- [SECURITY.md](SECURITY.md)：报告安全问题
- [docs/upstream-reviews.md](docs/upstream-reviews.md)：审查记录

## 商标

DLSS 和 NVIDIA 是 NVIDIA Corporation 的商标。Runeon 与 NVIDIA 没有关联。

## 许可证

DXMT 在 `v0.80` 之后的上游 commit `ec357fd` 中把许可证从 MIT 改为 LGPL-2.1-or-later。该 commit 之后的基线、回移修复与 Runeon 修改均按 LGPL-2.1-or-later 授权，见 [`LICENSE`](LICENSE)。DXMT `v0.80` 时的代码仍可按其 MIT 许可证使用。上游 commit 保留原作者。本仓库不改变 Runeon App 的许可证。
