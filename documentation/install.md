# Install

[← back to README](../README.md)

## One command

```bash
npx skills add VitruvianBrain/mf-factsheet-reader
```

Useful flags: `-g` (global), `-a claude-code -a cursor`, `--copy`, `--list`.

> **Private repo:** until public, the machine needs access to clone `VitruvianBrain/mf-factsheet-reader`. Use the local script if you already have the clone.

## Local install

```bash
git clone https://github.com/VitruvianBrain/mf-factsheet-reader.git
cd mf-factsheet-reader
bash tools/install-skill.sh
```

Copies `skills/mf-factsheet-reader/` → `~/.claude/skills/mf-factsheet-reader/`. Override with `SKILLS_DIR=...`.

## Claude.ai

Zip the `skills/mf-factsheet-reader` folder → Settings → Capabilities → Skills → upload.

## Codex

```bash
npx skills add VitruvianBrain/mf-factsheet-reader -a codex -g
```

Keep the YAML `description` on one line (≤600 chars).

## Manual

```bash
mkdir -p ~/.claude/skills/mf-factsheet-reader
cp skills/mf-factsheet-reader/SKILL.md ~/.claude/skills/mf-factsheet-reader/SKILL.md
```
