# Local Setup — marceline-openclaw

## Prerequisites

- Node.js 24 (or 22.14+): `node --version`
- A Telegram bot token from @BotFather
- An API key from your model provider (Anthropic recommended)
- This repo cloned to `/opt/marceline-openclaw`

---

## Step 1 — Install OpenClaw

```bash
curl -fsSL https://openclaw.ai/install.sh | bash
```

Verify: `openclaw --version`

---

## Step 2 — Run onboarding

```bash
openclaw onboard --install-daemon
```

The wizard will ask for:
- Model provider (choose Anthropic or OpenAI)
- API key for that provider
- Whether to install as a background daemon (yes for persistent use)

This creates `~/.openclaw/openclaw.json` with defaults.

---

## Step 3 — Configure the gateway

Copy the config template into place:

```bash
cp /opt/marceline-openclaw/config/openclaw.example.json5 ~/.openclaw/openclaw.json
```

Then open it and fill in:

1. **`channels.telegram.botToken`** — your bot token, or set `TELEGRAM_BOT_TOKEN` in env  
2. **`channels.telegram.allowFrom`** — your numeric Telegram user ID (see below)
3. **`agents.defaults.model.primary`** — confirm the model matches your provider
4. **`agents.defaults.userTimezone`** — your local timezone string
5. **`gateway.auth.token`** — generate a random token: `openssl rand -hex 32`

### Finding your Telegram user ID

Start the gateway first, DM your bot once, then:

```bash
openclaw logs --follow
# read `from.id` from the inbound message line
```

Or via the API directly:

```bash
curl "https://api.telegram.org/bot<your-token>/getUpdates"
```

---

## Step 4 — Set environment variables

Copy the env example and fill it in:

```bash
cp /opt/marceline-openclaw/.env.example /opt/marceline-openclaw/.env
# edit .env and add your real keys
```

OpenClaw reads `~/.openclaw/.env` automatically. You can also symlink:

```bash
ln -s /opt/marceline-openclaw/.env ~/.openclaw/.env
```

---

## Step 5 — Start the gateway

If you installed as a daemon:

```bash
openclaw gateway status
openclaw gateway start   # if not running
```

Or run in foreground for debugging:

```bash
openclaw gateway
```

Verify it's listening:

```bash
openclaw gateway status
# should show: Gateway listening on port 18789
```

---

## Step 6 — Approve your Telegram DM

When you first DM the bot, it will return a pairing code (if using `dmPolicy: "pairing"`) or be immediately ready (if you set `allowFrom` with your user ID).

To confirm everything is wired up:

```bash
openclaw pairing list telegram   # if using pairing mode
openclaw pairing approve telegram <CODE>
```

---

## Step 7 — Open the dashboard (optional)

```bash
openclaw dashboard
```

This opens the Control UI at `http://127.0.0.1:18789`. Useful for testing without Telegram.

---

## Verify workspace bootstrap

OpenClaw injects these files from `/opt/marceline-openclaw` into every system prompt:

- `AGENTS.md` — runtime constraints
- `IDENTITY.md` — personality
- `SOUL.md` — operating philosophy
- `USER.md` — user preferences
- `MEMORY.md` — durable working memory

To confirm injection is working: send the bot "what's in your IDENTITY file?" — it should describe the Marceline personality.

---

## Troubleshooting

| Problem | Fix |
|---|---|
| Bot doesn't respond | Check `openclaw logs --follow`; verify `allowFrom` has your user ID |
| Wrong personality | Check `agents.defaults.workspace` points to this repo |
| Model errors | Verify your API key is set and the model name is correct |
| Gateway not starting | Run `openclaw doctor` for diagnostics |

---

## What's next (v1.5)

- Enable morning briefing: set `agents.defaults.heartbeat.every: "1d"` with a target and prompt
- Improve memory compression: see `docs/04-memory-policy.md`
- Add web search tool: set `tools.profile: "coding"` or add `web_search` to `tools.allow`
