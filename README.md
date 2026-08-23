<p align="center">
  <img alt="AI Server Designer" width="640" src="https://img.shields.io/badge/AI_SERVER_DESIGNER-v1.0-9B59B6?style=for-the-badge&logo=discord&logoColor=white&labelColor=2C2F33">
</p>

<p align="center">
  <b>Drop LLM-generated Discord server layouts into a bot you already have.</b>
</p>

<p align="center">
  <a href="AI_SERVER_DESIGNER.md"><img alt="Docs" src="https://img.shields.io/badge/docs-831_lines-9B59B6?style=flat-square"></a>
  <a href="ai_client.py"><img alt="Client" src="https://img.shields.io/badge/ai__client.py-496_lines-9B59B6?style=flat-square"></a>
  <a href="#-cost"><img alt="Cost" src="https://img.shields.io/badge/cost-%240.00-22C55E?style=flat-square"></a>
  <a href="LICENSE"><img alt="License" src="https://img.shields.io/badge/license-MIT-green?style=flat-square"></a>
</p>

---

## ◇ What Is This?

Two slash-command-backed modals that let a server admin type a theme —
*"Cyberpunk megacorp"*, *"Cozy cottagecore book club"* — and have an LLM design and
**build** matching Discord categories, channels, and roles live.

```
Admin types a theme
        │
        ▼
LLM designs the layout (JSON: categories, channels, roles)
        │
        ▼
Dry-run preview — Approve ✅ or Cancel ❌
        │
        ▼
guild.create_role() → guild.create_category() → create_text/voice_channel()
```

Nothing touches the server until the admin clicks **Approve**. The LLM output is
untrusted right up until that click.

This is **not** a full bot template — it's a feature you drop into a `discord.py` bot
that already exists. If you're starting a bot from zero, use
**[Botkit](https://github.com/Chimthuwu/botkit)** instead — this same feature ships
built into its `BOTKIT.agent.md` runbook, in a lighter single-provider form.

---

## ◇ Why This Version

`AI_SERVER_DESIGNER.md` is the full-strength cut of the feature — extracted from a
production bot that generates dozens of themed servers a week. Compared to the version
built into Botkit, this one adds:

| | Botkit's built-in version | This repo |
|---|---|---|
| Provider | OpenRouter only | Gemini → OpenAI → Grok → OpenRouter → LiteLLM → Requesty → Cloudflare AI |
| Model selection | Hardcoded free-model list | Boot-time probe that ranks every live `:free` model by JSON reliability |
| Best for | A bot built from scratch alongside the rest of Botkit | Bolting onto a bot you already run |

---

## ◇ Quick Start

```
1. Copy ai_client.py into your bot's project root.
2. Add OPENROUTER_API_KEY to your .env (openrouter.ai/settings/keys — free, no card).
3. Invoke an AI coding agent with AI_SERVER_DESIGNER.md — it'll walk through
   wiring the modals, views, and slash commands into your existing bot.
4. Restart your bot.
5. /ai_server_design theme:"Cyberpunk hacker den"
```

**Time to integration:** ~15 minutes. **Cost:** $0.00.

See [`AI_SERVER_DESIGNER.md`](AI_SERVER_DESIGNER.md) for the full guide — architecture,
every code block, the prompt templates, troubleshooting, and how to customise the
category/role layout.

---

## ◇ What's Inside

| File | What It Is |
|---|---|
| [`AI_SERVER_DESIGNER.md`](AI_SERVER_DESIGNER.md) | The integration guide — read this first. Every class and function needed, explained and shown inline. |
| [`ai_client.py`](ai_client.py) | The reusable multi-provider LLM client: fallback chain across 7 providers, JSON extraction helpers, and the model auto-detection probe. |

---

## ◇ Requirements

| Dependency | Why | Free? |
|---|---|---|
| **Python 3.10+** | discord.py runtime | ✓ |
| **discord.py 2.x** | `app_commands` / modals / views support | ✓ |
| **openai** (pip) | OpenRouter speaks the OpenAI SDK format | ✓ |
| **python-dotenv** | Loads `.env` | ✓ |
| **An OpenRouter API key** | Free-tier `:free` models | ✓ (no card) |
| `google-genai` (optional) | Gemini fallback bucket | ✓ |

---

## ◇ Cost

Every provider in the fallback chain has a free tier. OpenRouter's `:free` models have a
daily cap that resets at midnight UTC — that's the only limit you'll hit under normal use.

---

## ◇ Credits

Extracted from the Fallback Discord bot project. The lighter, Botkit-native version of
this same feature lives at [Chimthuwu/botkit](https://github.com/Chimthuwu/botkit).
