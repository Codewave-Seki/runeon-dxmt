# Maintenance Policy

Runeon DXMT carries upstream DXMT fixes and a few downstream changes on top of a pinned DXMT tag or upstream commit. Upstream audits and diagnostics-driven investigations pass the same gates.

## Upstream audits

1. List the upstream commits that no review covers yet: `git log --reverse <boundary>..origin/main` in a DXMT clone, where the boundary is the upstream commit the latest review records.
2. Review each commit against the scope in `CLAUDE.md` §4: does the defect exist in the base, what does the fix depend on, and does the shipped component build that code.
3. Record the decisions, including exclusions, as a new section of [docs/upstream-reviews.md](docs/upstream-reviews.md), naming the upstream commit it reviewed through.
4. Cherry-pick the selected commits with `git cherry-pick -x` onto the base plus the current series, then export them with `git format-patch` into a new patch set.

Moving to a newer base (`CLAUDE.md` §3) is an alternative to backporting. It needs a new base file and a full review of what changes, including D3D12 code the component does not use but still links.

## Review records

Release status lives in the [README](README.md) table and the GitHub Releases; this file does not repeat it.

| Record | Scope | First patch set |
|---|---|---|
| [BACKPORTS-0.80-20261020](docs/upstream-reviews.md#backports-0.80-20261020) | Fixes after `v0.80` on upstream `main`, and the downstream changes before them | `0.80-runeon.5` |
| [BASE-MAIN-3B252590-20261031](docs/upstream-reviews.md#base-main-3b252590-20261031) | New base on upstream `main` `3b252590`: `v0.80..3b252590`, and the downstream change kept | `0.80-runeon.6` |
| [BASE-MAIN-0DF86108-20261117](docs/upstream-reviews.md#base-main-0df86108-20261117) | New base on upstream `main` `0df86108`: `3b252590..0df86108`, taken whole, and the downstream changes kept | `0.80-runeon.8` |
| [BASE-MAIN-F9BFF574-20261220](docs/upstream-reviews.md#base-main-f9bff574-20261220) | New base on upstream `main` `f9bff574`: `0df86108..f9bff574`, taken whole, the downstream changes kept, and `0108` added | `0.81-runeon.10` |

## Gates for entering a patch set

- Record the full upstream commit SHA and keep the original author.
- Apply with `git am` and no conflict; describe any adaptation in the commit message.
- Build the complete component for `x86_64` and `i386` (`BUILDING.md`).
- Run a probe for each fix an application can observe through the API, before and after.
- Compare a game routed to DXMT against the previous patch set; only new failures are regressions.
- Update the Runeon component's notices to name the patch set and its licence.

## Downstream changes

A downstream change fixes behaviour an application observes on Windows, or is opt-in (`CLAUDE.md` §4). It is written so it could be submitted upstream. Once upstream carries an equivalent fix, a later patch set replaces it with the backport.

## Release policy

Release rules are in `CLAUDE.md` §9; tags and Release assets are retained permanently.

The repository and its bundles contain only DXMT-derived source, patches and scripts. The Runeon App, user diagnostics, Steam or game files, signing identities, service secrets and Apple private components never enter Git history, Actions artifacts or Release assets.
