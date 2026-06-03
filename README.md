# Codex Skills

Reusable Codex skills.

## Skills

- `skills/ios-web-native-shell`: Audit, design, document, or implement native iOS shells for existing web apps using `WKWebView`.

## Install

Clone this repo and symlink the skill into your Codex skills directory:

```bash
git clone https://github.com/zmian/skills.git ~/dev/skills
mkdir -p ~/.codex/skills
ln -s ~/dev/skills/skills/ios-web-native-shell ~/.codex/skills/ios-web-native-shell
```

If you prefer copying instead of symlinking:

```bash
mkdir -p ~/.codex/skills
cp -R skills/ios-web-native-shell ~/.codex/skills/
```

## Use

Start a new Codex thread and invoke the skill explicitly:

```text
Use $ios-web-native-shell to audit this iOS app and produce a native web shell architecture doc.
```

Or:

```text
Use $ios-web-native-shell to design an iOS native shell for this existing web app.
```

## Update

If installed with a symlink, update by pulling the repo:

```bash
cd ~/dev/skills
git pull
```

If installed by copying, pull the repo and copy the skill folder again.
