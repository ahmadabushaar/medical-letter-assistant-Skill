# Medical Letter Assistant

Drafts and polishes medical letters (discharge letters, referral and findings reports) at specialist level.

![license](https://img.shields.io/badge/license-MIT-green) ![language](https://img.shields.io/badge/language-DE-orange) ![format](https://img.shields.io/badge/format-Agent%20Skill%20(SKILL.md)-blue) ![secrets](https://img.shields.io/badge/secrets-gitleaks%20scanned-brightgreen)

> **For professionals.** Drafts must be checked and signed by the responsible physician. Never paste real patient identifiers into a cloud model.

## What this is

An **Agent Skill**: a `SKILL.md` file with instructions, plus helper files (`references/`, `scripts/`, `assets/`). It follows the open [Agent Skills](https://agentskills.io) format, so it works with any AI agent or LLM, not one vendor. The agent loads it only when your request matches. The skill's instructions are written in German; the agent answers in your language.

## Features

- Drafts and polishes medical letters: discharge letters, referral letters and findings reports.
- Checks every input for patient data first, and asks you to remove it.
- Structures the case, writes the letter with the most important information first, then runs a quality check.
- Covers many specialties, with standard phrasing and templates.

## Example prompts

Just ask in plain language, in any language. For example:

> Write a discharge letter from these notes: ...

> Polish this referral letter, make it clearer

> Turn these findings into a structured report

## What you get

A finished letter in clear medical language, plus a quality checklist.

## Install

**Any coding agent** (Claude Code, OpenAI Codex, Gemini CLI, Cursor, GitHub Copilot, Windsurf and more), one command:

```bash
npx skills add ahmadabushaar/medical-letter-assistant-Skill
```

**Manually:** clone this repo into your agent's skills folder, for example:

```bash
git clone https://github.com/ahmadabushaar/medical-letter-assistant-Skill.git ~/.claude/skills/arztbrief-assistent   # Claude Code
git clone https://github.com/ahmadabushaar/medical-letter-assistant-Skill.git .agents/skills/arztbrief-assistent     # Codex and other agents (project folder)
```

**Claude.ai / Claude Desktop:** download this repo as ZIP and upload it under *Settings → Capabilities → Skills*.

**Any chat LLM** (ChatGPT, Gemini, Mistral, local models): paste `SKILL.md` into the system prompt or custom instructions, and attach the files from `references/` when the instructions point to them.

## Works well with

- [medical-second-opinion-assistant-Skill](https://github.com/ahmadabushaar/medical-second-opinion-assistant-Skill)

## License

MIT.

<div dir="rtl">

## بالعربي

بتساعد الأطباء يكتبوا رسائل طبية (خروج، تحويل، تقارير) بشكل احترافي، وبتتأكد ما في بيانات مرضى.

هاي سكل (Agent Skill) بتشتغل مع أي وكيل ذكاء اصطناعي أو أي LLM، مو بس Claude. ركّبها بأمر واحد: `npx skills add ahmadabushaar/medical-letter-assistant-Skill`، أو انسخ محتوى `SKILL.md` كتعليمات للموديل اللي بتستعملو.

</div>

---

Made by [@ahmadabushaar](https://github.com/ahmadabushaar). More skills: see my profile.
