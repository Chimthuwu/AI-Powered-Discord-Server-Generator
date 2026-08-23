<p align="center">
  <img alt="AI Server Designer" width="640" src="https://img.shields.io/badge/AI_SERVER_DESIGNER-v1.0-9B59B6?style=for-the-badge&logo=discord&logoColor=white&labelColor=2C2F33">
</p>

<p align="center">
  <b>Type a prompt describing your server. Get the whole thing built for you.</b>
</p>

---

## What is this?

A feature you add to a Discord bot you already have. An admin runs a command,
describes what kind of server they want — the vibe, the purpose, what it's for —
and an AI designs the whole thing: categories, channels, and roles.

Here's what happens, in order:

1. **An admin types a prompt** describing their server — what it's about, what
   it's for, how they want it to look and feel.
2. **The AI designs a full layout** from that description — categories, channels,
   and roles that match.
3. **You get a preview first.** Everything the AI came up with is shown before
   anything is touched — Approve it, or Cancel and nothing happens.
4. **Hit Approve and the server gets built instantly** — real categories,
   channels, and roles, created live.

It runs on free AI models (OpenRouter), so there's nothing to pay for.

---

## See it in action

**1. An admin describes the server:**

<img src="screenshots/prompt-modal.png" alt="The prompt modal, asking for a theme and optional tone" width="500">

**2. The AI designs it, and shows a preview — nothing is created yet:**

<img src="screenshots/preview.png" alt="Preview of the generated categories, channels, and roles" width="600">

**3. Approve to build it for real, or Cancel and nothing happens:**

<img src="screenshots/preview-buttons.png" alt="Approve & Build or Cancel buttons" width="400">

---

## Setting it up

This isn't something you copy-paste by hand. Open your bot's project in an AI
coding assistant (Claude Code, Cursor, whatever you use) and hand it
[`AI_SERVER_DESIGNER.md`](AI_SERVER_DESIGNER.md) — it's written as a set of
instructions for the AI to follow. It'll ask you a couple quick questions about
your bot's setup, then write and wire in all the code itself.

You'll need a free OpenRouter API key (no card needed) — the agent will walk you
through getting one if you don't have it.

---

## What's in this repo

- **`AI_SERVER_DESIGNER.md`** — the instructions your AI coding assistant follows
  to build this feature into your bot.
- **`ai_client.py`** — the file that actually talks to the AI models. It tries
  several different free providers in order, so if one is down or rate-limited,
  it just moves on to the next one instead of failing.

---

## License

MIT — see [`LICENSE`](LICENSE).
