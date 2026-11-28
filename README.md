# Dotfiles | Chezmoi, Mise, Zsh, Antidote & Starship

```
  __            _               _ _           _       _    __ _ _
 / _| __ _ _ __| |__   __ _  __| ( )___    __| | ___ | |_ / _(_) | ___  ___
| |_ / _` | '__| '_ \ / _` |/ _` |// __|  / _` |/ _ \| __| |_| | |/ _ \/ __|
|  _| (_| | |  | | | | (_| | (_| | \__ \ | (_| | (_) | |_|  _| | |  __/\__ \
|_|  \__,_|_|  |_| |_|\__,_|\__,_| |___/  \__,_|\___/ \__|_| |_|_|\___||___/

```

A personal development environment managed with [chezmoi](https://www.chezmoi.io/), [mise](https://mise.jdx.dev/), and [antidote](https://github.com/mattmc3/antidote).

Designed to provide a reproducible and consistent development environment across machines, with declarative tool version management, automated dependency installation, and modular shell configuration.

## Features

- **Dotfile management:** Chezmoi manages configuration files, templates, and external dependencies.
- **Tool version management:** Mise installs and manages CLI tools and development runtimes through a declarative configuration.
- **Shell configuration:** Zsh with Antidote for plugin management and Starship for a customizable shell prompt.
- **Editor configuration:** LazyVim provides the foundation for Neovim configuration.
- **Reproducible setup:** A single bootstrap script initializes chezmoi and applies the configuration.

## Installation

### Prerequisites

- Git
- curl

The bootstrap script handles the remaining setup, including installing chezmoi when necessary.

### Bootstrap

Clone the repository and run the setup script from its root directory:

```bash
git clone https://github.com/farhadrezvani/dotfiles.git
cd dotfiles

./setup.sh
```

The bootstrap script automatically detects the available installation method:

1. Uses an existing chezmoi installation if available.
2. Uses mise to execute chezmoi if mise is already installed.
3. Otherwise, downloads and runs the official chezmoi installation script.

Chezmoi then applies the dotfiles and provisions the required external dependencies.

## Shell

The shell environment is built around Zsh, with [Antidote](https://github.com/mattmc3/antidote) handling plugin management.

The configuration aims to provide a productive, consistent, and extensible command-line experience, with a customized shell environment and prompt powered by [Starship](https://starship.rs/).

## Dependency Management

[chezmoi](https://www.chezmoi.io/) manages dotfiles, templates, and external dependencies through declarative configuration.

External dependencies are provisioned automatically, including:

- [mise](https://mise.jdx.dev/) for managing CLI tools and development runtimes.
- [Antidote](https://github.com/mattmc3/antidote) for Zsh plugin management.
- [LazyVim](https://www.lazyvim.org/) as the Neovim configuration foundation.

Tool versions are declared in `mise.toml`, while Zsh plugins are maintained in `.zsh_plugins.txt`.

## Tooling

CLI tools and development runtimes are managed through `mise.toml`, keeping their versions pinned and consistent across machines.

| Tool | Purpose |
|---|---|
| [bat](https://github.com/sharkdp/bat) | Cat replacement with syntax highlighting |
| [fd](https://github.com/sharkdp/fd) | Fast alternative to find |
| [fzf](https://github.com/junegunn/fzf) | Command-line fuzzy finder |
| [ripgrep](https://github.com/BurntSushi/ripgrep) | Fast recursive search |
| [doggo](https://github.com/mr-karan/doggo) | Command-line DNS client |
| [lsd](https://github.com/lsd-rs/lsd) | Modern ls replacement |
| [zoxide](https://github.com/ajeetdsouza/zoxide) | Smarter directory navigation |
| [difftastic](https://github.com/Wilfred/difftastic) | Syntax-aware structural diff |
| [GitHub CLI](https://cli.github.com/) | GitHub command-line interface |
| [Jujutsu](https://github.com/jj-vcs/jj) | Version control system |
| [lazygit](https://github.com/jesseduffield/lazygit) | Terminal UI for Git |
| [Zellij](https://zellij.dev/) | Terminal multiplexer |
| [DevPod](https://github.com/skevetter/devpod) | Development environment management |
| [chezmoi](https://www.chezmoi.io/) | Dotfile management |
| [Node.js](https://nodejs.org/) | JavaScript runtime |
| [Neovim](https://neovim.io/) | Extensible text editor |
| [Starship](https://starship.rs/) | Cross-shell prompt |
| [herdr](https://github.com/herdrdev/herdr) | Runtime for coding agents and persistent agent sessions |
| [Pi Coding Agent](https://github.com/earendil-works/pi-coding-agent) | Terminal-based coding agent |

This repository reflects my personal development environment and preferences. Feel free to explore, adapt, or use individual configurations in your own setup.

## License

These dotfiles are licensed under the [MIT License](LICENSE).