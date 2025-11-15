# Mac Dev Setup (Apple Silicon)
**Goal:** one-stop, repeatable setup for a fresh Mac (Apple Silicon).  
**Scope:** Homebrew, iTerm2 + zsh, Git/GitHub, Java (jenv), Python (pyenv), Node (nvm), VS Code.

## How this repo is organized
- Each topic has: **Install**, **Verify**, **.zshrc changes**, **Notes**.
- Keep `.zshrc` clean: include small files from `./zshrc-snippets`.

## Quickstart (new Mac)
1) [01-homebrew.md](01-homebrew.md)  
2) [02-terminal.md](02-terminal.md)  
3) [03-git.md](03-git.md)  
4) [04-java.md](04-java.md)  
5) [05-python.md](05-python.md)  
6) [06-node.md](06-node.md)  
7) [07-vscode.md](07-vscode.md)

## Maintenance
- **Add a new JDK:** see [04-java.md](04-java.md) → “Add another JDK”.
- **Add a new Python:** see [05-python.md](05-python.md) → “Add another Python”.
- **Switch Node versions:** see [06-node.md](06-node.md).

## Conventions
- Prefer **wrappers**: `./mvnw`, `./gradlew`.  
- Use **pipx** for global CLIs; **venv** for project deps.  
- Keep aliases minimal and non-overlapping with `.gitconfig`.

