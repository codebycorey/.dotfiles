# .dotfiles

My macOS dotfiles. Files in `home/` are symlinked into `$HOME` with [GNU Stow](https://www.gnu.org/software/stow/), so the repo is the source of truth across machines.

## Install

```bash
git clone git@github.com:codebycorey/dotfiles.git ~/.dotfiles
cd ~/.dotfiles
```

Then pick one:

```bash
./bootstrap.sh   # fresh machine: Xcode CLI tools, Homebrew, Brewfile, Rust, then setup.sh
./setup.sh       # existing machine: folders, nvim config, macOS prefs, symlinks, git identity
./dotfiles.sh    # symlinks only (needs stow: brew install stow)
```

`dotfiles.sh` options: `--dry-run` (preview), `--clean` (remove symlinks), `--adopt` (take over existing files, then offer to restore repo versions).

After adding a new file under `home/`, re-run `./dotfiles.sh` to link it.

See [CLAUDE.md](CLAUDE.md) for repo layout and details.
