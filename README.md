> [!NOTE]
> **This skill lives in the main collection: [milad-ahmd/agent-skills](https://github.com/milad-ahmd/agent-skills/tree/main/skills/github-to-resume)**. Please ⭐ star it there; that's where updates land first.
> Docs: **https://milad-ahmd.github.io/agent-skills/skills/github-to-resume/** · Claude Code: `/plugin install all-skills --marketplace milad-ahmd/agent-skills`

<div align="center">

# 📄 github-to-resume

**Turn your real git history and GitHub activity into resume bullets backed by evidence. An Agent Skill for Claude Code, Cline, Cursor, Codex and other AI coding agents.**

[![License: MIT](https://img.shields.io/github/license/milad-ahmd/github-to-resume)](LICENSE)
[![Stars](https://img.shields.io/github/stars/milad-ahmd/github-to-resume?style=social)](https://github.com/milad-ahmd/github-to-resume)
![Category](https://img.shields.io/badge/category-Career-blue)
![Works with](https://img.shields.io/badge/works%20with-Claude%20Code%20%7C%20Cline%20%7C%20Cursor%20%7C%20Codex-8A2BE2)

[Install](#-install) · [Usage](#-usage) · [How it works](skills/github-to-resume/SKILL.md) · [All skills](https://github.com/milad-ahmd/agent-skills)

</div>

> Part of **[agent-skills](https://github.com/milad-ahmd/agent-skills)**, a growing collection of practical skills for AI coding agents.

## 📦 Install

**One command (installs the whole collection):**

```bash
curl -fsSL https://raw.githubusercontent.com/milad-ahmd/agent-skills/main/install.sh | bash -s -- github-to-resume
```

**Manually (Claude Code):**

```bash
git clone https://github.com/milad-ahmd/github-to-resume /tmp/github-to-resume
mkdir -p ~/.claude/skills && cp -r /tmp/github-to-resume/skills/github-to-resume ~/.claude/skills/
```

**Per project:** copy `skills/github-to-resume` into `<project>/.claude/skills/`.
**Any other agent:** paste [`SKILL.md`](skills/github-to-resume/SKILL.md) into your rules or system prompt.

## 💬 Usage

Just ask your agent:

```text
Write resume bullets from my GitHub
What did I actually build this year, for my CV
```

The full workflow, rules and output format are in [`SKILL.md`](skills/github-to-resume/SKILL.md).

## 🧩 More skills

See the full collection: **[milad-ahmd/agent-skills](https://github.com/milad-ahmd/agent-skills)**.

## 🤝 Contributing

This repo is a read-only mirror. Please open issues and PRs in **[milad-ahmd/agent-skills](https://github.com/milad-ahmd/agent-skills)**.

## 📄 License

[MIT](LICENSE) © Milad Ahmadi

<div align="center">

**If this skill saved you time, a ⭐ helps others find it.**

</div>
