In production you run the bot with **`npm start`**. That starts the sharding manager, which checks your setup, syncs slash commands, optionally serves a health check, and launches the shard processes.

![What npm start does: six startup checks, then shard processes under a ShardingManager](images/startup-flow.png)

## Before you go live

| Check | Why |
| --- | --- |
| `DISCORD_TOKEN` is set on the server (in `.env` or the platform's settings) | The only required value. |
| `DEV_GUILD_ID` is **empty** | So slash commands are registered globally, in every server. |
| `PREFIX_ENABLED` matches your intent settings | Prefix commands need **Message Content Intent** in the Developer Portal. Use `false` for a slash-only bot. |
| `OWNER_IDS` contains your user ID | For `ownerOnly` commands and to skip cooldowns. |
| `TOTAL_SHARDS=auto` (the default) | Discord picks the shard count. |
| Node.js is **20.12 or newer** on the server | Required (`engines` in `package.json`). |
| `.env` is **not** in Git | The repository's `.gitignore` already excludes it. |

Install only what the bot needs at runtime (ESLint and Prettier are development tools):

```bash
npm ci --omit=dev
```

## Sharding

Discord splits large bots into **shards**; each shard handles a part of the servers. Discord requires sharding once a bot is in 2,500 servers. This template is sharded from the start, so you never need to change code as the bot grows.

| Setting | Behavior |
| --- | --- |
| `TOTAL_SHARDS=auto` | The manager asks Discord for the recommended number of shards. A small bot gets one. |
| `TOTAL_SHARDS=4` | Exactly four shards. |

Things to know:

- Each shard is its **own Node.js process** (`src/bot.js`) with its own memory and cache.
- A shard that dies is **restarted** automatically by the manager.
- `/stats` gathers numbers from all shards with `broadcastEval`, and `/ping` shows which shard serves the current server.
- Cooldowns are kept per shard process, in memory.
- If you run `src/bot.js` directly (`npm run dev`) for a bot that needs sharding, Discord refuses the connection with **Sharding required**. Use `npm start` for such a bot.

The [discord.js sharding guide](https://discordjs.guide/sharding/) explains sharding in more depth.

## Running on a VPS or your own server

These steps work on any Linux server and on macOS. On Windows, use `copy .env.example .env` (Command Prompt) or `Copy-Item .env.example .env` (PowerShell) instead of `cp`, and any text editor instead of `nano`.

1. Install Node.js 20.12 or newer (22 LTS recommended) and Git.
2. Get the code and install it:

   ```bash
   git clone https://github.com/umutxyp/v14-discord-bot.git
   cd v14-discord-bot
   npm ci --omit=dev
   cp .env.example .env
   ```

3. Edit `.env` (for example with `nano .env`) and set at least `DISCORD_TOKEN`.
4. Start it:

   ```bash
   npm start
   ```

### Keeping it running

`npm start` stops when you close the terminal. The repository does not include a process-manager configuration, so use the tool you prefer to keep it running and to start it after a reboot (for example a systemd service, or PM2).

Whatever you use:

- Start the bot with `npm start` (or `node src/index.js`) from the project folder.
- The bot handles `SIGINT` and `SIGTERM`: it stops every shard cleanly, then exits with code `0`. Normal stop and restart commands therefore work fine.
- The bot **already restarts dead shards itself**. When the whole manager exits with code `1`, something is wrong with the setup (invalid token, missing intent, Discord rejected the connection). Read the log and fix the cause; restarting again and again will not help.

As an example, with PM2 installed globally:

```bash
pm2 start npm --name discord-bot -- start
pm2 logs discord-bot
```

## Hosting platforms

Platforms such as **Render**, **Railway** or **Replit** work as well:

| Setting on the platform | Value |
| --- | --- |
| Build / install command | `npm install` (or `npm ci --omit=dev`) |
| Start command | `npm start` |
| Node.js version | 20.12 or newer |
| Environment variables | `DISCORD_TOKEN` and any others from [Configuration](Configuration). No `.env` file is needed; the bot reads normal environment variables when the file is missing. |
| Health check | Set `PORT` (if the platform does not set it already) and point the platform's health check at `/`. |

## Health check

When `PORT` is set, the manager serves a small JSON status on that port. It answers any path, so `/` is fine:

```bash
curl -i http://localhost:3000/
```

| Situation | Status | Body |
| --- | --- | --- |
| Every shard is ready | `200` | `{"status":"ok","shards":[{"id":0,"ready":true}]}` |
| Some shards are still starting, or none yet | `503` | `{"status":"starting","shards":[{"id":0,"ready":false}]}` |

Uptime monitors can use it too: a `200` means all shards are connected. The health check exists only under `npm start`; `npm run dev` does not start it.

## Updating slash commands in production

| You want | Do this |
| --- | --- |
| Sync on every restart (default) | Keep `DEPLOY_ON_START=true` and restart the bot after changes. |
| Sync only when you choose | Set `DEPLOY_ON_START=false` and run `npm run deploy` after changing commands. |

Each sync **replaces** the whole registered list, so removed commands disappear from Discord too.

## Updating the bot

If you cloned with Git:

```bash
git pull
npm ci --omit=dev
```

Then restart the bot. If you changed the template's files yourself, `git pull` may report conflicts; resolve them before restarting.

## Logs

The bot writes to standard output (and warnings and errors to standard error):

```text
12:00:01 INFO  [Manager] Launching shard 0...
12:00:03 OK    [Shard 0] Logged in as YourBot#1234 — 1 guilds on shard(s) 0 of 1.
12:05:10 ERROR [Shard 0] Command "avatar" failed (prefix): ...
```

The scope (`[Manager]`, `[Deploy]`, `[Shard N]`, or `[Bot]` under `npm run dev`) tells you which process wrote the line. Colors are turned off automatically when the output is not a terminal, or when `NO_COLOR` is set, so log files stay clean.

## Security

- Keep the token only in `.env` or the platform's secret settings. Never commit it.
- If the token ever leaks, reset it in the Developer Portal (**Bot** → **Reset Token**) and update `DISCORD_TOKEN`.
- Replies never ping anyone (`allowedMentions` is empty), so user input echoed by a command cannot mass-mention a server.

See [Troubleshooting](Troubleshooting) if the bot does not start in production.
