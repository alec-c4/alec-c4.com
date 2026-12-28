---
title: 'macOS setup for hackers and power users (Golden Gate edition) #2'
description: 'My Apple silicon development setup: Homebrew, Ghostty, Fish, mise, Git, VSCodium, containers and AI coding tools.'
pubDate: 2026-12-29
slug: 2026-12-29-macos-golden-gate-for-hackers-2
tags: ['Apple', 'macOS', 'development automation', 'ruby', 'AI']
series:
  id: 'macos-golden-gate-for-hackers'
  order: 2
---

In [Part 1](/posts/2026-12-28-macos-golden-gate-for-hackers) we went through the macOS settings and everyday apps. Now let's get to the interesting stuff.

My 2024 setup was based on Warp, Zsh, Oh My Zsh, Powerlevel10k and quite a few shell configuration files. These days I use Ghostty, Fish, Starship and mise. I still build applications in Ruby on Rails and JavaScript/TypeScript, but the machine also has Elixir, Go, Gleam and Rust, plus AI coding tools that didn't exist in quite the same form two years ago.

This is based on what's installed and configured on my MacBook Pro as of December 2026. It isn't a list of every interesting tool on GitHub. I have enough tools to learn as it is.

## Install the basics

Start with Apple's command line tools. Open Terminal.app and run:

```sh
xcode-select --install
```

If they're already installed, macOS will tell you. Get Xcode itself from the App Store or Apple's developer site if you need native development tools. Launch it once and follow its first-run prompts.

