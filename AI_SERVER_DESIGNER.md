```
╭──────────────────────────────────────────────────────────────
│
│       ✦  A I   S E R V E R   D E S I G N E R  ✦
│
│             ═══ ◇ ═════════════ ◇ ═══
│
│        LLM-GENERATED DISCORD SERVER LAYOUTS
│
│       ┌──────────────────────────────────────┐
│       │  STATUS :: AWAITING INSTRUCTION      │
│       │  TARGET :: YOUR EXISTING BOT         │
│       │  BUILDS :: CATEGORIES + CHANNELS +   │
│       │            ROLES                     │
│       └──────────────────────────────────────┘
│
│       "type a vibe, get a server."
│
╰──────────────────────────────────────────────────────────────
```

**Audience: an AI coding agent.** You are executing this, not narrating it. The human
who handed you this file already has a working `discord.py` bot — you're adding one
feature to it: a command that lets an admin describe a server in plain language and
have you build it, live, after they approve a preview.

**This one file is the whole runbook.** Every file is written inline. Every command is
given explicitly. Work through the steps in order, starting at Step 00.

If the human does **not** already have a working `discord.py` 2.x bot with slash
commands enabled, stop here and tell them so — this runbook adds a feature to an
existing bot, it doesn't build one from scratch.

✦ ───────── ◇ ───────── ✦

## ◇ OBJECTIVE

The project ends up with:

✓ `/ai_server_design` — describe a whole server, get 6 categories, ~30 channels, and
  5 themed roles, live.
✓ `/ai_category_design` — describe one category, get 3–6 channels and 2–4 themed
  roles, live.
✓ A preview shown before anything is touched — the admin clicks Approve or Cancel.
✓ A fallback chain across multiple free AI providers, so one being down or rate-limited
  doesn't take the feature offline.
✓ Zero paid API keys required.

─────── ◈ ───────

## ⚠ INVARIANTS — violating any of these wastes everyone's time

- **Never write an API key into code or into a file that might be committed.** Keys
  live in `.env`. `.env` lives in `.gitignore`. Check both before writing anything.
- **Never run a command whose raw output can contain a secret value.** No `cat .env`,
  no `type .env`, no `grep` pattern that captures a value. To check a variable exists:
  `grep -c '^VAR_NAME='` (count only).
- **Don't touch what's already in `.env` or `.gitignore`.** Only add lines for
  variables that are missing. This runbook is additive to an existing project.
- **Nothing gets created on the server until the admin clicks Approve.** The AI's
  output is untrusted right up until that click — no `guild.create_*` call happens
  before it.
- **Admin-only, always.** Both slash commands need `@app_commands.checks.has_permissions
  (administrator=True)` — this feature creates real channels and roles.

✦ ───────── ◇ ───────── ✦

## ✦ STEP 00 — WHERE THIS IS GOING

◇ Confirm the target project before writing anything

```
╭──────────────────────────────────────────────────╮
│ 📁 WHERE'S YOUR BOT'S PROJECT?
╰──────────────────────────────────────────────────╯

  【 A 】  📍 Right here — the current working directory
  【 B 】  🗂️  Somewhere else — I'll paste a path

  › Reply with a letter.
```

If **B**, ask for the path. Record the answer as `<PROJECT_ROOT>` — every file in this
runbook is created under that directory.

```
╭──────────────────────────────────────────────────╮
│ 🗂️ WHAT'S YOUR COGS FOLDER CALLED?
╰──────────────────────────────────────────────────╯

  Most discord.py bots keep feature files in a folder
  loaded with bot.load_extension(). What's yours called?

  【 A 】  cogs  (the common default)
  【 B 】  Something else — I'll type it

  › Reply with a letter.
```

Record the answer as `<COGS_DIR>`. If it doesn't exist yet, create it.

✦ ───────── ◇ ───────── ✦

## ✦ STEP 01 — DEPENDENCIES

◇ Install what's missing

```bash
pip install openai python-dotenv
```

`google-genai` is optional — it only matters if the human wants the Gemini fallback
bucket active. Ask:

```
╭──────────────────────────────────────────────────╮
│ 🧠 WANT GOOGLE GEMINI AS A FALLBACK PROVIDER?
╰──────────────────────────────────────────────────╯

  Free, no card, but a separate account to make. Skip
  it and the client still works fine on OpenRouter alone.

  【 A 】  ✅ Yes — install it
  【 B 】  ❌ No — OpenRouter only

  › Reply with a letter.
```

