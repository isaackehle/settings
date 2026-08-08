# Settings

Personal macOS development environment setup guide, organized as an [Obsidian](https://obsidian.md) vault.

## Opening in Obsidian

Open the root of this repository as a vault in Obsidian. Start at [[Home]] for the full index.

## Agent Quick Start

AI agents should use [AGENTS.md](AGENTS.md) as the canonical rule set for this vault.

Equivalent mirrored files for common tools:

- [.github/copilot-instructions.md](.github/copilot-instructions.md)
- [.cursorrules](.cursorrules)
- [.clinerules](.clinerules)
- [.windsurfrules](.windsurfrules)
- [CLAUDE.md](CLAUDE.md)
- [CONVENTIONS.md](CONVENTIONS.md)

## What belongs in this repo

Install mechanics only — how to install and configure, not whether to.

Every sentence here answers **how**, never **whether**. Rationale for *why* a
tool, model, or approach was chosen lives elsewhere:

- decisions still in force → `homelab/docs/DECISIONS.md`
- superseded or dated snapshots → `skills-private/fleet-ops/references/settings-decisions-archive/`

Relocate rationale, never delete it. See `AGENTS.md` for the test and
worked examples.

Moving or renaming files here can break symlinks in tool config dirs — run
`check-repo-links` afterward.

## MacOS Computer Name

```shell
sudo scutil --set HostName MyComputerName
sudo scutil --set ComputerName MyComputerName
sudo scutil --set LocalHostName MyComputerName
```
