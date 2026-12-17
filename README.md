<p align="center"><img src="assets/banner.svg" alt="SANCREV Marketplace" width="100%"></p>

# SANCREV Marketplace

![Licence](https://img.shields.io/github/license/sancovp/sancrev-marketplace) ![Version](https://img.shields.io/github/v/tag/sancovp/sancrev-marketplace?sort=semver&label=version) ![Stars](https://img.shields.io/github/stars/sancovp/sancrev-marketplace?style=social) ![Last commit](https://img.shields.io/github/last-commit/sancovp/sancrev-marketplace)

The SANCREV plugin list: one Claude Code marketplace that points at the public repository of every plugin published
from the SANCREV monorepo, and of the plugins published from repositories of their own beside it.

## Quick links

[Docs](https://sancovp.github.io/aisaac/)

## The problem it solves

Every plugin lives in a repository of its own, so without one list a person would have to find each repository and add
each one by hand. One list added to Claude Code makes every plugin on it installable by name.

## Install

```
/plugin marketplace add sancovp/sancrev-marketplace
```

## Plugins

### [chaincompiler](https://github.com/sancovp/chaincompiler)

ChainCompiler — a compiler-compiler for cognition: invent a notation from examples, gate text against it so the model cannot malform it, compile it into a loadable skill, compose and organize those skills, and build agents from them. Its Python comes from PyPI through uv, pinned to the plugin's release: uv is its one prerequisite. Installs from Claude Code.

![Licence](https://img.shields.io/github/license/sancovp/chaincompiler) ![Version](https://img.shields.io/github/v/tag/sancovp/chaincompiler?sort=semver&label=version) ![Stars](https://img.shields.io/github/stars/sancovp/chaincompiler?style=social) ![Last commit](https://img.shields.io/github/last-commit/sancovp/chaincompiler)

### [doc-mirror](https://github.com/sancovp/doc-mirror)

doc-mirror — a Claude Code plugin that keeps a 1:1 documentation mirror of any codebase (impl doc(m) grounded in real code structure + a vision(m) backlog), driven by a journal/cursor state machine with CLI-only managed files. Installs from Claude Code.

![Licence](https://img.shields.io/github/license/sancovp/doc-mirror) ![Version](https://img.shields.io/github/v/tag/sancovp/doc-mirror?sort=semver&label=version) ![Stars](https://img.shields.io/github/stars/sancovp/doc-mirror?style=social) ![Last commit](https://img.shields.io/github/last-commit/sancovp/doc-mirror)

### [host-aios](https://github.com/sancovp/host-aios)

The host AIOS for Claude Code: a configuration Claude takes on by reading it, so every session works the same way, every project gets its design, board, architecture map and notes, and every folder an agent makes is started as a project of its own. Its install skill lays the AIOS out in a folder of its own; its repository's own list also carries the mod that adds its boot instructions and rules. Published from its own repository, outside this manifest.

![Licence](https://img.shields.io/github/license/sancovp/host-aios) ![Version](https://img.shields.io/github/v/tag/sancovp/host-aios?sort=semver&label=version) ![Stars](https://img.shields.io/github/stars/sancovp/host-aios?style=social) ![Last commit](https://img.shields.io/github/last-commit/sancovp/host-aios)

### [paia-base-kit](https://github.com/sancovp/paia-base-kit)

paia-base-kit — the base skill package for Claude Code: two skills, each the root of a tree. understand-something says what a Claude Code part is (the instruction file, skills, hooks, tool servers, slash commands, subagents, plugins, teams, and the systems built from them); compile-something gives the exact steps to make one. Needs nothing but Claude Code. Installs from Claude Code.

![Licence](https://img.shields.io/github/license/sancovp/paia-base-kit) ![Version](https://img.shields.io/github/v/tag/sancovp/paia-base-kit?sort=semver&label=version) ![Stars](https://img.shields.io/github/stars/sancovp/paia-base-kit?style=social) ![Last commit](https://img.shields.io/github/last-commit/sancovp/paia-base-kit)

### [promptworld](https://github.com/sancovp/promptworld)

PromptWorld — the meta-compiler *World: a WrightMaster CEO + specialist *Wrights compile/compose/publish prompt systems via the nomicon. Installs from Claude Code.

![Licence](https://img.shields.io/github/license/sancovp/promptworld) ![Version](https://img.shields.io/github/v/tag/sancovp/promptworld?sort=semver&label=version) ![Stars](https://img.shields.io/github/stars/sancovp/promptworld?style=social) ![Last commit](https://img.shields.io/github/last-commit/sancovp/promptworld)

### [skilltree](https://github.com/sancovp/skilltree)

skilltree — coordinate-addressed progressive disclosure for agent skills: turn a flat .claude/skills folder into a walkable tree (path = coordinate, depth = gate, Read = edge) so the model loads one layer and walks instead of loading the pile. CLI: discover / cohere / emit / unemit / map / search / fold / project / validate / watch (PyPI: agent-skilltree — Claude installs it itself). Installs from Claude Code.

![Licence](https://img.shields.io/github/license/sancovp/skilltree) ![Version](https://img.shields.io/pypi/v/agent-skilltree) ![Stars](https://img.shields.io/github/stars/sancovp/skilltree?style=social) ![Last commit](https://img.shields.io/github/last-commit/sancovp/skilltree)

## How it works

The list is rendered from the monorepo's publish list every time that list changes, and published here by the same
pipeline that publishes the plugins: it holds no plugin's code, only a pointer to each plugin's own repository, so
adding a plugin is one entry in the publish list. Each plugin's card shows its latest version and activity as live
badges.

## Roadmap

| version | what it holds | where it stands |
|---|---|---|
| **1.0.0** | the absorber publishes each listed unit from your own machine: the public repository as its own ledger, the work guard, the release tag, a failed run told in one issue, PyPI uploads | reached |
| **2.0.0** | the README generator: a README written whole from its template and its design, with live badges and a roadmap, for the install list, the first unit whose entry names its template; the daily refresh job retired | reached |
| **2.0.1** | a plugin's publish tagged in the form Claude Code reads, so a plugin that names another of ours with a version range installs | reached |
| **2.0.2** | a plugin's root published with no `CLAUDE.md`: the folder keeps the one its sessions read, and the plugin installed from its public repository carries none | reached |
| **2.0.3** | the GitHub and PyPI system only: the manual system (`manualcore/`, its seven skills and its rule) leaves for SkillTome, whose person's side of a volume it is; the monorepo's rule on this pipeline describes it as it is, output only; the design's statements of when the absorber uploads to PyPI agree; the dry run of a release taken on a tip with the default branch merged in; the state the design's fenced passages hold written as rows of the board, each fence left until everything its passage describes is built | reached |
| **2.0.4** | a package's README names its pictures and files by their whole addresses, so it reads whole on its registry's page as well as on its repository's | next |
| **2.0.5** | a unit every publish of which is a release is changed by its own folder alone: its design, its board, the template library and the generator, which its README is written from at its next release, are no change to it | next |
| **2.1.0** | releases with notes; the version raised with each publish; the import refusal; a public repository's own release; the nested packages uploaded after each mirror; the switch file; units added and removed by function; the manifest's CartON mirror carrying each unit's README settings; every GitHub workflow of its own retired | next |
| **3.0.0** | the install list generated from the author's tome; the tome's own repository, a submodule per unit; the reviewer running on your own machine; the switch file's app and SDK forms; a video in every README | next |

## Changelog

Every publish is recorded in [CHANGELOG.md](./CHANGELOG.md).

## Licence

GNOSYS Personal Builder License (GPBL) v1.0 — see [LICENSE](./LICENSE).
