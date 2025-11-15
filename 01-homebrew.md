# 01 — Homebrew (Apple Silicon)

> Package manager for macOS. Installs CLI tools and apps cleanly under `/opt/homebrew` on Apple Silicon.

## Install
```bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
echo 'eval "$(/opt/homebrew/bin/brew shellenv)"' >> ~/.zprofile
eval "$(/opt/homebrew/bin/brew shellenv)"
```

## Verify
```bash
brew --version
brew doctor
```

## Daily use
```bash
brew update          # refresh formula metadata
brew upgrade         # upgrade installed packages
brew cleanup         # remove old versions
brew list            # see installed packages
brew info <pkg>      # details about a package
```

## GUI apps vs CLI
- CLI formula: `brew install git`
- GUI app (cask): `brew install --cask iterm2`

## .zshrc changes (add near the top)
```zsh
# Homebrew (Apple Silicon)
eval "$(/opt/homebrew/bin/brew shellenv)"
```

## Notes
- Default prefix on Apple Silicon is `/opt/homebrew` (not `/usr/local`).
- If a command isn’t found after install, open a new terminal or run `exec zsh` to reload your shell.
