# 03 — Git & GitHub

> Install Git, set identity, configure SSH, and add minimal aliases.

---

## Install
```bash
brew install git
git --version
```

## Configure identity
```bash
git config --global user.name "YOUR NAME"
git config --global user.email "you@email.com"
git config --global init.defaultBranch main
```

## SSH keys (GitHub)
```bash
ssh-keygen -t ed25519 -C "you@email.com"
eval "$(ssh-agent -s)"
ssh-add --apple-use-keychain ~/.ssh/id_ed25519
pbcopy < ~/.ssh/id_ed25519.pub   # paste in GitHub → Settings → SSH and GPG keys
ssh -T git@github.com            # should say: successfully authenticated
```

**Optional `~/.ssh/config`**
```
Host github.com
  AddKeysToAgent yes
  UseKeychain yes
  IdentityFile ~/.ssh/id_ed25519
```

## Portable Git aliases (`~/.gitconfig`)
```ini
[alias]
  st = status -sb
  co = checkout
  br = branch
  cm = commit -m
  lg = log --oneline --graph --decorate --all
```

## Fast shell aliases (`~/.zshrc`)
```zsh
alias g='git'
alias gs='git status -sb'
alias gd='git diff'
alias gl='git pull'
alias gp='git push'
```

## Verify
```bash
git config --list | grep -E 'user.name|user.email|init.defaultBranch'
ssh -T git@github.com
```

## Notes
- Use `git st` (portable) or `gs` (local shell alias) — pick one or keep both.
- Editor for commits (optional):
  - Sublime: `git config --global core.editor "subl -n -w"`
  - VS Code: `git config --global core.editor "code -w"`
