![v14-discord-bot: one file per command that runs as /slash and !prefix](images/banner.png)

**v14-discord-bot** is a production-ready Discord bot template built on **discord.js v14.27**. You write each command **once, in one file**, and it works both as a slash command (`/ping`) and as a prefix command (`!ping`). Replies use Discord's **Components V2** layout (containers, sections, galleries, buttons and menus), and the bot starts through a **ShardingManager**, so the same code works for one small server or for thousands of them.

It is a good starting point if you want to build your own bot without first writing the boring parts: a command loader, argument parsing, cooldowns, permission checks, error handling, slash command syncing and sharding are already done.

> **Note:** This repository merges and replaces the older `discordJS-V14`, `discordjs-14-slash-and-prefix-command-bot` and `slash-command-bot` templates.

## Why this template

| What you get | Why it helps |
| --- | --- |
| **One command, two ways to run it** | A single `execute(ctx)` serves `/command` and `!command`. You never write the same command twice. |
| **Typed prefix arguments** | Prefix arguments are parsed from the slash options: users, roles, channels, numbers, booleans, choices, subcommands and `"quoted text"`. |
| **Components V2 interface** | Messages use containers, sections, thumbnails, media galleries, buttons and select menus instead of embeds. |
| **Sharding out of the box** | `npm start` launches a `ShardingManager` with `TOTAL_SHARDS=auto`. `/stats` collects numbers from every shard. |
| **Safe startup** | The token and the Message Content intent are checked before any shard starts, so a wrong setup does not crash-loop. |
| **Complete command system** | Categories (folder names), aliases, per-user cooldowns, user and bot permission checks, owner-only commands and autocomplete. |
| **Friendly errors** | Wrong arguments show the correct usage. Unexpected errors are logged with the shard and answered politely. |
| **Slash command sync** | Commands are synced on start (globally or to one test server), or by hand with `npm run deploy`. |
| **Hosting friendly** | Optional health-check endpoint (`PORT`), graceful shutdown, minimal intents, cache limits and sweepers. |
| **One runtime dependency** | Only `discord.js`. The `.env` file is read by Node.js itself, so there is no `dotenv` package. |

## Quick start

You need **Node.js 20.12 or newer** (22 LTS is recommended) and a Discord account.

1. Create an application in the [Discord Developer Portal](https://discord.com/developers/applications). On the **Bot** tab, click **Reset Token** and copy the token. If you want prefix commands, turn on **Message Content Intent** on the same tab.
2. Invite the bot to your server with the `bot` and `applications.commands` scopes ([how](Installation#step-4-invite-the-bot-to-your-server)).
3. Download the code and install it:

   ```bash
   git clone https://github.com/umutxyp/v14-discord-bot.git
   cd v14-discord-bot
   npm install
   cp .env.example .env
   ```

4. Open `.env` and paste your token after `DISCORD_TOKEN=`.
5. Start the bot:

   ```bash
   npm start
   ```

6. In your server, type `/help` or `!help`.

Using Windows? `cp` does not work in Command Prompt. The [Installation](Installation) page has the commands for every system.

## Built-in commands

| Slash | Prefix (default `!`) | What it does |
| --- | --- | --- |
| `/help [command]` | `!help`, `!h`, `!commands`, `!yardim` | Interactive help with a category menu, or details about one command. |
| `/ping` | `!ping`, `!latency`, `!gecikme` | WebSocket and API latency, shard info and a **Refresh** button. |
| `/avatar [user]` | `!avatar`, `!av`, `!pp`, `!pfp` | Global and server avatar with PNG / JPG / WEBP (and GIF) links. |
| `/banner [user]` | `!banner`, `!bnr`, `!afis` | Profile and server banner, or the profile accent color. |
| `/stats` | `!stats`, `!botinfo`, `!info`, `!istatistik` | Servers, members, memory and a per-shard breakdown from all shards. |

Mentioning the bot works as a prefix too: `@YourBot ping`. See [Commands](Commands) for every option and reply.

## Adding your own command

Create a file in `src/commands/<category>/`. It is loaded automatically, works as a slash and a prefix command, and appears in `/help` under its folder name:

```js
'use strict';

const { InteractionContextType, SlashCommandBuilder } = require('discord.js');
const ui = require('../../utils/ui');

/** @type {import('../../utils/loader').Command} */
module.exports = {
  data: new SlashCommandBuilder()
    .setName('hello')
    .setDescription('Says hello.')
    .setContexts(InteractionContextType.Guild),
  aliases: ['hi'], // also !hi

  async execute(ctx) {
    const container = ui.container().addTextDisplayComponents((t) => t.setContent(`### 👋 Hello, ${ctx.user.username}!`));
    return ctx.reply(ui.payload([container]));
  },
};
```

The full guide, with options, buttons, select menus, autocomplete and subcommands, is on [Writing Commands](Writing-Commands).

## Wiki pages

| Page | What you will find |
| --- | --- |
| [Installation](Installation) | Requirements, creating the Discord app, inviting the bot, and installing on Windows, macOS and Linux. |
| [Configuration](Configuration) | Every `.env` variable with its default, plus the settings that live in the code. |
| [Commands](Commands) | Every built-in command, its options, aliases, cooldown and how prefix arguments are written. |
| [Writing Commands](Writing-Commands) | How to add commands, the `ctx` API, buttons, menus, autocomplete, usage errors and events. |
| [Architecture](Architecture) | Project structure, how the manager, shards, events and the command pipeline fit together. |
| [Deployment](Deployment) | Running in production: sharding, VPS, hosting platforms, the health check and logs. |
| [Troubleshooting](Troubleshooting) | Real error messages, what causes them and how to fix them, plus an FAQ. |
| [Contributing](Contributing) | How to propose changes, code style, and how to report bugs and security issues. |
| [Türkçe Rehber](Turkce-Rehber) | A short guide in Turkish. |

## Useful links

- [discord.js guide](https://discordjs.guide)
- [Components V2 guide](https://discordjs.guide/popular-topics/display-components)
- [Sharding guide](https://discordjs.guide/sharding/)
- [Discord Developer Portal](https://discord.com/developers/applications)

## Credits

v14-discord-bot is made and maintained by **[Umut Bayraktar](https://github.com/umutxyp)** at **[Codeshare](https://codeshare.me)**. It is released under the **MIT License**, so you can use it for your own bots, free or commercial.

If the template helped you, a star on the [repository](https://github.com/umutxyp/v14-discord-bot) is appreciated.
