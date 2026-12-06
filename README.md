# dotfiles

Nix Flakes + Home Manager + nix-darwin dotfiles for macOS (Apple Silicon) and ParrotOS (ARM). Nix installs packages and symlinks the config files in this repository into `$HOME`.

New machine: [docs/bootstrap.md](docs/bootstrap.md)

## Layout

| Path | Contents |
|---|---|
| `.config/`, `.zshenv`, `.gitconfig`, `.vimrc` | Config files, symlinked into `$HOME` |
| `modules/home.nix` | Packages and the symlink table (Home Manager) |
| `modules/darwin.nix` | macOS defaults and Homebrew casks (nix-darwin) |
| `modules/plasma.nix` | KDE Plasma settings (ParrotOS) |
| `scripts/` | Personal commands, linked into `~/.local/bin` |
| `profiles.nix` | Profiles: `macos`, `parrot` |

## Usage

Edits to config files take effect immediately. Rebuild only when adding a package or a link, or when changing system settings:

```bash
make home-switch     # packages and symlinks (Home Manager)
make darwin-switch   # macOS defaults and casks (nix-darwin, sudo)
```

Design rules and how to add a tool: [CLAUDE.md](CLAUDE.md)
