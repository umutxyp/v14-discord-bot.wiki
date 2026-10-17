This page takes you from nothing to a bot that answers `/ping` and `!ping` in your server. Every step is written for beginners, and commands are given for Windows, macOS and Linux where they differ.

![Five setup steps and what a healthy start looks like in the terminal](images/setup-steps.png)

## Requirements

| What | Version | Notes |
| --- | --- | --- |
| **Node.js** | **20.12.0 or newer** | Set in `package.json` (`"engines": { "node": ">=20.12.0" }`). Version **22 LTS** is recommended. |
| **npm** | comes with Node.js | Used to install packages and run the scripts. |
| **Git** | any recent version | Optional. You can download the code as a ZIP file instead. |
| **A Discord account** | | You create a bot application with it. |
| **discord.js** | `^14.27.0` | Installed for you by `npm install`. It is the only runtime dependency. |

> **Note:** Node.js 20.12 is the minimum because the bot reads `.env` with `process.loadEnvFile()`, which older versions do not have. On an older version the bot stops with `TypeError: process.loadEnvFile is not a function`.

## Step 1: Install Node.js

Check whether Node.js is already installed:

```bash
node -v
```

If it prints `v20.12.0` or higher (for example `v22.x.x`), skip to Step 2. Otherwise install it:

| System | How to install |
| --- | --- |
| **Windows** | Download the **LTS** installer from [nodejs.org](https://nodejs.org) and run it. Keep the default options. Close and reopen your terminal afterwards. |
| **macOS** | Download the **LTS** installer from [nodejs.org](https://nodejs.org), or use Homebrew: `brew install node@22`. |
| **Linux** | Use your distribution's Node.js packages if they are 20.12 or newer, or install the LTS version from [nodejs.org](https://nodejs.org) (it also lists package-manager options). |

Run `node -v` again to confirm the version.

## Step 2: Create the Discord application

1. Open the [Discord Developer Portal](https://discord.com/developers/applications) and sign in.
2. Click **New Application**, give it a name and create it.
3. Open the **Bot** tab.
4. Click **Reset Token**, confirm, and **copy the token**. You will paste it into `.env` in Step 6.

> **Note:** The token is the password of your bot. Never share it, never put it in a screenshot and never commit it to Git. The repository's `.gitignore` already ignores `.env`. If a token leaks, click **Reset Token** again; the old one stops working.

## Step 3: Turn on the Message Content intent (prefix commands only)

Prefix commands such as `!ping` need to read message text, which Discord protects with a privileged intent.

1. Stay on the **Bot** tab.
2. Under **Privileged Gateway Intents**, turn on **Message Content Intent**.
3. Click **Save Changes**.

If you only want slash commands, skip this step and set `PREFIX_ENABLED=false` in Step 6. The bot then does not ask Discord for the intent at all.

> **Note:** If prefix commands are enabled but this intent is off, `npm start` refuses to start and tells you exactly that. See [Troubleshooting](Troubleshooting#prefix-commands-need-the-message-content-intent).

## Step 4: Invite the bot to your server

The bot needs two scopes: **`bot`** and **`applications.commands`** (the second one lets it register slash commands).

**Option A: URL Generator**

1. In the Developer Portal, open **OAuth2** → **URL Generator**.
2. Tick the scopes **bot** and **applications.commands**.
3. Under **Bot Permissions**, tick **View Channels**, **Send Messages**, **Send Messages in Threads** and **Read Message History**. These are the same permissions the bot's own **Invite me** button (in `/stats`) asks for.
4. Copy the generated URL, open it in your browser and pick your server.

**Option B: build the URL yourself**

Copy your **Application ID** from the **General Information** tab and put it into this link:

```text
https://discord.com/oauth2/authorize?client_id=YOUR_APPLICATION_ID&scope=bot%20applications.commands&permissions=274877975552
```

`274877975552` is the sum of the four permissions listed above.

> **Note:** You need the **Manage Server** permission in a server to add a bot to it. A personal test server is the easiest place to start.

## Step 5: Download the code

**With Git:**

```bash
git clone https://github.com/umutxyp/v14-discord-bot.git
cd v14-discord-bot
```

**Without Git:** open the [repository](https://github.com/umutxyp/v14-discord-bot), click **Code** → **Download ZIP**, extract it, and open a terminal inside the extracted folder (the one that contains `package.json`).

Then install the packages:

```bash
npm install
```

This installs `discord.js` plus the development tools (ESLint and Prettier). A `package-lock.json` is included, so `npm ci` works too and installs the exact locked versions. On a server where you will not run the linters, you can skip the development tools with `npm ci --omit=dev`.

## Step 6: Create the `.env` file

The settings live in a file called `.env` in the project folder (next to `package.json`). Copy the example file:

| System | Command |
| --- | --- |
| macOS / Linux | `cp .env.example .env` |
| Windows (PowerShell) | `Copy-Item .env.example .env` |
| Windows (Command Prompt) | `copy .env.example .env` |

Open `.env` in any text editor and paste your token:

```dotenv
DISCORD_TOKEN=paste-your-token-here
```

That is the only required setting. Everything else has a sensible default. While you develop, it is worth also setting `DEV_GUILD_ID` to your test server's ID so slash command changes show up instantly. Every option is explained on [Configuration](Configuration).

> **Note:** On Windows, make sure the file is really named `.env` and not `.env.txt`. Turn on **File name extensions** in File Explorer's **View** menu to check.

## Step 7: Start the bot

There are three ways to run it:

| Command | What it does | Use it for |
| --- | --- | --- |
| `npm start` | Runs `src/index.js`: checks the token and intent, syncs slash commands (when `DEPLOY_ON_START=true`), starts the optional health check and spawns the shards. | Production, and any time you want the full setup. |
| `npm run dev` | Runs `src/deploy.js` (always syncs commands), then `src/bot.js` as one process without sharding. | Local development and small bots. |
| `npm run deploy` | Only syncs slash commands with Discord, then exits. | After changing commands when `DEPLOY_ON_START=false`. |

For a first test, use:

```bash
npm start
```

A healthy start looks like this (times and names will differ):

```text
12:00:01 OK    [Deploy] Registered 5 slash commands globally.
12:00:01 INFO  [Manager] Launching shard 0...
12:00:01 INFO  [Manager] Launched 1 shard process(es).
12:00:02 INFO  [Shard 0] Loaded 5 commands (13 aliases).
12:00:02 INFO  [Shard 0] Registered 4 event listeners.
12:00:03 OK    [Shard 0] Logged in as YourBot#1234 — 1 guilds on shard(s) 0 of 1.
12:00:03 OK    [Manager] Shard 0 is ready.
```

With `DEV_GUILD_ID` set, the first line says `in guild <id>` instead of `globally`. To stop the bot, press **Ctrl + C**; all shards shut down cleanly.

## Step 8: Try it in Discord

In a channel the bot can see, try:

| Type | Expected result |
| --- | --- |
| `/help` | A help card with a category menu. |
| `!help` | The same card, through the prefix. |
| `/ping` or `!ping` | A latency card with a **Refresh** button. |
| `@YourBot` (mention only) | "My prefix is `!`. Try `!help` or `/help`." |
| `@YourBot ping` | The ping card, using the mention as the prefix. |

If slash commands do not show up, or prefix commands are ignored, see [Troubleshooting](Troubleshooting).

## Next steps

- Change the prefix, status text or color: [Configuration](Configuration)
- Learn every built-in command: [Commands](Commands)
- Add your first command: [Writing Commands](Writing-Commands)
- Put it online 24/7: [Deployment](Deployment)
