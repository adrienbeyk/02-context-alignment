# 02 · Context Alignment

<img src="https://raw.githubusercontent.com/adrienbeyk/awesome-skills/main/images/verbatim.png" alt="Two hands passing a key marked Verbatim" align="right" width="32%">

A skill for **Claude Code** and **Codex** that checks the work against your original requests. It shows what passed, what failed and what it couldn’t verify.

I put a correction halfway through a chat. Did it reach the next agent?

**[Download ZIP](https://github.com/adrienbeyk/awesome-skills/raw/refs/heads/main/downloads/02-context-alignment.zip)** · [Read the skill](SKILL.md) · [All six skills](https://github.com/adrienbeyk/awesome-skills)

## Install

From your project folder, run this with Node.js 22.20 or newer.

```sh
npx skills add adrienbeyk/02-context-alignment
```

Or unzip the download and copy the `02-context-alignment` folder into `~/.claude/skills/` for Claude Code or `~/.agents/skills/` for Codex.

## Try it in a new chat

**Claude Code**

```text
/02-context-alignment Compare my chat with what the next agent saw.
```

**Codex**

```text
$02-context-alignment Check the export against my request. Report gaps.
```

Start with your dated messages or use [01 · Build Context](https://github.com/adrienbeyk/01-build-context) to collect them in one private file.

---

[Adrien Beyk](https://adrienbeyk.substack.com/) · [Viventium AI](https://www.viventium.ai/)
