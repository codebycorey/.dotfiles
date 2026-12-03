# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

macOS dotfiles repository using [GNU Stow](https://www.gnu.org/software/stow/) for symlink management. Dotfiles in `home/` are symlinked to `$HOME` via stow, preserving directory structure.

## Key Commands

```bash
# Apply dotfiles
./setup.sh

# Apply only stow symlinks
./dotfiles.sh

# Remove symlinks
./dotfiles.sh --clean

# Dry run (preview changes)
./dotfiles.sh --dry-run

# Full machine bootstrap (Xcode, Homebrew, packages, Rust, dotfiles)
./bootstrap.sh

# Dump current Homebrew state to macos/Brewfile
brewdump
```

## Architecture

### Stow Symlink System

`dotfiles.sh` runs `stow -R` from `home/` targeting `$HOME`. Flags: `--dry-run`/`-n`, `--clean`/`-c` (unstow), `--adopt` (pull conflicting existing files into the repo, then prompt whether to restore repo versions via `git checkout -- home`; non-interactive runs skip the restore). `setup.sh` orchestrates directory creation, nvim clone, macOS preferences, dotfiles application (forwarding its arguments to `dotfiles.sh`), `~/.gitconfig.local` creation, `chmod +x` on scripts/hooks, and TPM plugin install.

**Gotcha:** `~/.claude/skills` is a real directory (it also holds symlinks to `~/.agents/skills/*` installed by other tools), so Stow links each skill individually instead of folding the directory. A newly added skill (or any new file in a non-folded directory) is not active until `./dotfiles.sh` is re-run. This already happened: 4 skills and `statusline-command.sh` went unlinked for months.

### Neovim Config

Neovim config ([vinevim](https://github.com/codebycorey/vinevim)) is cloned directly to `~/.config/nvim` by `setup.sh`. It is a separate repo — **do not modify files in that directory**.

### Shell Configuration

ZSH is the shell. Two main config files:

- **`.zshenv`** — PATH (`~/.local/bin`, `~/.cargo/bin`, `/opt/homebrew/bin`) and default programs (EDITOR=nvim)
- **`.zshrc`** — sources `~/.config/shell/aliases`, sets zsh options, history, completions, starship prompt, fnm, and zsh plugins

Shell aliases and functions live in a single file: `home/.config/shell/aliases`. Key functions:

- **`np <name>`** — create new project in `~/projects/<name>`, init git, print next steps. Use the sessionizer hotkey (`Ctrl-f` / `prefix f`) to switch to it.

### Project Layout

- `~/projects/<name>` — flat, one folder per venture/project, each a single repo (monorepo if a venture has several apps)
- `~/projects/scratch` — throwaway files, not a repo (never archived)
- `~/src/<name>` — third-party repos cloned for reference, not own code
- `~/archives/<name>` — archived projects
- A venture needing multiple repos becomes `~/projects/<venture>/<repo>`; tmux-sessionizer scans `~/projects` to depth 2

### Custom Scripts (`home/.local/bin/`)

- `tmux-sessionizer` — enhanced fzf-based tmux session picker with rich previews, session management, and per-project layout support (bound to `Ctrl-f` in zsh and `prefix f` in tmux). Edit `INCLUDE_PATHS` and `EXTRA_PATHS` arrays to change listed directories. Supports `.tmux-layout.sh` files for automated workspace setup.
- `tmux-sessionizer-preview` — preview script for tmux-sessionizer showing git info, project type, and session status
- `tmux-layout-helpers` — shared layout functions (`window`, `pane`, `run_command`) sourced by tmux-sessionizer. Not a standalone script.
- `tmux-command-palette` — fzf popup menu of common tmux actions (bound to `prefix P`)
- `tmux-capture-context` — captures pane output and pipes to Claude Code for analysis (bound to `prefix C`)
- `archive-project` — moves a project from `~/projects/<name>` to `~/archives/`, kills active tmux session; refuses `scratch` and refuses if the destination exists
- `unarchive-project` — restores a project from `~/archives/` to `~/projects/<name>`; refuses if the destination exists
- `claude-cleanup` — kills orphaned Claude Code processes (no controlling TTY). Use `--dry-run` to preview, `--all` to kill everything.
- `notify-run` — wrapper that runs a command and sends macOS notification on completion with duration and exit status (aliased as `nrun`)
- `brewdump` — dumps current Homebrew state to `macos/Brewfile`
- `delete-branches.sh` — fzf-based git branch cleanup

### Claude Code Config (`home/.claude/`)

Stowed to `~/.claude/`, merging alongside Claude Code's own files (`projects/`, etc.):

- **`settings.json`** — tracked and symlinked into `~/.claude/settings.json`. Holds hooks, permissions, statusLine, plugins, and model/effort settings. When Claude Code changes a setting at runtime (`/config`, `/model` effort, etc.) the write goes through the symlink into the repo, so `git status` shows it modified — review and commit or revert those diffs.
- **`commands/`** — Slash commands: `/blog-notes` (save a blog-worthy insight), `/commit` (conventional commit from staged changes), `/dotfiles` (dotfiles repo help), `/kickoff` (load context and plan at session start), `/pr` (create GitHub PR), `/retro` (post-feature retrospective), `/review` (review code changes), `/tidy` (clean up without behavior change)
- **`skills/`** — Skills (each `<name>/SKILL.md`):
    - `changelog` — generate release notes from git history
    - `deep-research` — research a topic via a researcher subagent, keeping context clean
    - `fix-issue` — fix a GitHub issue end-to-end and open a PR
    - `handoff` — write a session handoff document for continuity
    - `project-init` — detect tech stack and generate Claude Code config for a project
    - `team-blueprints` — reusable multi-agent team patterns (feature, bug-hunt, refactor, review)
    - `tmux-layout` — generate per-project `.tmux-layout.sh` files
    - `worktree` — manage git worktrees as sibling directories (`init`, `list`, `deliver`, `cleanup`)
- **`agents/`** — Subagents: `architect`, `docs-writer`, `implementer`, `researcher`, `reviewer`, `test-writer`
- **`rules/`** — Rules: `coding-style`, `git-workflow`, `shell-scripts`, `agent-workflow`
- **`hooks/`** — Hook scripts, wired up in `settings.json`:
    - `block-destructive.sh` — PreToolUse (Bash): denies `rm -rf /`, force push, `git reset --hard`, `DROP TABLE`, etc.
    - `format-on-edit.sh` — PostToolUse (Edit/Write): runs the matching formatter (prettier, gofmt, black/ruff, stylua, shfmt, rustfmt) if installed
    - `notify-macos.sh` — Notification: macOS notification when Claude needs attention
    - `session-context.sh` — SessionStart: prints branch, recent commits, uncommitted changes, and a `.handoff.md` hint
- **`statusline-command.sh`** — status line showing model, git branch, and context usage %

### Tool Configs

- **tmux** (`home/.tmux.conf`) — prefix is `C-Space`, uses TPM plugins (catppuccin, vim-tmux-navigator, resurrect, continuum, extrakto, thumbs), gitmux status bar integration. Key bindings: `prefix f` sessionizer, `prefix P` command palette, `prefix C` context capture, `prefix T` thumbs, `prefix Tab` extrakto, `prefix Space` last window toggle, `prefix S` sync panes, `prefix </>` reorder windows.
- **gitmux** (`home/.gitmux.conf`) — git status in tmux status bar with catppuccin mocha colors
- **wezterm** (`home/.config/wezterm/`) — Lua config with separate colorschemes module
- **starship** (`home/.config/starship.toml`) — prompt theme
- **aerospace** (`home/.config/aerospace/`) — tiling window manager

### macOS Setup

`macos/macos.sh` configures system preferences (Finder, Dock, keyboard repeat rate) and sets up 1Password SSH agent. `macos/Brewfile` is the declarative package list — update it with `brewdump` after installing/removing packages.

## Conventions

- Indent with 4 spaces (see `.editorconfig`)
- Shell scripts use `#!/usr/bin/env bash` (or `zsh` for shell configs)
- Configs targeting `$HOME` go in `home/` mirroring the home directory structure
- Machine-specific git config (user.name, email, signing) goes in `~/.gitconfig.local` (included by the stowed `.gitconfig`)