Next install [Homebrew](https://brew.sh/). The command on the official website is:

```sh
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```

Review the installer before executing it if your security policy requires it. Follow the PATH instructions printed by Homebrew. On a typical Apple silicon installation Homebrew lives under `/opt/homebrew`.

In Zsh, macOS's default shell, the following usually belongs in `~/.zprofile`:

```sh
eval "$(/opt/homebrew/bin/brew shellenv)"
```

In Fish, the equivalent is:

```fish
/opt/homebrew/bin/brew shellenv | source
```

Check `brew --prefix` if you aren't sure which Homebrew installation you're using. Avoid mixing Intel and ARM tooling unnecessarily.

## Brewfile

A [Brewfile](https://docs.brew.sh/Brew-Bundle-and-Brewfile) is one of the best ways to document your workstation. Instead of writing down a giant list of dependencies, keep the formulae and applications you explicitly want.

Here's my Brewfile, without the software I've stopped using. I use mise for runtime versions, so Node, Bun and the other languages aren't in it.

```ruby
# ============================================================
# DEVELOPMENT TOOLS
# ============================================================

# Version Control & Git
brew 'gh'                       # https://cli.github.com
brew 'git-delta'                # https://github.com/dandavison/delta
brew 'lazygit'                  # https://github.com/jesseduffield/lazygit

# Development Environment
brew 'lefthook'                 # https://github.com/evilmartians/lefthook
brew 'mise'                     # https://mise.jdx.dev
brew 'neovim'                   # https://neovim.io
brew 'opencode'                 # https://opencode.ai
brew 'pipx'                     # https://pipx.pypa.io
brew 'shellcheck'               # https://www.shellcheck.net
brew 'uv'                       # https://docs.astral.sh/uv
brew 'witr'                     # https://github.com/pranshuparmar/witr

# Infrastructure
brew 'ansible'                  # https://www.ansible.com
brew 'ansible-lint'             # https://ansible.readthedocs.io/projects/lint

# Database Tools
brew 'pgcli' # https://www.pgcli.com

# Image Processing
brew 'imagemagick'              # https://imagemagick.org
brew 'graphviz'                 # https://graphviz.org/
brew 'vips'                     # https://www.libvips.org
brew 'typst'                    # https://typst.app

# Security & Scanning
brew 'osv-scanner' # https://google.github.io/osv-scanner

# Deployment & Cloud
brew 'vercel-cli' # https://vercel.com/cli

# JSON & Data Processing
brew 'jq'                       # https://jqlang.github.io/jq
brew 'yq'                       # https://github.com/mikefarah/yq

# ============================================================
# TERMINAL & CLI UTILITIES
# ============================================================

# File Navigation & Search
brew 'bat'                      # https://github.com/sharkdp/bat
brew 'fd'                       # https://github.com/sharkdp/fd
brew 'fzf'                      # https://github.com/junegunn/fzf
brew 'lsd'                      # https://github.com/lsd-rs/lsd
brew 'ripgrep'                  # https://github.com/BurntSushi/ripgrep
brew 'tree'                     # https://gitlab.com/OldManProgrammer/unix-tree
brew 'zoxide'                   # https://github.com/ajeetdsouza/zoxide

# Shell & Prompt
brew 'fish'                     # https://fishshell.com
brew 'starship'                 # https://starship.rs
brew 'zellij'                   # https://zellij.dev
brew 'herdr'                    # https://herdr.dev/

# Log Analysis & Monitoring
brew 'lnav' # https://lnav.org

# System Maintenance
brew 'chezmoi'                  # https://www.chezmoi.io
brew 'rip2'                     # https://github.com/MilesCranmer/rip2
brew 'topgrade'                 # https://github.com/topgrade-rs/topgrade

# Network Tools
brew 'nmap'                     # https://nmap.org
brew 'somo'                     # https://github.com/theopfr/somo
brew 'speedtest-cli'            # https://github.com/sivel/speedtest-cli
brew 'trippy'                   # https://trippy.cli.rs
brew 'wget'                     # https://www.gnu.org/software/wget
brew 'xh'                       # https://github.com/ducaale/xh
cask 'onexrayse'                # https://onexray.com/

# Media Download
brew 'yt-dlp' # https://github.com/yt-dlp/yt-dlp

# ============================================================
# MULTIMEDIA
# ============================================================

brew 'ffmpeg' # https://ffmpeg.org

# ============================================================
#  OFFICE AND TEXT TOOLS
# ============================================================

brew 'pandoc' # https://pandoc.org/

# ============================================================
# SECURITY & ENCRYPTION
# ============================================================

brew 'gnupg'                    # https://gnupg.org
brew 'pinentry-mac'             # https://github.com/GPGTools/pinentry

# ============================================================
# PACKAGE MANAGERS
# ============================================================

brew 'mas' # https://github.com/mas-cli/mas

# ============================================================
# DESKTOP APPLICATIONS
# ============================================================

# Password Management
cask '1password'              # https://1password.com
cask '1password-cli'          # https://1password.com/downloads/command-line

# Development
cask 'figma'                  # https://www.figma.com
cask 'github'                 # https://desktop.github.com
cask 'orbstack'               # https://orbstack.dev
cask 'tower'                  # https://www.git-tower.com
cask 'android-studio'         # https://developer.android.com/studio
cask 'vscodium'               # https://vscodium.com/
cask 'postgres-app'           # https://postgresapp.com

# Terminals
cask 'ghostty' # https://ghostty.org

# Fonts
cask 'font-fira-code-nerd-font'        # https://www.nerdfonts.com
cask 'font-hack-nerd-font'             # https://www.nerdfonts.com
cask 'font-jetbrains-mono-nerd-font'   # https://www.nerdfonts.com

# Browsers
cask 'firefox'                # https://www.mozilla.org/firefox
cask 'google-chrome'          # https://www.google.com/chrome
cask 'transmission'           # https://transmissionbt.com

# AI Tools
cask 'chatgpt'                # https://openai.com/chatgpt
cask 'claude'                 # https://claude.ai
cask 'claude-code'            # https://claude.ai/code
cask 'codex'                  # https://openai.com/codex
cask 'cursor'                 # https://cursor.com
cask 'cursor-cli'             # https://cursor.com/cli
cask 'perplexity'             # https://perplexity.ai/
cask 'herdr-app'              # https://herdr.dev/
cask 'lm-studio'              # https://lmstudio.ai
cask 't3-code'                # https://t3.codes

# Communication
cask 'telegram'               # https://telegram.org
cask 'zoom'                   # https://zoom.us

# Productivity
cask 'alcove'                 # https://tryalcove.com
cask 'antinote'               # https://antinote.io
cask 'batfi'                  # https://micropixels.software/batfi
cask 'dropbox'                # https://www.dropbox.com
cask 'handy'                  # https://handy.computer
cask 'keepingyouawake'        # https://keepingyouawake.app
cask 'microsoft-office'       # https://www.microsoft.com/microsoft-365
cask 'netnewswire'            # https://netnewswire.com
cask 'typora'                 # https://typora.io
cask 'the-unarchiver'         # https://theunarchiver.com
cask 'updf'                   # https://updf.com

# Media & Graphics
cask 'iina'                   # https://iina.io
cask 'imageoptim'             # https://imageoptim.com
cask 'shottr'                 # https://shottr.cc
cask 'spotify'                # https://spotify.com

# System Utilities
cask 'anydesk'                # https://anydesk.com
cask 'forklift'               # https://binarynights.com/forklift
cask 'pearcleaner'            # https://github.com/alienator88/Pearcleaner

# ============================================================
# APP STORE APPLICATIONS
# ============================================================

# Safari Extensions
mas '1Password for Safari', id: 1_569_813_296     # https://apps.apple.com/app/id1569813296
mas 'Craft Web Clipper', id: 6_748_613_311        # https://apps.apple.com/app/id6748613311
mas 'Refined GitHub', id: 1_519_867_270           # https://apps.apple.com/app/id1519867270

mas 'Craft', id: 1_487_937_127                    # https://apps.apple.com/app/id1487937127
mas 'DaisyDisk', id: 411_643_860                  # https://apps.apple.com/app/id411643860
mas 'Folder Quick Look', id: 6_753_110_395        # https://apps.apple.com/app/id6753110395
mas 'Pixelmator Pro', id: 1_289_583_905           # https://apps.apple.com/app/id1289583905
mas 'TestFlight', id: 899_247_664                 # https://apps.apple.com/app/id899247664
```

Copy this into `Brewfile`, remove what you don't need, then run:

```sh
brew bundle install
brew bundle check
```

Some applications still require their own licences, accounts and permissions. The `mas` entries install App Store applications by their store IDs; they need the mas CLI from the same Brewfile and an App Store account you're signed in to.

To generate a snapshot of packages on your own Mac:

```sh
brew bundle dump --file=Brewfile.snapshot
```

Use a new filename rather than overwriting your curated Brewfile. Review the output before committing it; it may include private taps or additional software.

For day-to-day maintenance:

```sh
brew search ripgrep
brew info ripgrep
brew outdated
brew update
brew upgrade
```

I also have [Topgrade](https://github.com/topgrade-rs/topgrade) for updating different package managers and tools. I run it with the default settings, without a configuration file. Updating everything is a pretty broad operation, so don't do it in the middle of a production incident.

## Terminal: Ghostty

There are plenty of good terminals: [iTerm2](https://iterm2.com/), [WezTerm](https://wezterm.org/), [kitty](https://sw.kovidgoyal.net/kitty/) and [Alacritty](https://alacritty.org/). The one I currently have installed is [Ghostty](https://ghostty.org/).

My Ghostty configuration is deliberately small. Here is `~/.config/ghostty/config`:

```ini
auto-update = download
auto-update-channel = stable

theme = catppuccin-macchiato.conf
font-size = 16

cursor-style = block
copy-on-select = clipboard

shell-integration = detect
shell-integration-features = cursor,sudo,title,ssh-terminfo,ssh-env

working-directory = home
window-inherit-working-directory = false
tab-inherit-working-directory = false
split-inherit-working-directory = true

window-decoration = auto
window-show-tab-bar = auto
window-new-tab-position = end
window-padding-balance = true
window-padding-x = 4
window-padding-y = 4
window-inherit-font-size = true

mouse-hide-while-typing = true

macos-option-as-alt = left
macos-titlebar-style = native

confirm-close-surface = true
quit-after-last-window-closed = true
maximize = true

keybind = global:ctrl+shift+grave_accent=toggle_quick_terminal
keybind = super+left=previous_tab
keybind = super+right=next_tab
keybind = super+r=clear_screen
```

The theme is Macchiato from [Catppuccin for Ghostty](https://github.com/catppuccin/ghostty). Download it before using this config:

```sh
mkdir -p ~/.config/ghostty/themes
curl -fsSL -o ~/.config/ghostty/themes/catppuccin-macchiato.conf \
  https://raw.githubusercontent.com/catppuccin/ghostty/main/themes/catppuccin-macchiato.conf
```

The repository also has Latte, Frappé and Mocha. If you don't want to download anything, Ghostty bundles its own version of the theme: use `theme = Catppuccin Macchiato` instead.

I have several Nerd Fonts installed (Hack, JetBrains Mono and Fira Code). Pick a family you like. For example, if you want to select Hack explicitly, add:

```ini
font-family = Hack Nerd Font Mono
```

This is an optional addition, not a line in my current Ghostty configuration. See [Ghostty's configuration reference](https://ghostty.org/docs/config) if a font or theme name differs on your installation.

The working-directory settings are useful: a split is usually another command within the same project, while a new window or tab is often a different activity, so those start in the home directory. I also keep the confirmation before closing a terminal. Losing a long-running process because of muscle memory isn't fun.

The global `` ctrl+shift+` `` shortcut opens Ghostty's quick terminal, a drop-down terminal over any app. The global shortcut needs Accessibility access for Ghostty in System Settings.

I have [Zellij](https://zellij.dev/) for terminal sessions I want to keep independent of individual windows. Useful for persistent workspaces, not necessarily for every tab.

## Fish and Starship

I switched from Zsh to [Fish](https://fishshell.com/). It has completions, syntax highlighting and autosuggestions out of the box, so I don't need a collection of plugins for the same job.

After installing Fish, run it directly with:

```sh
/opt/homebrew/bin/fish
```

If you're happy with it, select Fish in the terminal application's settings or make it your login shell. Check `which fish` and `cat /etc/shells`. If the former returns `/opt/homebrew/bin/fish` and that path isn't listed in the latter, add it before running `chsh`:

```sh
echo /opt/homebrew/bin/fish | sudo tee -a /etc/shells
chsh -s /opt/homebrew/bin/fish
```

Open a new session afterwards. Fish is not a POSIX shell; run Bash scripts with Bash rather than trying to translate every script into Fish.

Here's a simplified version of my `~/.config/fish/config.fish`:

```fish
fish_add_path /opt/homebrew/bin
fish_add_path /opt/homebrew/sbin
fish_add_path $HOME/.local/bin
fish_add_path $HOME/.bin

set -gx EDITOR nvim

if test -d /Applications/Postgres.app/Contents/Versions/latest/bin
    fish_add_path /Applications/Postgres.app/Contents/Versions/latest/bin
end

if type -q mise
    mise activate fish | source
end

if status is-interactive
    set -g fish_greeting ""
    type -q starship; and starship init fish | source
    type -q zoxide; and zoxide init fish | source
end
```

Keep the configuration modular in `~/.config/fish/conf.d/`. My actual setup has separate groups for Git, Rails, mise, pnpm, directory navigation and other commands.

Fish abbreviations expand to the full command as you type, so your history still contains something meaningful. These are some of mine:

```fish
# from several files in ~/.config/fish/conf.d/
abbr -a -- cl clear
abbr -a -- cp 'cp -i'
abbr -a -- cpp 'cp -R'
abbr -a -- mv 'mv -i'
abbr -a -- zj zellij
abbr -a -- cm chezmoi
abbr -a -- cat 'bat --paging=never --style=plain'
abbr -a -- ls lsd
abbr -a -- l 'lsd -1a'
abbr -a -- la 'lsd -lha'
abbr -a -- gs 'git status'
abbr -a -- gpr 'git pull --rebase'
abbr -a -- mr 'mise run'
abbr -a -- mt 'mise run test'
abbr -a -- ml 'mise run lint'
abbr -a -- r rails
abbr -a -- rs 'rails server'
abbr -a -- rt 'rails test'
```

They're interactive conveniences, not something I would put into shell scripts. I wouldn't recommend short aliases for destructive database or filesystem operations.

### Starship

Instead of Powerlevel10k, I use [Starship](https://starship.rs/). It's independent of the shell, so you can take the same prompt to another system. My prompt has the directory and a small arrow on the left, with Git state on the right.

Here is a compact excerpt for `~/.config/starship.toml`:

```toml
add_newline = false
command_timeout = 1000
format = "$directory$character"
right_format = "$git_branch$git_commit$git_state$git_metrics$git_status"

[line_break]
disabled = true

[package]
disabled = true

[directory]
style = "bold #06ACFB"
truncate_to_repo = true
format = '[$path]($style) '

[git_branch]
style = "bold #60D701"
symbol = " "
format = '[$symbol\[$branch\]]($style) '

[git_status]
format = '([$all_status$ahead_behind]($style))'

[character]
success_symbol = "[❯](#60D701)"
error_symbol = "[❯](#FF0000)"
```

A few other useful CLI tools in the Brewfile:

- `fd` and `rg` – find files and search their contents.
- `bat` and `lsd` – source files and directory listings.
- `fzf` – interactive filtering.
- `zoxide` – jump to recently used directories.
- `xh` – make HTTP requests from the console.
- `lnav` – navigate logs without opening them in an editor.
- `jq` and `yq` – inspect JSON and YAML.
- `rip2` – move items to a recoverable graveyard rather than immediately removing them. Learn how restoration works before relying on it.

## One runtime manager: mise

In my old guide I had separate tooling for Ruby and Node. These days I use [mise](https://mise.jdx.dev/) for runtime versions, environment configuration and project tasks.

Install it with Homebrew and activate it as shown in the Fish configuration above. My global config uses `latest` for Bun, Go, Node, Rust, Ruby, Erlang, Elixir and Gleam. The resolved global versions on my machine as of this writing are Ruby 4.1.0, Bun 1.5.0, Node 26.15.1, Go 1.27.5, Rust 1.101.0, Erlang 29.2.1, Elixir 1.20.5-otp-29 and Gleam 1.19.2.

I wouldn't recommend `latest` in a team project. The point of a runtime manager is to give everyone a reproducible environment. For a workstation you could start with:

```fish
mise use --global ruby@4.1.0 node@24 bun@1.5.0
mise ls
ruby --version
node --version
bun --version
```

Node 24 here is an example of choosing an LTS line for compatibility, not the global Node version on my own computer.

Commit a project-level `mise.toml` with explicit versions. For example, in an existing Rails project with a Bun-powered frontend:

```toml
[tools]
ruby = "4.1.0"
bun = "1.5.0"

[tasks.install]
run = ["bundle install", "bun install"]

[tasks.dev]
run = "bin/dev"

[tasks.test]
run = "bundle exec rspec"

[tasks.lint]
run = "bundle exec rubocop"
```

Then:

```fish
mise install
mise run install
mise run test
mise run lint
mise run dev
```

Adapt these tasks to the application (this example assumes RSpec, Bun and `bin/dev`). The nice thing is that you can use the same task names across projects, even if their underlying technologies are completely different.

If another program doesn't load your interactive Fish config, use `mise exec -- ruby --version`, or configure mise's shims where appropriate. Inspect unfamiliar mise configuration before executing tasks; a task can run arbitrary commands.

## Git

Most of the work happens in Git, so I like it to be comfortable from both a GUI and the console. Tower, GitHub Desktop, LazyGit and `gh` are on my Mac. I use [delta](https://dandavison.github.io/delta/) to make diffs easier to read.

Here are the useful bits of my `~/.gitconfig`, without my identity or signing-key details:

```ini
[init]
    defaultBranch = master

[core]
    pager = delta

[interactive]
    diffFilter = delta --color-only

[delta]
    navigate = true
    side-by-side = true

[pull]
    rebase = true

[merge]
    conflictstyle = diff3
```

Yes, my default branch is still `master`. Follow the naming convention of the project you're working on. The setting only affects newly initialised repositories. Rebase is a personal preference, not a reason to rewrite shared history without coordinating with the team.

### Signing commits

I sign my commits with GPG. Both `gnupg` and `pinentry-mac` are in the Brewfile. `pinentry-mac` asks for the passphrase in a native macOS window and can save it in Keychain, so signing also works from GUI apps and editors that have no terminal to ask in. GPG doesn't pick it up by itself; add it to the agent's configuration and restart the agent:

```sh
mkdir -p -m 700 ~/.gnupg
echo "pinentry-program /opt/homebrew/bin/pinentry-mac" >> ~/.gnupg/gpg-agent.conf
gpgconf --kill gpg-agent
```

Create a key that expires in two years, using an email address that's verified in your GitHub account, and find its fingerprint:

```sh
gpg --quick-generate-key "Jane Doe <jane@example.com>" default default 2y
gpg --list-secret-keys
```

Tell Git to use it (replace the placeholder):

```sh
git config --global gpg.format openpgp
git config --global user.signingkey YOUR_KEY_FINGERPRINT
git config --global commit.gpgsign true
```

Copy the public key, add it to [GitHub](https://github.com/settings/keys) or your provider, then make a commit and check the signature:

```sh
gpg --armor --export YOUR_KEY_FINGERPRINT | pbcopy
git log --show-signature -1
```

Back up the private key right away, and never commit it. The [GPG section of my Sequoia guide](/posts/2024-12-14-macos-sequoia-for-hackers-2#gpg) shows how to export and import it. If you don't need GPG for anything else, SSH commit signing is a simpler alternative.

## VSCodium and Neovim

I have [VSCodium](https://vscodium.com/) installed, with Neovim on [LazyVim](https://www.lazyvim.org/) as my shell editor. VSCodium is a community-built distribution of the VS Code source, without Microsoft's proprietary branding and telemetry configuration. It normally uses Open VSX rather than the Microsoft marketplace, so not every extension is available or licensed for use there.

A few editor preferences from my `settings.json`:

```json
{
  "files.autoSave": "afterDelay",
  "files.autoSaveDelay": 1000,
  "files.insertFinalNewline": true,
  "files.trimTrailingWhitespace": true,
  "editor.fontSize": 16,
  "editor.minimap.enabled": false,
  "editor.stickyScroll.enabled": true,
  "terminal.integrated.defaultProfile.osx": "fish",
  "terminal.integrated.fontFamily": "JetBrainsMono NFM",
  "window.autoDetectColorScheme": true,
  "git.autofetch": true,
  "workbench.colorTheme": "Panda Syntax",
  "workbench.iconTheme": "material-icon-theme",
  "[javascript][javascriptreact][typescript][typescriptreact][svelte][jsonc]": {
    "editor.defaultFormatter": "esbenp.prettier-vscode",
    "editor.formatOnSave": true
  },
  "[ruby]": {
    "editor.formatOnSave": true
  },
  "rubyLsp.rubyVersionManager": {
    "identifier": "mise"
  }
}
```

Ruby LSP picks up the Ruby version from mise, so the editor and the terminal use the same Ruby.

The terminal font is JetBrains Mono from Nerd Fonts, one of the font casks in the Brewfile. Install the fonts and themes you choose; make sure a Fish terminal profile is available before selecting it. Set formatters on a language or project basis.

Some of the extensions currently installed:

- `shopify.ruby-lsp`, `koichisasada.vscode-rdbg`, `sorbet.sorbet-vscode-extension` – Ruby language tooling, debugging and Sorbet when the project uses it.
- `svelte.svelte-vscode`, `astro-build.astro-vscode` – web frameworks.
- `bradlc.vscode-tailwindcss`, `dbaeumer.vscode-eslint`, `esbenp.prettier-vscode` – frontend tooling and formatters.
- `golang.go`, `oven.bun-vscode`, `hverlin.mise-vscode` – Go, Bun and mise integration.
- `redhat.vscode-yaml` and `tamasfe.even-better-toml` – configuration files.
- `ms-azuretools.vscode-containers` and `github.vscode-pull-request-github` – containers and GitHub workflows, where available from a trusted source.
- `bmalehorn.vscode-fish` and `nvarner.typst-lsp` – Fish scripts and Typst documents.
- `anthropic.claude-code` and `openai.chatgpt` – coding agents inside the editor.

Use extensions that fit your stack, rather than installing everything.

### Containers and databases

I have [OrbStack](https://orbstack.dev/) for Docker-compatible containers and Linux environments on macOS. Start the app and check that the Docker CLI is talking to the correct engine:

```fish
docker context show
docker version
docker compose version
```

Use the project's Compose file or Dev Container where appropriate. Check OrbStack's licence for commercial use.

[Postgres.app](https://postgresapp.com/) is also installed. It's convenient when you need native PostgreSQL without a container. The path in my Fish configuration lets me use `psql` and related commands; I also have `pgcli` for interactive queries with completions.

You don't need to run native and containerised copies of the same database for every project. Choose your approach, avoid port conflicts and keep test and development databases separate. Prefer native ARM64 container images when available.

## AI-assisted development

This is probably the biggest change since the original guide. AI coding assistants are now another part of the development environment.

I have Claude Code, Codex, OpenCode, T3 Code and LM Studio installed. They are not all interchangeable:

- [Claude Code](https://claude.com/product/claude-code), [Codex](https://openai.com/codex/) and [OpenCode](https://opencode.ai/) work with code and tools from the terminal.
- [T3 Code](https://t3.codes/) is an interface for working with different coding agents and sessions. Useful if, like me, you have more than one to manage.
- [LM Studio](https://lmstudio.ai/) runs local models. Unified memory on Apple silicon makes this interesting, although model size, quantisation and context length matter. Don't assume a 48 GB Mac can dedicate all 48 GB to a model while the rest of your tools are open.
- [MLX](https://github.com/ml-explore/mlx) is worth exploring if you'd like to work directly with local models on Apple silicon.

Install from official sources and check the agent's authentication method. For local models, benchmark an actual coding or summarisation task with the same model, quantisation and context instead of comparing marketing numbers.

The important thing isn't having as many agents as possible. It's giving them a workflow that produces code you'd be happy to maintain.

My preferred workflow:

1. Clarify the expected behaviour, including acceptance criteria.
2. Let the agent inspect the relevant files, plan changes and implement them on an isolated branch or worktree.
3. Run the same tests, linters and type checks that run in CI.
4. Review the diff **before** creating a commit, not just after pushing.
5. Keep temporary agent notes, task state and transcripts out of the repository. Commit product code, tests and documentation that belongs to the project.

A short `AGENTS.md` containing project conventions can be useful when the team intentionally wants it versioned. Personal prompts, agent task databases, authentication state and generated planning files are different: keep them outside the repo or in an appropriately excluded directory.

Predictable commands such as `mise run test` and `mise run lint` make these workflows easier for agents and humans. Agents should not have blanket access to production credentials or permission to deploy just because they can run a command. Review external MCP servers, plugins and downloaded instructions before use.

## Chezmoi: dotfiles you can reproduce

[Chezmoi](https://www.chezmoi.io/) is still part of my setup. I keep configuration in small files and use it to manage selected dotfiles across machines. The goal is to rebuild a working environment without exporting the entire home directory.

On a new setup:

```fish
chezmoi init
chezmoi add ~/.config/fish/config.fish
chezmoi add ~/.config/ghostty/config
chezmoi add ~/.config/starship.toml
chezmoi add ~/.config/mise/config.toml
chezmoi diff
```

Review each file before adding it. Don't add the whole `~/.config` directory blindly. I selectively manage related files from `fish/conf.d` too.

Put the source state in Git. For example, after creating your own repository and carefully checking what you're committing:

```fish
chezmoi cd
git status
git branch -M master
git add --all
git diff --cached
git commit -m "Initial dotfiles"
git remote add origin git@github.com:YOUR_USERNAME/dotfiles.git
git push -u origin master
exit
```

On another Mac:

```fish
chezmoi init git@github.com:YOUR_USERNAME/dotfiles.git
chezmoi diff
chezmoi apply --dry-run --verbose
chezmoi apply
```

Read how templates, scripts and existing files are handled before applying. Don't commit SSH or GPG private keys, API tokens, private network configuration, or personal AI state. Use a password manager or supported secret-storage integration. A private repository is not a substitute for secrets management.

## That's it

The setup isn't finished when every package is installed. It's finished when you can open a project, run its tests, make a change, review it and deploy it through the usual process.

The main difference from 2024 is that the shell, the runtime manager, the editor and the coding agents are parts of the same workflow. If a project exposes predictable commands and maintains a reproducible environment, it doesn't matter much whether the person typing the command is me, a teammate or an AI agent.

And the next time I replace my Mac, I don't want to spend a weekend remembering what I installed on this one.
