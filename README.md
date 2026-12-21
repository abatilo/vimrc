# vimrc
This repository is used for saving the vim settings I prefer to use.

It's slowly evolving into a set of scripts for anything I feel needs to be on a
development machine.

## Prerequisites

Or on macOS install regular [brew](https://brew.sh/):
```
/usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"
```

Install zsh:
```
https://github.com/robbyrussell/oh-my-zsh/wiki/Installing-ZSH#install-and-set-up-zsh-as-default
```

Install [oh-my-zsh](https://github.com/ohmyzsh/ohmyzsh):
```
sh -c "$(curl -fsSL https://raw.githubusercontent.com/robbyrussell/oh-my-zsh/master/tools/install.sh)"
```

Install [icon patched Inconsolata](https://github.com/ryanoasis/nerd-fonts/releases/download/v3.3.0/Inconsolata.zip)

Install fzf:
https://github.com/junegunn/fzf/tree/a0b42e6538092dc6dea9f918a7a74c9408e44d4c#using-git

## MacOS Only
Disable font smoothing so that your letters stop looking as fat:
```
defaults -currentHost write -g AppleFontSmoothing -int 0
```

## Setup

Install `jq`, `uv`, and a Codex CLI that supports `codex plugin add`.
Then install the repository-pinned tools and set up the configuration.

```bash
mise install
./install.sh
```

The installer symlinks `AGENTS.md` to `~/.codex/AGENTS.md` and
`~/.claude/CLAUDE.md`. If you set `CODEX_HOME`, the installer uses that
directory in place of `~/.codex`. Edits to `AGENTS.md` are available
through both links without rerunning the installer.

The installer merges `claude_settings.json` into `~/.claude/settings.json`.
The merge sets the tracked keys and keeps all other keys, such as the model
that Claude Code saves on each machine. The merge does not remove a key from
`~/.claude/settings.json` when the key leaves `claude_settings.json`. Run the
installer again after an edit to `claude_settings.json`.

## abatilo-core

The [Codex installer](lib/codex.sh) registers this checkout as the
`abatilo-plugins` marketplace and installs `abatilo-core`. It leaves
personal skills alone. If you have copies from an earlier install, move
those copies out of `~/.codex/skills/` to avoid duplicate entries.

To refresh only the Codex plugin after updating this checkout, run
`codex plugin add abatilo-core@abatilo-plugins`.

For a new Claude Code installation, run
`claude plugin install abatilo-core --marketplace "$PWD"` from the
repository root to use the same checkout. Start a new session in each
client to use the installed skills.

| Task | Codex | Claude Code |
|---|---|---|
| Review the staged changes | `$abatilo-core:cs-review staged` | `/abatilo-core:cs-review staged` |
| Trace a behavior | `$abatilo-core:trace-code <behavior>` | `/abatilo-core:trace-code <behavior>` |
| Review a change for simplifications | `$abatilo-core:semantic-compression <change>` | `/abatilo-core:semantic-compression <change>` |

`cs-review` uses the same three [reviewer guides](plugins/abatilo-core/agents)
in both clients. Claude Code registers them as named agents. Other
reviewers can read the guides directly. When delegation is unavailable,
one reviewer applies each guide in turn.

`semantic-compression` uses the bundled `trace-code` skill to follow
affected calls through existing code, including code outside the diff.
