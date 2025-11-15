# 04 — Java (Temurin + jenv)

> LTS JDK via Temurin, version management with jenv, plus Maven/Gradle basics.

---

## Install jenv
```bash
brew install jenv
jenv enable-plugin export   # keeps JAVA_HOME in sync
```

## .zshrc changes (jenv)
Add this once to `~/.zshrc`:
```zsh
# jenv (Java version manager)
export PATH="$HOME/.jenv/bin:$PATH"
eval "$(jenv init -)"

```

Reload shell:
```bash
exec zsh
```

## Register JDK(s) and select default
```bash
brew install --cask temurin@21
jenv add /Library/Java/JavaVirtualMachines/temurin-21.jdk/Contents/Home
jenv global 21
java -version
echo $JAVA_HOME
```

Expected:
```
openjdk version "21.x"
/Users/<you>/.jenv/versions/21
```

---

## Add another JDK later
```bash
brew install --cask temurin@17
jenv add /Library/Java/JavaVirtualMachines/temurin-17.jdk/Contents/Home
jenv versions           # see all
jenv local 17           # inside a project that needs 17
java -version           # now shows 17 in that folder
```

---
