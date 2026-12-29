<p align="center"><img src="assets/banner.svg" alt="SANCREV Marketplace" width="100%"></p>

# SANCREV Marketplace

![Licence](https://img.shields.io/github/license/sancovp/sancrev-marketplace) ![Version](https://img.shields.io/github/v/tag/sancovp/sancrev-marketplace?sort=semver&label=version) ![Stars](https://img.shields.io/github/stars/sancovp/sancrev-marketplace?style=social) ![Last commit](https://img.shields.io/github/last-commit/sancovp/sancrev-marketplace)

The SANCREV plugin list: one Claude Code marketplace that points at the public repository of every plugin published
from the SANCREV monorepo, and of the plugins published from repositories of their own beside it.

## Quick links

[Issues](https://github.com/sancovp/sancrev-marketplace/issues)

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

The host AIOS for Claude Code: a configuration Claude takes on by reading it, so every session works the same way, every project gets its design, board, architecture map and notes, and every folder an agent makes is started as a project of its own. Its install skill lays the AIOS out in a folder of its own; the mod that adds its boot instructions and rules, host-aios-mod, is installed with it. Published from its own repository, outside this manifest.

![Licence](https://img.shields.io/github/license/sancovp/host-aios) ![Version](https://img.shields.io/github/v/tag/sancovp/host-aios?sort=semver&label=version) ![Stars](https://img.shields.io/github/stars/sancovp/host-aios?style=social) ![Last commit](https://img.shields.io/github/last-commit/sancovp/host-aios)

### [host-aios-mod](https://github.com/sancovp/host-aios)

The host AIOS's boot instructions and rules, given to every Claude Code session, each once. The host AIOS needs it and installs it by itself. It also mirrors what Claude Code sends the model (the system prompt, the instruction files, every injected message and each compaction) into one YAML file per session under ~/.claude/prompt-mirror/, on your own computer. Published from the folder mod of the host AIOS's repository, outside this manifest.

![Licence](https://img.shields.io/github/license/sancovp/host-aios) ![Version](https://img.shields.io/github/v/tag/sancovp/host-aios?sort=semver&label=version) ![Stars](https://img.shields.io/github/stars/sancovp/host-aios?style=social) ![Last commit](https://img.shields.io/github/last-commit/sancovp/host-aios)

### [paia-base-kit](https://github.com/sancovp/paia-base-kit)

paia-base-kit — the base skill package for Claude Code: two skills, each the root of a tree. understand-something says what a Claude Code part is (the instruction file, skills, hooks, tool servers, slash commands, subagents, plugins, teams, and the systems built from them); compile-something gives the exact steps to make one. Needs nothing but Claude Code. Installs from Claude Code.

![Licence](https://img.shields.io/github/license/sancovp/paia-base-kit) ![Version](https://img.shields.io/github/v/tag/sancovp/paia-base-kit?sort=semver&label=version) ![Stars](https://img.shields.io/github/stars/sancovp/paia-base-kit?style=social) ![Last commit](https://img.shields.io/github/last-commit/sancovp/paia-base-kit)

### [promptworld](https://github.com/sancovp/promptworld)

PromptWorld — a workshop of agents that make the parts of Claude Code systems, over your own SkillTome: one lead, a wizard for each craft, one web page. Installs from Claude Code.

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
| **2.0.4** | a package's README names its pictures and files by their whole addresses, so it reads whole on its registry's page as well as on its repository's | reached |
| **2.0.5** | a unit every publish of which is a release is changed by its own folder alone: its design, its board, the template library and the generator, which its README is written from at its next release, are no change to it | reached |
| **2.0.6** | a README's roadmap read from a project's board whether its rows are named by ids or marked, so a project whose board moves to ids keeps the README it publishes | reached |
| **2.0.7** | publishing switched on and off in one place that every trigger obeys; the publisher's own checkout locked in git, so a session clearing worktrees is refused and told why; a read of GitHub that fails never taken for a repository that is not there | reached |
| **2.0.8** | a plugin's repository holds the whole project it is, its root `CLAUDE.md` among it; a package on its registry carries no private history; a public repository whose files cannot be fetched is never read as one that holds none; the one switch obeyed by a run already going, from every checkout and by the publish script called alone; every run made by the default branch's own code; the publisher's checkout made again by one command | reached |
| **2.1.0** | a release with notes at each version's tag; code that imports a hosted-only package refused; a public repository's own release left to it; the packages inside a unit's folder uploaded after its mirror; a folder of a project's workspace published when it is named on purpose; the switch never read as on while a run brings the checkout forward; whatever cannot be read a refusal, at every script that reaches the public; a unit added, removed, or a new index made by one command; the manifest's mirror in CartON holding every field | reached |
| **2.1.1** | work that stands only in a public repository never published over, until it is brought home and the entry says so | reached |
| **2.1.2** | a repository's job folder joined to the calendar with the key the calendar's app asks of whoever has it run a program | reached |
| **2.1.3** | every refusal made whole: code only the hosted product runs refused in a notebook as in a program; a publish that reaches only the unit's own repository, from merged code alone; a package uploaded only from a folder seen to be public already; every project's workspace left out, however deep; a folder holding a unit held back never published with it; a held unit always saying why, and whether people can get it today; a thing marked private held; one program binding the author's tome | reached |
| **2.1.4** | the switch file: one file beside each thing made, saying which of its forms are made and where each goes, gathered into the publish list, and each switch the user's stack cannot make told with what it lacks; the publish list's mirror reaching CartON through CartON's own client; the desktop shell's four workflows gone from the monorepo | reached |
| **2.1.5** | one named unit published alone, from one named commit, while every other stays as it is | reached |
| **2.1.6** | one yes, one act: a yes used once, for the commit its question names, and read where no setting leads it elsewhere | reached |
| **2.1.7** | a hold has a kind: one that awaits its owner's yes is opened by that yes for one release, and every other refuses it | reached |
| **2.1.9** | what stays home: one list of the kinds of file and the shapes of key that never go out, refused before anything is copied | reached |
| **2.1.10** | a name of ours is asked for only where it is ours: no unit goes out that would install somebody else's package under it | reached |
| **2.1.11** | two ways past the list closed: what a file holds is always asked, and a name under what stays home has to be there | reached |
| **2.1.12** | what a plugin starts by itself is looked up too, and links, packed files and the made README are read | reached |
| **2.2.0** | the version raised with each publish; every GitHub workflow of its own retired | next |
| **3.0.0** | the install list generated from the author's tome; the tome's own repository, a submodule per unit; the reviewer running on your own machine; the switch file's app and SDK forms; a video in every README | next |

## Changelog

Every publish is recorded in [CHANGELOG.md](./CHANGELOG.md).

## Licence

GNOSYS Personal Builder License (GPBL) v1.0 — see [LICENSE](./LICENSE).
