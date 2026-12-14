# Dokonalý trik

A Codex skill that turns a new product photo into a Czech **RECENZE KARET** thumbnail using the included reference images.

## Install in Codex

Paste this into a Codex chat on the computer where you want to use the skill.

```text
Use $skill-installer to install https://github.com/PoGyEdits/dokonaly-trik/tree/main/dokonaly-trik
```

You can also download the repository ZIP from GitHub and copy the inner `dokonaly-trik` folder, the one containing `SKILL.md`, into your Codex skills directory. The default is `~/.codex/skills` on macOS and Linux and `%USERPROFILE%\.codex\skills` on Windows. If you set `CODEX_HOME`, use the `skills` folder there.

## Make a thumbnail

Attach a product photo in Codex and enter this prompt.

```text
Použij $dokonaly-trik a z přiložené fotky vytvoř náhledovku.
```

Codex needs access to a tool that can edit images using reference images. If the skill does not appear after installation, restart Codex.
