# 02 — Terminal (iTerm2 + zsh + Oh My Zsh)

> Goal: a fast, clean terminal with autosuggestions, syntax highlighting, and a modern prompt (Powerlevel10k). Uses **.zshrc** (not `.zprofile`).

---

## Install

```bash
# iTerm2
brew install --cask iterm2

# Oh My Zsh
sh -c "$(curl -fsSL https://raw.githubusercontent.com/ohmyzsh/ohmyzsh/master/tools/install.sh)"

# Plugins via Homebrew
brew install zsh-autosuggestions zsh-syntax-highlighting

# Prompt (Powerlevel10k) + Font for icons/ligatures
brew install romkatv/powerlevel10k/powerlevel10k
brew install --cask font-jetbrains-mono-nerd-font
```
---

## Configure iTerm2 (UI)

- **Font:** *JetBrains Mono Nerd Font*, size **13–14**, enable **Use Ligatures** and **Anti‑Aliasing**.  
  iTerm2 → Preferences → Profiles → Text.
- **Colors:** import and use a popular dark scheme (e.g., *Dracula* or *Gruvbox Dark*).  
  iTerm2 → Preferences → Profiles → Colors → Color Presets → *Import…*
- **Window size:** Columns **120**, Rows **35**.  
  iTerm2 → Preferences → Profiles → Window.
- **Productivity:** enable **Unlimited Scrollback** (Profiles → Terminal).  
  Split panes: `⌘D` (vertical), `⌘⇧D` (horizontal).  
  Optional **Hotkey Window**: Preferences → Keys → Hotkey → set to `⌥ Space`.

---

## .zshrc (drop‑in snippet)

Put this *near the top* of `~/.zshrc` (and remove any duplicate/conflicting lines).

```zsh
# ----- Homebrew (Apple Silicon) -----
eval "$(/opt/homebrew/bin/brew shellenv)"

# ----- Oh My Zsh -----
export ZSH="$HOME/.oh-my-zsh"
ZSH_THEME=""                 # disable OMZ theme loader; we'll source p10k manually
plugins=(git)                # load only stock plugins here
source "$ZSH/oh-my-zsh.sh"

# ----- Plugins installed via Homebrew -----
# (Syntax highlighting should be sourced LAST)
if command -v brew >/dev/null 2>&1; then
  AUTOSUG="$(brew --prefix)/share/zsh-autosuggestions/zsh-autosuggestions.zsh"
  HILITE="$(brew --prefix)/share/zsh-syntax-highlighting/zsh-syntax-highlighting.zsh"
  [[ -r "$AUTOSUG" ]] && source "$AUTOSUG"
  [[ -r "$HILITE"  ]] && source "$HILITE"
fi

# ----- Powerlevel10k (prompt) -----
P10K_THEME="$(brew --prefix powerlevel10k)/share/powerlevel10k/powerlevel10k.zsh-theme"
[[ -r "$P10K_THEME" ]] && source "$P10K_THEME"
[[ -f ~/.p10k.zsh ]] && source ~/.p10k.zsh
```

> Why this layout? You installed plugins/theme via **Homebrew**, not into `$ZSH_CUSTOM`. Oh My Zsh only auto-detects plugins that live under `~/.oh-my-zsh`. Sourcing the Homebrew paths directly is reliable.

---

## Verify

```bash
exec zsh
echo $ZSH                            # → /Users/<you>/.oh-my-zsh
type p10k || echo "p10k missing"     # should show 'p10k is a shell function' after sourcing
grep -q 'zsh-autosuggestions' <<< "$(typeset -f | tr -d '\n')" || echo "autosuggestions not loaded"
grep -q 'ZSH_HIGHLIGHT' <<< "$(typeset -f | tr -d '\n')" || echo "syntax highlighting not loaded"
```

If `p10k` is available, run once to create `~/.p10k.zsh`:

```bash
p10k configure
```

---

## Common pitfalls (and fixes)

- **“plugin not found”** when listed in `plugins=(...)`: you installed via **Homebrew**. Keep `plugins=(git)` and source plugin files from `$(brew --prefix)/share/...` as shown above.
- **`p10k` command not found**: the theme wasn’t sourced; check `P10K_THEME` path and the `source` line.
- **Changes not applied**: you forgot to reload the shell. Run `exec zsh` or open a new terminal.
- **Order matters**: source **autosuggestions**, then **syntax-highlighting** last.
