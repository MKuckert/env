# Personal Development Environment

Configuration, automation scripts and setup of my personal macOS development machine.

## Structure

| Path | Content |
|---|---|
| `dotfiles/` | bash, git, vim, tig and editorconfig settings; `.startup.d/` holds the startup steps |
| `ssh/` | SSH client config and allowed signers |
| `direnv/` | [direnv](https://direnv.net) config |
| `macos/init.sh` | macOS system defaults |
| `macos/brew/` | `Brewfile` with all packages, casks and App Store apps |
| `macos/terminal/` | Terminal.app profile |
| `macos/automation/shortcuts/` | macOS Shortcuts written in [Cherri](https://github.com/electrikmilk/cherri) |
| `macos/bin/cherri/` | Build script for the Cherri compiler |
| `colima/` | [Colima](https://github.com/abiosoft/colima) VM profiles |
| `lazydocker/` | [lazydocker](https://github.com/jesseduffield/lazydocker) config |
| `.sandbox/`, `run_harness.sh` | [nono](https://nono.sh) sandbox for running an AI agent in this repository |
| `claude/` | Claude Code status line; `cswap.sh` installs claude-swap |
| `claude-copilot-proxy/` | Runs Claude Code against GitHub Copilot models |
| `omlx/` | [oMLX](https://github.com/jundot/omlx) inference server settings |
| `llama.cpp/` | Build and serve scripts for [llama.cpp](https://github.com/ggml-org/llama.cpp) |
| `splash/` | Serve script for [splash](https://github.com/incoai/splash) |
| `llama-benchy/` | Local LLM benchmark script (`bench.sh`) and results by date |
| `hound/` | Setup, start and stop scripts for the hound MCP server (web search) |
| `manifest/` | Setup, start, stop and backup scripts for [Manifest](https://github.com/mnfst/manifest) |
| `plans/` | Archived implementation plans |

Submodules:

| Path | Content |
|---|---|
| `background-run/` | [backgrounded](https://github.com/MKuckert/backgrounded): runs commands as background services |
| `docker/sandbox/` | [sbx-here](https://github.com/MKuckert/sbx-here): opens a Docker Sandbox for the current workspace |
| `models/` | [Model presets](https://github.com/MKuckert/models) for llama.cpp |
| `nono/` | [nono-here](https://github.com/MKuckert/nono-here): provisions `.sandbox/` in any project |

## Setup

The scripts expect this repository at `~/env`. Run all commands from there.

```bash
git clone --recurse-submodules git@github.com:MKuckert/env.git ~/env
cd ~/env
```

### 1. macOS defaults

Review `macos/init.sh` first: it changes many system settings and restarts apps such as Finder and Chrome.

```bash
macos/init.sh
```

### 2. Homebrew

```bash
brew bundle --file macos/brew/Brewfile

BREW_PREFIX=$(brew --prefix)
ln -s "${BREW_PREFIX}/bin/gsha256sum" "${BREW_PREFIX}/bin/sha256sum"

# Use the Homebrew bash as login shell
grep -qxF "${BREW_PREFIX}/bin/bash" /etc/shells || echo "${BREW_PREFIX}/bin/bash" | sudo tee -a /etc/shells
chsh -s "${BREW_PREFIX}/bin/bash"

# Upgrade every 12 hours while on AC power; --sudo lets it upgrade casks and may ask for a password
brew autoupdate start 43200 --immediate --upgrade --cleanup --ac-only --sudo
```

To make `docker buildx` available, add this to `~/.docker/config.json`:

```json
"cliPluginsExtraDirs": ["/opt/homebrew/lib/docker/cli-plugins"]
```

### 3. Symlinks

Copy `dotfiles/.env.example` to `dotfiles/.env` and fill in your secrets. `.env` is ignored by git.

```bash
mkdir -p ~/.config/bash_completion.d ~/.ssh ~/.omlx

# Includes .startup.d
find "$(pwd)/dotfiles" -maxdepth 1 -name ".*" -exec ln -sf {} "$HOME" \;

ln -s "$(pwd)/ssh/config" "$(pwd)/ssh/allowed_signers" ~/.ssh/
ln -s "$(pwd)/direnv" "$(pwd)/lazydocker" ~/.config/
ln -s "$(pwd)/omlx/settings.json" ~/.omlx/
ln -s "$(pwd)/colima" ~/.colima
```

### 4. Containers

```bash
colima completion bash > ~/.config/bash_completion.d/colima
colima start containerd
colima -p containerd nerdctl install
```

| Profile | Runtime | VM | Notes |
|---|---|---|---|
| `containerd` | `nerdctl` | vz, virtiofs | Started by `STARTUP` |
| `docker` | `docker` | vz, virtiofs | Faster in theory, but has file system failures in practice |
| `docker-qemu` | `docker` | qemu, 9p | Slower but more stable |

The `lazydocker` alias runs lazydocker in a container. On ARM, [build the image yourself](https://github.com/jesseduffield/lazydocker#docker) first.

## Usage

### Startup

`STARTUP` runs every script in `~/.startup.d/` in filename order and stops at the first failure: load SSH keys, start Colima, start oMLX, upgrade casks. Scripts must be executable.

### Sandboxed agent

```bash
./run_harness.sh [ARGS...]
```

Runs the command set in `.sandbox/defaults.sh` inside a nono sandbox, with this repository as the workspace. It is still set to `opencode`, which the `Brewfile` no longer installs. The first run copies `.sandbox/profile.template.json` to `profile.json` (ignored by git) for local changes. `.sandbox/hooks/` starts and stops the web search MCP gateway on port 12100.

### Local LLMs

| Command | Purpose |
|---|---|
| `backgrounded.sh start omlx omlx serve` | Start oMLX, the default server |
| `splash/serve.sh` | Start splash |
| `llama.cpp/build.sh` | Clone or update, then build to `~/repos/llama.cpp/build/bin` |
| `llama.cpp/serve.sh` | Start `llama-server`, which must be on the `PATH` |
| `llama-benchy/bench.sh all` | Run the benchmarks |

Ports are defined in `dotfiles/.exports`; `PORTS` prints most of them.

### Manifest and hound

`start.sh` clones or updates the project in `~/repos`, then starts its containers; `stop.sh` stops them. Manifest needs `~/repos/manifest/docker/.env`. `manifest/backup.sh` dumps its database to `manifest/backup/`.

### Shortcuts

| Shortcut | Effect |
|---|---|
| `env-open` / `env-close` | Open or quit Zed and Terminal, start or stop oMLX; both restart Colima |
| `mail-start` / `mail-stop` | Open or quit Teams, Outlook and Mattermost; start also opens the time logger |
| `meeting-start` / `meeting-stop` | Pause media and open Teams, or quit Teams |
| `private-start` / `private-stop` | Open or quit Steam; on the home Wi-Fi, start also mounts the share and syncs files |
| `text-transform` | Dictate or paste text, then optionally translate it |

Build the compiler, then compile and import all shortcuts. Each import needs a confirmation:

```bash
macos/bin/cherri/build.sh
find macos/automation/shortcuts -name '*-*.cherri' -exec ~/repos/cherri/cherri {} --open \;
```

To find an app's bundle ID for `lib/appids.cherri`: `osascript -e 'id of app "APPNAME"'`

## Adjust before using this yourself

- Paths containing `/Users/mkuckert`: `git grep /Users/mkuckert`
- Identities and paths in `dotfiles/.gitconfig*` and `ssh/`
- SSH key paths in `dotfiles/.startup.d/10-ssh-keys.sh`
- Wi-Fi name, share and app IDs in `macos/automation/shortcuts/`

## Credits

Some of the `dotfiles` and `macos/init.sh` are based on [Mathias Bynens' dotfiles](https://github.com/mathiasbynens/dotfiles), heavily modified.
