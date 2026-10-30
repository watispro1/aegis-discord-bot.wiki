# Self-hosting

The source is public so it can be read and reviewed, but it is **not open source**: the licence is proprietary, all rights reserved (`"license": "UNLICENSED"`). Ask the author before running your own copy. With permission, you need:

- Node.js 20 or newer (CI and the Docker image use Node 22).
- A MongoDB database (Atlas or local).
- A Discord application with a bot user. Under **Bot** in the Developer Portal, turn on the Server Members, Message Content and Presence intents.

```bash
git clone https://github.com/watispro1/AegisDeno.git
cd AegisDeno
npm ci
cp .env.example .env
npm run dev                 # run from source with tsx
npm run build && npm start  # compiled
```

## Environment variables

| Variable | Required | What it does |
|---|---|---|
| `DISCORD_TOKEN` | yes | Bot token. |
| `DISCORD_APPLICATION_ID` | yes | Application (client) ID; also builds the invite link and is the dashboard's OAuth client ID. |
| `MONGO_URI` | yes | MongoDB connection string. |
| `DISCORD_TEST_GUILD_ID` | no | Register commands to one server only (instant, for testing). |
| `DISCORD_CLEAR_GUILD_IDS` | no | Server IDs whose guild-scoped commands are cleared at startup. |
| `DISCORD_OWNER_ID` | no | Your user ID, for the developer commands. |
| `LOG_LEVEL` | no | `info` (default) or `debug`. |
| `SITE_URL` | in production | Public origin of the website, no trailing slash. |
| `PORT` | no | Website port, default 3000. |
| `BOT_INVITE_URL` | no | Base invite URL; must be an https discord.com link, otherwise ignored. |
| `SUPPORT_SERVER_URL` | no | Support server link on the website. |
| `CONTACT_EMAIL` | no | Email on the terms and privacy pages. |
| `DISCORD_CLIENT_SECRET` | for the dashboard | OAuth2 client secret. |
| `DASHBOARD_SESSION_SECRET` | for the dashboard | At least 32 characters (`openssl rand -hex 32`). |
| `DASHBOARD_REDIRECT_URI` | no | Must match an OAuth2 redirect in the Developer Portal. |
| `TOPGG_TOKEN`, `TOPGG_WEBHOOK_AUTH` | no | Top.gg server count and vote webhook. |

Slash commands are registered every time the bot starts. The website and the dashboard are served by the same process.

## Fly.io
`fly.toml` and the `Dockerfile` are set up for Fly.io (app `aegisdeno`, region `dfw`, one always-on machine). Pushes to `main` deploy automatically from GitHub Actions once the `check` job passes (needs a `FLY_API_TOKEN` secret). By hand:

```bash
fly secrets set DISCORD_TOKEN="..." DISCORD_APPLICATION_ID="..." MONGO_URI="..." SITE_URL="https://your-app.fly.dev"
fly deploy
```

More detail: [DEPLOYMENT.md](https://github.com/watispro1/AegisDeno/blob/main/DEPLOYMENT.md), [OPERATIONAL.md](https://github.com/watispro1/AegisDeno/blob/main/OPERATIONAL.md), https://aegisdeno.fly.dev/docs#self-hosting
