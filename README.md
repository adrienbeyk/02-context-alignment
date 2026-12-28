# 02 · Context Alignment

**02-context-alignment** checks the actual work against my original requests and corrections. It shows me what passed, what failed and what it couldn’t verify. I can read the findings before I ask for changes.

[Download 02-context-alignment.zip](https://github.com/adrienbeyk/awesome-skills/raw/refs/heads/main/downloads/02-context-alignment.zip) · [Read the instructions](SKILL.md) · [Adrien Beyk’s AWESOME SKILLS](https://github.com/adrienbeyk/awesome-skills)

## Try it

Unzip the download. Copy the `02-context-alignment` folder into `~/.claude/skills/` for Claude Code or `~/.agents/skills/` for Codex. Open a new session.

**Claude Code**

> /02-context-alignment Run a task. Put my original message next to what the background agent received. Show me every difference.

**Codex**

> $02-context-alignment Run a task. Put my original message next to what the background agent received. Show me every difference.

A message can look right in the chat and still reach the next agent as a summary. Compare the actual text on both sides of the handoff.

Use [01-build-context](https://github.com/adrienbeyk/01-build-context) to collect the original requests first, or provide the dated messages directly.

[Adrien Beyk](https://adrienbeyk.substack.com/) · [Viventium AI](https://www.viventium.ai/)
