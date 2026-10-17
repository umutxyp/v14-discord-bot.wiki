All settings are environment variables. The easiest way to set them is a `.env` file in the project folder; on a hosting platform you can set the same names in its dashboard instead. Everything is read and checked in `src/config.js`.

## How settings are loaded

- On start, `src/config.js` loads `.env` from the **project root** (the folder that contains `package.json`) with Node's built-in `process.loadEnvFile()`. It does not matter which folder you start the bot from.
- If there is **no** `.env` file, that is fine: the values are taken from the normal environment. This is how hosting platforms work.
- Values are **trimmed**, and an **empty** value means "use the default".
- Two values are checked strictly (`TOTAL_SHARDS` and `ACCENT_COLOR`). A wrong value stops the bot immediately with a clear message; see [Validation errors](#validation-errors).

Start from the example file:

```bash
cp .env.example .env
```

## All variables

| Variable | Default | Required | What it does |
| --- | --- | --- | --- |
| `DISCORD_TOKEN` | (none) | **Yes** | The bot token from the Developer Portal (**Bot** tab → **Reset Token**). |
| `PREFIX_ENABLED` | `true` | No | Turns prefix (message) commands on or off. Set `false` for a slash-only bot that does not need the Message Content intent. |
| `PREFIX` | `!` | No | The prefix for message commands, for example `!help`. |
| `OWNER_IDS` | (empty) | No | Comma-separated user IDs. Owners skip cooldowns and can use `ownerOnly` commands. |
| `DEV_GUILD_ID` | (empty) | No | When set, slash commands are registered in this one server only, so changes appear instantly. Leave empty to register globally. |
| `DEPLOY_ON_START` | `true` | No | Sync slash commands with Discord every time `npm start` runs. |
| `TOTAL_SHARDS` | `auto` | No | Number of shards. `auto` uses Discord's recommended count; a positive whole number fixes it. |
| `BOT_STATUS` | `Umut Bayraktar ♥ /help` | No | The bot's custom status text. |
| `ACCENT_COLOR` | `#5865F2` | No | Accent color of the Components V2 cards (hex). |
| `PORT` | (empty) | No | If set, serves a JSON health check on this port. Useful for hosting platforms and uptime monitors. |

The `.env.example` file in the repository contains all of these with short comments.

## Each variable in detail

### `DISCORD_TOKEN`

The only required value. Without it, the bot stops with:

```text
DISCORD_TOKEN is missing. Copy .env.example to .env and paste your bot token.
```

> **Note:** For compatibility with older setups, a variable named `TOKEN` is also read when `DISCORD_TOKEN` is empty.

### `PREFIX_ENABLED`

- **True values:** `1`, `true`, `yes`, `on` (any capitalization).
- **Any other non-empty value** (for example `false`, `0`, `no`, `off`) turns prefix commands **off**.
- **Empty or missing:** the default `true`.

When it is `true`, the bot connects with the `GuildMessages` and `MessageContent` intents and `npm start` checks that **Message Content Intent** is enabled for your application. When it is `false`, the bot only asks for the `Guilds` intent, ignores messages completely, and `/help` stops showing prefix forms.

### `PREFIX`

Any text works, including more than one character (for example `?` or `bot.`). Special characters are handled safely. Notes:

- The prefix itself is matched exactly, so letters in it are case-sensitive. **Command names** after it are not: `!PING` works like `!ping`.
- A space after the prefix is allowed: `! ping` works too.
- Mentioning the bot always works as a prefix (as long as `PREFIX_ENABLED` is on), whatever you set here: `@YourBot help`.

### `OWNER_IDS`

A comma-separated list of Discord user IDs, for example:

```dotenv
OWNER_IDS=123456789012345678,234567890123456789
```

Owners:

- can run commands marked `ownerOnly: true`;
- are **not** affected by cooldowns.

Owners still need the normal user permissions a command asks for. To copy a user ID, turn on **Developer Mode** in Discord (**User Settings** → **Advanced**), then right-click the user and choose **Copy User ID**.

### `DEV_GUILD_ID`

The ID of a server (guild) used for testing. When it is set, `npm start`, `npm run dev` and `npm run deploy` register the slash commands **only in that server**, and updates show up instantly. Leave it empty in production so commands are registered **globally** (in every server the bot is in).

> **Note:** Each sync overwrites the commands of one scope only: either that server or the global list. If you switch from a test server to global, the old server copies stay in the test server, so you may see every command twice there. See [Troubleshooting](Troubleshooting#every-slash-command-shows-up-twice).

### `DEPLOY_ON_START`

Uses the same true values as `PREFIX_ENABLED`. When `true`, `npm start` registers the slash commands before spawning shards. Set it to `false` if you prefer to sync by hand with `npm run deploy` after you change commands.

`npm run dev` always syncs, whatever this is set to.

### `TOTAL_SHARDS`

- `auto` (lowercase, the default): the sharding manager asks Discord how many shards it recommends.
- A positive whole number, such as `2`, starts exactly that many shard processes.

Anything else (`0`, `-1`, `1.5`, `AUTO`, `abc`) stops the bot with:

```text
TOTAL_SHARDS must be "auto" or a positive integer, received "<value>".
```

This setting only matters for `npm start`. `npm run dev` runs a single process without sharding. More in [Deployment](Deployment#sharding).

### `BOT_STATUS`

Shown as the bot's **custom status** (the line under its name in the member list).

```dotenv
BOT_STATUS=Type /help to get started
```

### `ACCENT_COLOR`

A hex color, with or without `#`: `#5865F2`, `5865F2` and `#ff0000` are all valid. It is used as the accent of the cards the bot sends (help, stats, the "Pinging..." card and your own `ui.container()` calls). Success, warning and error cards keep their own green, yellow and red. An invalid value stops the bot with:

```text
ACCENT_COLOR must be a hex color such as #5865F2, received "<value>".
```

### `PORT`

When set to a port number, `npm start` starts a small HTTP server that answers every request with the shard status:

| Situation | HTTP status | Body |
| --- | --- | --- |
| Every shard is ready | `200` | `{"status":"ok","shards":[{"id":0,"ready":true}]}` |
| Shards are still starting (or none yet) | `503` | `{"status":"starting","shards":[...]}` |

The health check runs only under `npm start` (the sharding manager). `npm run dev` does not start it. More in [Deployment](Deployment#health-check).

## Other environment variables

| Variable | Effect |
| --- | --- |
| `NO_COLOR` | If it is set (to anything), log lines are printed without colors. Colors are also turned off automatically when the output is not a terminal (for example when logs go to a file). |

## Example setups

**Local development, both command types, instant slash updates:**

```dotenv
DISCORD_TOKEN=your-token
DEV_GUILD_ID=your-test-server-id
OWNER_IDS=your-user-id
```

Run it with `npm run dev`.

**Production, slash commands only (no privileged intent needed):**

```dotenv
DISCORD_TOKEN=your-token
PREFIX_ENABLED=false
TOTAL_SHARDS=auto
BOT_STATUS=Use /help
PORT=3000
```

Run it with `npm start`.

**Production with a custom prefix and color, syncing commands by hand:**

```dotenv
DISCORD_TOKEN=your-token
PREFIX=?
ACCENT_COLOR=#EB459E
DEPLOY_ON_START=false
```

Run `npm run deploy` once after each command change, then `npm start`.

## Settings that live in the code

A few values are not environment variables. Change them in the file listed if you need to.

| Setting | Value | File |
| --- | --- | --- |
| Default cooldown (for commands that do not set `cooldown`) | `3` seconds | `src/config.js` (`defaultCooldown`) |
| Gateway intents | `Guilds`, plus `GuildMessages` and `MessageContent` when prefix commands are on | `src/bot.js` |
| Message cache | 100 messages per channel; reactions are not cached | `src/bot.js` (`makeCache`) |
| Message sweeper | every 3,600 s, removes cached messages older than 1,800 s | `src/bot.js` (`sweepers`) |
| Allowed mentions | none (replies never ping anyone) | `src/bot.js`, `src/utils/ui.js` |
| Card colors | success `#57F287`, warning `#FEE75C`, danger `#ED4245`, brand = `ACCENT_COLOR` | `src/utils/ui.js` (`Colors`) |
| Help category icons | `general` 🧭, `info` 📊, any other folder 📁 | `src/commands/general/help.js` (`CATEGORY_EMOJIS`) |
| Shards listed in `/stats` | first 15, then "…and N more" | `src/commands/info/stats.js` (`MAX_LISTED_SHARDS`) |
| Avatar and banner size | 4096 px | `avatar.js`, `banner.js` (`SIZE`) |
| Shard respawn | on (a dead shard is restarted) | `src/index.js` (`respawn: true`) |

## Validation errors

These come from `src/config.js` and appear before anything else starts:

| Message | Fix |
| --- | --- |
| `TOTAL_SHARDS must be "auto" or a positive integer, received "…".` | Use `auto` (lowercase) or a whole number of at least 1. |
| `ACCENT_COLOR must be a hex color such as #5865F2, received "…".` | Use a 6-digit hex color like `#5865F2`. |
| `TypeError: process.loadEnvFile is not a function` | Your Node.js is older than 20.12. Update it ([Installation](Installation#step-1-install-nodejs)). |

For problems after startup, see [Troubleshooting](Troubleshooting).