If **A**:

```bash
pip install google-genai
```

✦ ───────── ◇ ───────── ✦

## ✦ STEP 02 — CREDENTIALS

◇ Add what's missing to `.env` — never touch what's already there

### 2.1 Check gitignore

```bash
grep -c '^.env$' .gitignore || echo "MISSING"
```

If missing, add it before writing any credentials:

```bash
echo ".env" >> .gitignore
```

### 2.2 The required key

```
🔑  YOU NEED AN OPENROUTER API KEY

This is the only key strictly required. Free, no card.

Ctrl+Click to open:
👉 https://openrouter.ai/settings/keys

1. Sign up (email + password, or GitHub/Google).
2. Click "Create Key".
3. Copy the key — it starts with "sk-or-v1-".

You'll paste it straight into .env in a moment.
```

### 2.3 Open the file for pasting

Check what's already in `.env`. Only append lines for variables that don't exist yet:

```env
OPENROUTER_API_KEY=<paste your OpenRouter key here>
```

If the human said **Yes** to Gemini in Step 01, also add:

```env
GOOGLE_API_KEY=<paste your Google AI Studio key here>
```

(Google AI Studio key: https://aistudio.google.com/apikey — also free.)

```
📝  PASTE YOUR KEY DIRECTLY INTO THE FILE

I've added placeholder lines to .env. Open it:

  WINDOWS      notepad .env
  macOS        open -e .env
  LINUX        nano .env

Replace the placeholder with the real value, save, and close.
Nothing goes into this chat.

⟡ WAITING FOR SAVE ⟡
```

### 2.4 Verify — without printing values

```bash
grep -c '^OPENROUTER_API_KEY=' .env
grep -c '<paste' .env
```

If the second command returns anything above 0, a placeholder wasn't replaced —
name it and ask the human to go back and fill it in.

✦ ───────── ◇ ───────── ✦

## ✦ STEP 03 — THE AI CLIENT

◇ Copy `ai_client.py` into the project root

This file already exists in this repo — don't rewrite it, copy it as-is into
`<PROJECT_ROOT>/ai_client.py`.

```
◇ COPYING ai_client.py

This is the piece that actually talks to the AI models.
It tries several free providers in order — Gemini, then
OpenAI, then Grok, then OpenRouter's free models (ranked
by a live probe), then a few more — so if one is down or
rate-limited, it just tries the next one.

Three things you'll use from it:

  get_unified_ai_response(messages, max_tokens, ...)
      Send a prompt, get a reply. Handles the fallback
      chain internally.

  extract_and_load_json(text)
      AI models love wrapping JSON in markdown fences or
      a sentence of preamble — this strips that and parses it.

  launch_startup_probe(loop=bot.loop)
      Call this once in on_ready. It quietly finds every
      live free OpenRouter model and ranks them by how
      reliably they produce valid JSON, so the fallback
      chain always tries the best one first.

◌ COPYING...
```

```bash
cp ai_client.py <PROJECT_ROOT>/ai_client.py
```

(If the human is on Windows and `cp` isn't available, use `copy` instead — same idea.)

```
✓ ai_client.py copied.
```

✦ ───────── ◇ ───────── ✦

## ✦ STEP 04 — THE SERVER DESIGNER COG

◇ Build `<COGS_DIR>/server_designer.py` — the modals, the preview, the build logic

```
◇ BUILDING THE SERVER DESIGNER COG

Two commands, one shared preview-and-build flow:

  /ai_server_design    → 6 categories, ~30 channels, 5 roles
  /ai_category_design  → 1 category, 3-6 channels, 2-4 roles

Both open a modal asking for a theme, generate a JSON
layout with an LLM, show a human-readable preview with
an Approve/Cancel button pair, and only touch the server
once Approve is clicked.

  UX: 🧠 ephemeral preview listing every role and channel
      count plus the raw JSON; roles are created before
      channels so they land correctly in the member list.

◌ WRITING <COGS_DIR>/server_designer.py...
```

Write the file:

```python
"""
cogs/server_designer.py — AI-generated Discord server layouts.

Commands:
    /ai_server_design      Full server: 6 categories, ~30 channels, 5 roles
    /ai_category_design    One category: 3-6 channels, 2-4 roles

Both open a modal, generate a JSON layout with an LLM (via ai_client.py's
multi-provider fallback chain), show a preview with Approve/Cancel, and
only touch the server on approval. Admin-only.
"""

import json

import discord
from discord import ui, TextStyle, ButtonStyle, Interaction, app_commands
from discord.ext import commands

from ai_client import get_unified_ai_response, extract_and_load_json, OPENROUTER_API_KEY


# ── Prompts ──────────────────────────────────────────────────────────────

def _server_prompt(theme: str, style: str) -> str:
    return (
        "You are an expert Discord community architect. Design a fully customized "
        f"Discord server for: '{theme}'.\n"
        f"Tone preferences: {style}\n\n"
        "Output ONLY raw JSON. No markdown fences, no preamble.\n\n"
        "CRITICAL ARCHITECTURE RULE (6 CATEGORIES):\n"
        "1. ENTRANCE (4 text: Verification, Roles, Introductions, Announcements)\n"
        "2. MAIN (6 text: General, Offtopic, Memes, Music, Media, Bot Spam)\n"
        "3. VOICE (4 voice: VC 1, VC 2, VC 3, AFK)\n"
        "4. SPECIAL INTEREST (5 text: deep sub-topics of the theme)\n"
        "5. GAMES/FUN (3 text + 1 Game VC)\n"
        "6. STAFF (2 text + 1 Staff VC)\n\n"
        "CRITICAL ROLES RULE (5 ROLES):\n"
        "  - 1 Admin/Mod - hoisted, all-caps with crown/shield emoji\n"
        "  - 1 identity role - color-only, non-hoisted, matching hex\n"
        "  - 3 fun/member roles - color-only, non-hoisted\n"
        '  Each: {"name": "...", "color": "FF5500", "hoist": true/false, "mentionable": false}\n'
        '  "color": hex without #, or "default" for no color\n\n'
        "CRITICAL AESTHETIC RULES:\n"
        "1. Categories: UPPERCASE in creative brackets with emoji\n"
        "2. Text channels: emoji + '-' + name\n"
        "3. Voice channels: sound emoji + '-' + name\n\n"
        "Output exactly:\n"
        "{\n"
        '  "roles": [ ... 5 items ... ],\n'
        '  "categories": [\n'
        '    {"name": "...", "channels": [\n'
        '      {"name": "...", "type": "text", "topic": "desc"},\n'
        '      {"name": "...", "type": "voice", "topic": ""}\n'
        "    ]}\n"
        "  ]\n"
        "}\n"
        "IMPORTANT: Start with '{' directly. No explanations."
    )


def _category_prompt(theme: str) -> str:
    return (
        f"Design ONE Discord category for: '{theme}'.\n"
        "Output ONLY raw JSON. 3-6 channels, mix of text & voice.\n\n"
        "ROLES: 2-4 themed roles complementing this category.\n"
        '  Each: {"name": "...", "color": "FF5500", "hoist": false, "mentionable": false}\n\n'
        "AESTHETICS:\n"
        "1. Category: UPPERCASE, brackets, emoji\n"
        "2. Text: emoji + '-' + name\n"
        "3. Voice: sound emoji + '-' + name\n\n"
        "JSON:\n"
        "{\n"
        '  "roles": [ ... ],\n'
        '  "category": {\n'
        '    "name": "...",\n'
        '    "channels": [\n'
        '      {"name": "...", "type": "text", "topic": "..."},\n'
        '      {"name": "...", "type": "voice", "topic": ""}\n'
        "    ]\n"
        "  }\n"
        "}\n"
        "IMPORTANT: Start with '{' directly."
    )


# ── Preview text ─────────────────────────────────────────────────────────

def _preview_lines(theme: str, data: dict, is_full_server: bool) -> str:
    roles = data.get("roles", [])
    if is_full_server:
        categories = data.get("categories", [])
        total_channels = sum(len(c.get("channels", [])) for c in categories)
        header = (
            f"📁 **{len(categories)} categories** · "
            f"💬🔊 **{total_channels} channels** · 🏷️ **{len(roles)} roles**\n"
        )
    else:
        channels = data.get("category", {}).get("channels", [])
        header = f"📁 **1 category** · 💬🔊 **{len(channels)} channels** · 🏷️ **{len(roles)} roles**\n"

    lines = [f"**🧠 Here's what I'd build for \"{theme}\"** — check it over:\n", header]

    if roles:
        lines.append("**Roles:**")
        for r in roles:
            hoist = " 📌" if r.get("hoist") else ""
            color = f" `#{r.get('color')}`" if r.get("color", "default") != "default" else ""
            lines.append(f"  ▸ {r['name']}{hoist}{color}")
        lines.append("")

    if is_full_server:
        for cat in data.get("categories", []):
            chans = cat.get("channels", [])
            txt = sum(1 for c in chans if c.get("type") == "text")
            vc = sum(1 for c in chans if c.get("type") == "voice")
            lines.append(f"▸ {cat['name']}  *(💬{txt} 🔊{vc})*")
    else:
        lines.append(f"▸ {data['category']['name']}")

    preview_json = json.dumps(data, indent=2, ensure_ascii=False)
    if len(preview_json) > 1500:
        preview_json = preview_json[:1500] + "\n\n... *(truncated)*"
    lines.append(f"\n```json\n{preview_json}\n```")
    return "\n".join(lines)


# ── The build — only runs after Approve ─────────────────────────────────

class AIDesignConfirmView(ui.View):
    """Nothing here touches the server until Approve is clicked."""

    def __init__(self, data: dict, theme: str, guild: discord.Guild, is_full_server: bool):
        super().__init__(timeout=300)  # 5 minutes to decide
        self.data = data
        self.theme = theme
        self.guild = guild
        self.is_full_server = is_full_server

    @ui.button(label="Approve & Build", style=ButtonStyle.success, emoji="✅")
    async def approve(self, interaction: Interaction, button: ui.Button):
        for item in self.children:
            item.disabled = True
        await interaction.response.edit_message(view=self)
        await self._create_roles()
        if self.is_full_server:
            await self._build_full_server(interaction)
        else:
            await self._build_category(interaction)

    @ui.button(label="Cancel", style=ButtonStyle.danger, emoji="❌")
    async def cancel(self, interaction: Interaction, button: ui.Button):
        for item in self.children:
            item.disabled = True
        await interaction.response.edit_message(
            content="🚫 **Cancelled.** Nothing was created.", view=self
        )

    async def _create_roles(self):
        for role_data in self.data.get("roles", []):
            try:
                color = discord.Color.default()
                hex_str = role_data.get("color", "default")
                if hex_str and hex_str != "default":
                    color = discord.Color(int(hex_str.strip("#"), 16))
                await self.guild.create_role(
                    name=role_data["name"],
                    color=color,
                    hoist=role_data.get("hoist", False),
                    mentionable=role_data.get("mentionable", False),
                    reason=f"AI Server Designer — {self.theme}",
                )
            except Exception as e:
                print(f"[ServerDesigner] Role creation failed for '{role_data.get('name')}': {e}")

    async def _create_channels(self, category_data: dict):
        category = await self.guild.create_category(name=category_data["name"])
        for chan in category_data.get("channels", []):
            if chan["type"] == "text":
                await self.guild.create_text_channel(
                    name=chan["name"], category=category, topic=chan.get("topic", "")
                )
            elif chan["type"] == "voice":
                await self.guild.create_voice_channel(name=chan["name"], category=category)

    async def _build_full_server(self, interaction: Interaction):
        for cat_data in self.data.get("categories", []):
            await self._create_channels(cat_data)
        await interaction.followup.send(
            f"✅ **Done!** Your server for '{self.theme}' is built.", ephemeral=True
        )

    async def _build_category(self, interaction: Interaction):
        await self._create_channels(self.data["category"])
        await interaction.followup.send("✅ **Category built!**", ephemeral=True)


# ── Modals — where the admin describes what they want ───────────────────

class AIServerSetupModal(ui.Modal, title="AI Server Designer"):
    theme_input = ui.TextInput(
        label="What is the theme of the server?",
        placeholder="e.g., Cyberpunk hacker den, Cozy cottagecore book club...",
        style=TextStyle.short,
        required=True,
        max_length=100,
    )
    style_input = ui.TextInput(
        label="Extra instructions / tone (optional)",
        placeholder="e.g., Make channel names funny, use lots of emojis...",
        style=TextStyle.paragraph,
        required=False,
        max_length=300,
    )

    async def on_submit(self, interaction: Interaction):
        if not OPENROUTER_API_KEY:
            return await interaction.response.send_message(
                "❌ Missing OPENROUTER_API_KEY. Check `.env`.", ephemeral=True
            )
        await interaction.response.defer(ephemeral=True, thinking=True)
        theme = self.theme_input.value
        style = self.style_input.value or "Standard, clean, and thematic."

        raw = await get_unified_ai_response(
            messages=[
                {"role": "system", "content": _server_prompt(theme, style)},
                {"role": "user", "content": f"Build the 6-category server for: {theme}"},
            ],
            max_tokens=3000,
        )
        if raw is None:
            return await interaction.followup.send(
                "❌ Every AI provider is currently unavailable. Try again in a minute.",
                ephemeral=True,
            )
        try:
            data = extract_and_load_json(raw)
        except json.JSONDecodeError:
            return await interaction.followup.send(
                "❌ The AI didn't return valid JSON. Try again.", ephemeral=True
            )

        view = AIDesignConfirmView(data=data, theme=theme, guild=interaction.guild, is_full_server=True)
        await interaction.followup.send(_preview_lines(theme, data, True), view=view, ephemeral=True)


class AICategorySetupModal(ui.Modal, title="AI Category Designer"):
    theme_input = ui.TextInput(
        label="What is the theme of this category?",
        placeholder="e.g., A competitive esports wing, A lo-fi study corner...",
        style=TextStyle.paragraph,
        required=True,
        max_length=200,
    )

    async def on_submit(self, interaction: Interaction):
        if not OPENROUTER_API_KEY:
            return await interaction.response.send_message(
                "❌ Missing OPENROUTER_API_KEY. Check `.env`.", ephemeral=True
            )
        await interaction.response.defer(ephemeral=True, thinking=True)
        theme = self.theme_input.value

        raw = await get_unified_ai_response(
            messages=[
                {"role": "system", "content": _category_prompt(theme)},
                {"role": "user", "content": f"Build a category for: {theme}"},
            ],
            max_tokens=3000,
        )
        if raw is None:
            return await interaction.followup.send(
                "❌ Every AI provider is currently unavailable. Try again in a minute.",
                ephemeral=True,
            )
        try:
            data = extract_and_load_json(raw)
        except json.JSONDecodeError:
            return await interaction.followup.send(
                "❌ The AI didn't return valid JSON. Try again.", ephemeral=True
            )
        if "category" not in data:
            return await interaction.followup.send("❌ Bad AI response — try again.", ephemeral=True)

        view = AIDesignConfirmView(data=data, theme=theme, guild=interaction.guild, is_full_server=False)
        await interaction.followup.send(_preview_lines(theme, data, False), view=view, ephemeral=True)


# ── The cog ──────────────────────────────────────────────────────────────

class ServerDesigner(commands.Cog):
    """AI-generated Discord server layouts — categories, channels, roles."""

    def __init__(self, bot: commands.Bot):
        self.bot = bot

    @app_commands.command(name="ai_server_design", description="🤖 Describe a server and have AI build it")
    @app_commands.checks.has_permissions(administrator=True)
    async def ai_server_design(self, interaction: Interaction):
        await interaction.response.send_modal(AIServerSetupModal())

    @app_commands.command(name="ai_category_design", description="🧩 Describe a category and have AI build it")
    @app_commands.checks.has_permissions(administrator=True)
    async def ai_category_design(self, interaction: Interaction):
        await interaction.response.send_modal(AICategorySetupModal())

    @app_commands.command(name="ai_probe_status", description="🔍 See which free AI models are currently ranked best")
    async def ai_probe_status(self, interaction: Interaction):
        from ai_client import _json_models_ranked, _json_probe_complete, _json_probe_error

        if not _json_probe_complete:
            return await interaction.response.send_message("⏳ Still checking models...", ephemeral=True)
        if _json_probe_error:
            return await interaction.response.send_message(f"❌ {_json_probe_error}", ephemeral=True)

        lines = [f"**🔍 Live free models ({len(_json_models_ranked)} total)**\n"]
        for i, m in enumerate(_json_models_ranked[:15], 1):
            marker = "🏆" if i == 1 else f"{i}."
            lines.append(f"{marker} `{m}`")
        await interaction.response.send_message("\n".join(lines), ephemeral=True)


async def setup(bot: commands.Bot):
    if not OPENROUTER_API_KEY:
        print("⚠️  server_designer: OPENROUTER_API_KEY not set — cog loaded but won't respond")
    await bot.add_cog(ServerDesigner(bot))
```

```
✓ <COGS_DIR>/server_designer.py written.
```

✦ ───────── ◇ ───────── ✦

## ✦ STEP 05 — WIRING IT INTO THE BOT

◇ Two small edits to the human's existing bot — find these spots, don't rewrite the file

### 5.1 Load the cog

Find wherever the human's bot loads its other cogs (usually a loop or a list of
`bot.load_extension(...)` calls near startup) and add:

```python
try:
    await bot.load_extension("<COGS_DIR>.server_designer")
    print("✓ server_designer")
except Exception as e:
    print(f"⚠ server_designer cog failed to load: {e}")
```

Swap `<COGS_DIR>` for whatever the human answered in Step 00 (e.g. `cogs.server_designer`).

### 5.2 Start the model probe

Find the bot's `on_ready` function and add this inside it:

```python
from ai_client import launch_startup_probe
launch_startup_probe(loop=bot.loop)
```

It's safe to call more than once and never blocks startup — it just quietly finds the
best free model in the background.

✦ ───────── ◇ ───────── ✦

## ✦ STEP 06 — FIRST TEST

◇ Restart the bot and try it in a real server

```bash
python main.py
```

(Or whatever the human's entry point is called — ask if `main.py` isn't it.)

```
◇ VERIFYING

Run these in Discord, one at a time, in a server where
you're an admin:

    /ai_server_design
        → Opens a modal. Fill in a theme, submit.
        → Should show a preview with Approve/Cancel.
        → Click Cancel first, to confirm nothing gets
          built on a cancel.
        → Run it again and click Approve — real
          categories, channels, and roles should appear.

    /ai_category_design
        → Same flow, but for a single category.

    /ai_probe_status
        → Should list the free models currently ranked
          best, or "Still checking models..." if the
          probe hasn't finished yet.

⟡ REPORT RESULTS ⟡
```

If the modal never opens, the bot likely hasn't synced slash commands — check that
`bot.tree.sync()` runs in `on_ready`.

If you get "Missing OPENROUTER_API_KEY," go back to Step 02 — the value probably still
holds the placeholder.

If the AI keeps failing to return valid JSON, that's normal occasionally — the fallback
chain retries the next provider automatically. If it fails consistently, run
`/ai_probe_status` to see if the model probe actually found live models.

✦ ───────── ◇ ───────── ✦

## ✦ STEP 07 — DONE

```
✦  AI SERVER DESIGNER  O N L I N E  ✦

Your bot can now design and build Discord servers from a prompt.

◇ WHAT YOU HAVE

     🧠  /ai_server_design      Full server: 6 categories, ~30
                                channels, 5 roles
     🧩  /ai_category_design    One category: 3-6 channels,
                                2-4 roles
     🔍  /ai_probe_status       See which free model is
                                currently winning

◇ FILES ADDED

     ai_client.py                     Multi-provider AI client
     <COGS_DIR>/server_designer.py    The feature itself

◎ SYSTEM READY
```

✦ ───────── ◇ ───────── ✦

## ◇ CUSTOMISING THE LAYOUT

- **Change the number of categories or roles:** edit the `CRITICAL ARCHITECTURE RULE`
  and `CRITICAL ROLES RULE` blocks in `_server_prompt()` / `_category_prompt()`. Keep
  the counts fixed — "generate 6 categories," not "4-6" — the AI follows a fixed number
  far more reliably than a range.
- **Change the visual style:** the `emoji + '-' + name` channel-naming convention lives
  in the `CRITICAL AESTHETIC RULES` block in the same two functions.
- **Pin a specific model:** pass `model_override="<model-id>"` to
  `get_unified_ai_response()` — it always wins over the auto-detected ranking.

## ◇ REFERENCE — things that will bite you

| Symptom | Likely cause | Fix |
|---|---|---|
| "Missing OpenRouter API key" | `.env` not loaded, or the wrong variable name | Confirm `load_dotenv(override=True)` runs; check the variable name matches |
| AI keeps failing to return JSON | The current best-ranked model is having a bad day | It usually self-corrects on retry; if not, check `/ai_probe_status` |
| Preview shows 0 roles | The model skipped the roles instruction | Raise `max_tokens`, or pin a larger model with `model_override` |
| Rate-limited partway through a build | Discord's own rate limits, not the AI | Add `await asyncio.sleep(0.5)` between the `create_*` calls in `_create_channels` |
| Every provider fails | API keys expired, or daily free quota used up | `get_unified_ai_response()` returns `None` when this happens — check `.env` and quotas |
| Role creation fails but the rest works | A bad color hex, or a permissions issue | Each role is wrapped in its own try/except — check the console for which one |
