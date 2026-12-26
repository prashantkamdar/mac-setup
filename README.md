# mac-setup

**Reproducible macOS setup** using `setup.sh` + `Brewfile`. Installs a modern terminal environment, AI/ML tools, multiple editors, and power-user utilities.

Run once on a new machine to get consistent setup across devices.

## What it installs

### Shell
- **zsh** (macOS default)
- **Oh My Zsh** — framework for managing zsh config
- **Powerlevel10k** — prompt theme (lean style, instant prompt enabled)

### Oh My Zsh plugins
| Plugin | Purpose |
|--------|---------|
| `git` | Git aliases and helpers |
| `docker` | Docker completions |
| `docker-compose` | docker-compose completions |
| `npm` / `node` | npm/node completions |
| `zsh-autosuggestions` | Fish-style command suggestions |
| `zsh-syntax-highlighting` | Syntax colouring as you type |
| `zsh-completions` | Extra completion definitions |

### CLI tools (via Homebrew + Brewfile)
| Tool | Purpose |
|------|---------|
| `eza` | Better `ls` (aliased as `ls`/`ll`/`lt`) |
| `bat` | Better `cat` with syntax highlighting |
| `fd` | Better `find` |
| `ripgrep` (`rg`) | Better `grep` |
| `fzf` | Fuzzy finder |
| `glow` | Markdown viewer in terminal |
| `zoxide` | Smarter `cd` (`z`) |
| `atuin` | Intelligent shell history (replaces Ctrl+R) |
| `btop`/`htop`/`bottom`/`gtop` | Multiple system monitors |
| `mlx` + `mlx-c` | Apple's ML framework for Apple Silicon |
| `node` | Node.js runtime |
| `python@3.14` + `python@3.15` | Python runtimes |
| `ollama` | Run LLMs locally |
| `opencode` | AI coding agent (this environment) |

**Maintenance**: Edit `Brewfile` to add/remove packages. Much easier than updating the script.

### GUI apps (via Homebrew Cask in Brewfile)
- **AltTab** — Windows-style alt-tab switcher
- **Grok Build** (aka Cursor) — AI-first code editor
- **Unsloth** — Desktop app for fast LLM fine-tuning
- **Draw Things** — Local AI image generation
- **Evernote** — Note taking
- **Firefox**
- **ForkLift** — Advanced file manager / FTP client
- **iTerm2** (with full custom config + Catppuccin Frappé theme)
- **OpenLogi** — Local-first Logitech device manager (better than Options+)
- **Postman**
- **Sublime Text**
- **TablePlus** — Database GUI
- **Visual Studio Code**
- **WailBrew** — Beautiful GUI for managing Homebrew packages
- **JetBrains Mono Nerd Font** + **MesloLGS NF** (for Powerlevel10k & iTerm2)

**Cursor CLI** also installed via official installer.

### iTerm2 + Powerlevel10k
- Full preferences exported in `com.googlecode.iterm2.plist` (Catppuccin Frappé theme, profiles, etc.)
- Script automatically imports the plist
- **Powerlevel10k** with lean style + instant prompt
- MesloLGS NF font configured

### Dotfiles written
| File | Purpose |
|------|---------|
| `~/.zprofile` | Homebrew initialization for Apple Silicon |
| `~/.zshrc` | Oh My Zsh + plugins, aliases, fzf/zoxide/atuin init, `cursor-chats` helper |
| `~/.p10k.zsh` | Powerlevel10k configuration |

**Note**: The `cursor-chats` function parses Cursor/Grok Build agent transcripts. It may need minor path updates if your AI editor uses a different data directory.

## Aliases

```zsh
ls   → eza --icons
ll   → eza -la --icons --git
lt   → eza --tree --icons --level=2
cat  → bat --paging=never
find → fd
grep → rg
gtop → TERM=xterm gtop
```

## Usage

```bash
chmod +x setup.sh && ./setup.sh
```

After completion, open a **new terminal window** (or tab). 

If the prompt looks broken, run `p10k configure`.

To add new tools in the future:
1. Install manually with `brew install ...` or `brew install --cask ...`
2. Add the line to `Brewfile`
3. Commit the updated `Brewfile`

## Notes

- **Brewfile driven**: All packages are declared in `Brewfile`. `setup.sh` runs `brew bundle`.
- Fully **idempotent** and safe to re-run on existing machines (brew bundle skips installed items).
- Designed primarily for **Apple Silicon** (`/opt/homebrew`) but detects existing Homebrew.
- Includes rich local AI/ML stack (Ollama + MLX + Unsloth) and multiple AI coding tools.
- No secrets or credentials embedded. Safe to share publicly.
- The `com.googlecode.iterm2.plist` should stay next to `setup.sh`.
