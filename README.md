# Runeon DXMT

[English](README.md) | [Chinese](README.zh-CN.md) | [Japanese](README.ja.md)

> This English document is authoritative. The Chinese and Japanese documents are complete translations for convenience.

Runeon DXMT is the public source-maintenance repository for the DXMT component that Runeon ships. It holds a pinned [DXMT](https://github.com/3Shain/dxmt) tag or commit, upstream fixes backported onto it, Runeon's own changes, and the scripts that rebuild the exact corresponding source of every shipped component. It makes no general compatibility promise, and it does not contain the Runeon App, Steam, games or Apple private graphics components.

## Baseline and current release

- Upstream base: DXMT `main` at `f9bff57` (two commits after the `v0.81` release), pinned in [`base/dxmt-main-f9bff574.json`](base/dxmt-main-f9bff574.json); `0.80-runeon.8` and `0.80-runeon.9` use `main` at `0df8610`, pinned in [`base/dxmt-main-0df86108.json`](base/dxmt-main-0df86108.json); `0.80-runeon.6` uses `main` at `3b25259`, pinned in [`base/dxmt-main-3b252590.json`](base/dxmt-main-3b252590.json); `0.80-runeon.5` uses `v0.80` (`589adb7`), pinned in [`base/dxmt-0.80.json`](base/dxmt-0.80.json)
- Current stable source: [`0.81-runeon.11`](https://github.com/Codewave-Seki/runeon-dxmt/releases/tag/0.81-runeon.11): upstream `main` `f9bff57` and 8 Runeon changes. Definition in [`patchsets/0.81-runeon.11`](https://github.com/Codewave-Seki/runeon-dxmt/blob/0.81-runeon.11/patchsets/0.81-runeon.11/manifest.json) at its tag
- Upstream reviewed through: `f9bff57`; see [MAINTENANCE.md](MAINTENANCE.md#review-records)

## Repository layout

| Path | Contents |
|---|---|
| `base/` | Pinned upstream repository, tag, commit and submodule commits |
| `patchsets/<id>/` | `series` and `manifest.json` for one patch set; scripts use the newest unless `RUNEON_DXMT_PATCHSET_DEFINITION=patchsets/<id>` selects another |
| `patches/upstream/`, `patches/runeon/` | Upstream DXMT backports and Runeon changes, one commit per file |
| `scripts/` | Fetch, apply, check and bundle scripts |
| `docs/` | Upstream review records (English) |

## Scope and boundaries

- No DXMT source trees, build output, component archives, prefixes, user data or diagnostics are committed.
- `D3DMetal.framework`, `libd3dshared.dylib` and GPTK private overlays are never downloaded, mirrored or distributed.
- A clean apply does not put an upstream commit into a patch set; every commit is reviewed first.
- Runeon changes never match game names, Steam AppIDs or executable names.
- Every version shipped to users gets an immutable stable Release with the exact patch-set bundle, complete corresponding source and SHA-256 files. Candidates stay Pre-releases. Tags and Release assets are never moved, replaced or deleted.
- Packaging, signing and distribution of the component are done by the Runeon product repository.
- With `DXMT_ENABLE_NVEXT=1`, the component's `nvngx` converts DLSS calls to MetalFX. From `0.80-runeon.9`, `DXMT_NVEXT_NGX_PATH` sets the directory NGX loads its core from. Runeon attaches its own Authenticode signature to the shipped `nvngx.dll`; its source is not changed for that.

## Verify and build

```bash
scripts/static-check.sh
source_root="$(scripts/fetch-source.sh)"
scripts/integration-check.sh "$source_root"
```

`integration-check.sh` applies every patch with `git am` to a temporary worktree of the pinned base and checks that the result is the tree recorded in the manifest. Building the component and the Release bundles is described in [BUILDING.md](BUILDING.md).

## Release history

Each Release carries the patch-set bundle, the complete corresponding source and both SHA-256 files; its notes describe what the patch set adds.

| Patch set | State | Status |
|---|---|---|
| [`0.81-runeon.11`](https://github.com/Codewave-Seki/runeon-dxmt/releases/tag/0.81-runeon.11) | stable, latest | Current |
| [`0.81-runeon.10`](https://github.com/Codewave-Seki/runeon-dxmt/releases/tag/0.81-runeon.10) | stable | Superseded by `0.81-runeon.11` |
| [`0.80-runeon.9`](https://github.com/Codewave-Seki/runeon-dxmt/releases/tag/0.80-runeon.9) | stable | Superseded by `0.81-runeon.10` |
| [`0.80-runeon.8`](https://github.com/Codewave-Seki/runeon-dxmt/releases/tag/0.80-runeon.8) | stable | Superseded by `0.80-runeon.9` |
| [`0.80-runeon.6`](https://github.com/Codewave-Seki/runeon-dxmt/releases/tag/0.80-runeon.6) | stable | Superseded by `0.80-runeon.8` |
| [`0.80-runeon.5`](https://github.com/Codewave-Seki/runeon-dxmt/releases/tag/0.80-runeon.5) | stable | Superseded, retained; built and shipped before this repository existed |

## Documentation

- [BUILDING.md](BUILDING.md): building the component and the Release bundles
- [MAINTENANCE.md](MAINTENANCE.md): upstream review, patch gates and release policy
- [SECURITY.md](SECURITY.md): reporting security issues
- [docs/upstream-reviews.md](docs/upstream-reviews.md): review records

## Trademarks

DLSS and NVIDIA are trademarks of NVIDIA Corporation. Runeon is not affiliated with NVIDIA.

## License

DXMT changed its license from MIT to LGPL-2.1-or-later in upstream commit `ec357fd`, after `v0.80`. Bases after that commit, the backported fixes and Runeon's changes are licensed under LGPL-2.1-or-later; see [`LICENSE`](LICENSE). Code as of DXMT `v0.80` remains available under its MIT license. Upstream commits keep their original authorship. This repository does not change the license of the Runeon App.
