# 05 — Python (pyenv + pipx + venv)

> Use **pyenv** for multiple Python versions, **pipx** for global CLI tools, and **venv** for per-project deps.

---

## Install dependencies
```bash
brew install openssl readline sqlite3 xz zlib
brew install pyenv pipx
```

---

## .zshrc changes (Python)
```zsh
# Pyenv setup
if command -v pyenv >/dev/null; then
  export PYENV_ROOT="$HOME/.pyenv"
  eval "$(pyenv init --path)"
  eval "$(pyenv init -)"
fi


# pip / pipx
export PATH="$PATH:/Users/fcataltepe/.local/bin"
export PIP_REQUIRE_VIRTUALENV=true       # block accidental global pip installs
alias pip-global='PIP_REQUIRE_VIRTUALENV= pip'
alias px='pipx'
alias py='python3'
```

Reload shell:
```bash
exec zsh
```

---

## Install Python version(s)
List available versions:
```bash
pyenv install --list | grep " 3\."
```

Install latest 3.12:
```bash
pyenv install 3.12.5
pyenv global 3.12.5
python --version
```

---

## Add another Python later
```bash
pyenv install 3.13.x
pyenv local 3.13.x   # per project, writes .python-version
```

---

## Virtual environments (per project)
Inside a project:
```bash
python -m venv venv
source venv/bin/activate
pip install -r requirements.txt
deactivate
```

---

## Global CLI tools with pipx
```bash
pipx ensurepath
pipx install black
pipx install ruff
pipx install pre-commit
pipx install httpie
```

Check installed:
```bash
pipx list
```

---

## Verify end‑to‑end
```bash
pyenv versions
python --version
pip --version
px list
```

Expected:
- `python --version` → matches pyenv global
- `pip` works only inside a venv (by default)
- `px list` shows global CLI tools
