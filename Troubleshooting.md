Most problems show up as a clear message in the terminal. Find your message below. If yours is not here, check the [FAQ](#faq) at the bottom.

> **Note:** When you ask for help, never paste your token. It is safe to share the log lines; they do not contain it.

## The bot does not start

### `DISCORD_TOKEN is missing. Copy .env.example to .env and paste your bot token.`

The bot found no token.

1. Make sure a file named exactly `.env` exists in the project folder, next to `package.json` (not inside `src/`).
2. Make sure it contains `DISCORD_TOKEN=` followed by your token, with nothing else on that line.
3. On Windows, check the file is not called `.env.txt` (turn on **File name extensions** in File Explorer).
4. On a hosting platform, set `DISCORD_TOKEN` in the platform's environment settings.

### `Startup failed: The bot token is invalid. Check DISCORD_TOKEN in your .env file.`

Discord rejected the token (HTTP 401). You may have copied it incompletely, or it was reset.

1. Developer Portal → your application → **Bot** → **Reset Token**.
2. Copy the new token and replace the value of `DISCORD_TOKEN`.
3. Make sure you copied the **token**, not the Application ID, Public Key or Client Secret.

The same problem can appear as `Failed to register slash commands: the bot token is invalid...` (from `npm run dev` or `npm run deploy`), `Login failed: the bot token is invalid...` or `Gateway closed with code 4004. The bot token is invalid...`.

### Prefix commands need the "Message Content Intent"

Full message:

```text
Startup failed: Prefix commands need the "Message Content Intent". Enable it in the Developer Portal → Bot → Privileged Gateway Intents, or set PREFIX_ENABLED=false.
```

Prefix commands are on, but your application does not have the intent. Either:

- turn on **Message Content Intent** under **Bot** → **Privileged Gateway Intents** and save, or
- set `PREFIX_ENABLED=false` for a slash-only bot.

`npm run dev` has no up-front intent check, so there the problem only shows up when the bot connects: the log mentions disallowed intents, or shows the bot's own hint:

```text
Gateway closed with code 4014. Privileged intents are disabled. Enable "Message Content Intent" in the Developer Portal → Bot, or set PREFIX_ENABLED=false.
```

The fix is the same.

### `Startup failed: Could not reach the Discord API (...)`

The manager could not read your application from the Discord API. The brackets show an HTTP status when Discord answered with an error (for example during an outage), or a network error code when Discord could not be reached at all. This is a network or Discord problem, not a code problem. Check the server's internet connection, DNS, firewall or proxy, and look at [Discord's status page](https://discordstatus.com). Then start again.

### `TypeError: process.loadEnvFile is not a function`

Your Node.js is older than 20.12. Run `node -v`, then install Node.js 20.12 or newer (22 LTS recommended). npm may also have warned about this during install with `EBADENGINE`.

### `TOTAL_SHARDS must be "auto" or a positive integer, received "..."`

Set `TOTAL_SHARDS` to `auto` (lowercase) or to a whole number of 1 or more.

### `ACCENT_COLOR must be a hex color such as #5865F2, received "..."`

Use a hex color like `#5865F2` (the `#` is optional).

### `Duplicate command name "..." in ...` or `Alias "..." of "..." is already in use.`

Two command files use the same name, or an alias matches another command's name or alias. Names and aliases must be unique across all commands. The duplicate-name message shows the file path; the alias message names the command whose alias clashes.

### `Gateway closed with code 4011. Discord requires sharding.`

Your bot is in too many servers for a single connection (a login error that mentions sharding means the same). Start it with `npm start` (the sharding manager) instead of `npm run dev` or `node src/bot.js`.

### `Login failed (...): ... — retrying in 10s.`

A temporary error while logging in, such as a network glitch or a Discord outage. Under `npm start`, the shard exits after 10 seconds and the manager starts it again, so it usually fixes itself. Under `npm run dev` the process simply exits; start it again.

### `'cp' is not recognized as an internal or external command`

You are on Windows. Use `copy .env.example .env` (Command Prompt) or `Copy-Item .env.example .env` (PowerShell).

## Slash commands

### Slash commands do not appear

Go through these in order:

1. **Synced?** Look for `Registered N slash commands ...` in the log. With `DEPLOY_ON_START=false` you have to run `npm run deploy` yourself.
2. **Right scope?** If `DEV_GUILD_ID` is set, the commands exist **only** in that server.
3. **Invited with `applications.commands`?** If not, invite the bot again with both the `bot` and `applications.commands` scopes ([Installation](Installation#step-4-invite-the-bot-to-your-server)).
4. **In a server?** The commands are server-only; they do not show in DMs.
5. **Discord app cache:** restart Discord or press **Ctrl + R** (**Cmd + R** on macOS) to reload it.
6. **Hidden by permissions?** If a command uses `setDefaultMemberPermissions`, only members with that permission see it.

### Every slash command shows up twice

You registered the commands once in a test server (`DEV_GUILD_ID`) and once globally. Each sync only overwrites its own scope, so the test-server copies are still there. To remove them, register an empty list for that server, for example with a one-off script in the project folder:

```js
// clear-guild.js — run once with: node clear-guild.js <guildId>
'use strict';

const { REST, Routes } = require('discord.js');
const config = require('./src/config');

const rest = new REST().setToken(config.token);
rest
  .get(Routes.currentApplication())
  .then((app) => rest.put(Routes.applicationGuildCommands(app.id, process.argv[2]), { body: [] }))
  .then(() => console.log('Guild commands cleared.'));
```

Delete the script afterwards, and keep `DEV_GUILD_ID` empty in production.

### "This command is no longer available."

The slash command is still registered with Discord, but the code no longer has it (you renamed or deleted it, or set `slash: false`). Sync again with `npm run deploy` or by restarting with `DEPLOY_ON_START=true`.

### "The application did not respond" / "This interaction failed"

Discord waits about three seconds for the first answer to a slash command. If your own command does slow work, call `await ctx.deferReply()` first. Also check the terminal for an error from that command.

## Prefix commands

### The bot ignores `!commands`

Check these:

| Cause | Fix |
| --- | --- |
| `PREFIX_ENABLED=false` | Set it to `true` (and enable the intent). |
| You use a different prefix | Check `PREFIX`. Mention the bot alone (`@YourBot`) and it tells you its prefix. |
| The bot cannot see or write in the channel | Give it **View Channel** and **Send Messages** (**Send Messages in Threads** in threads). Without them it stays silent on purpose. |
| You are in a DM | Commands work in servers only. |
| The message comes from a bot or a webhook | These are always ignored. |
| The command has `prefix: false` | It is slash-only by design. |
| The prefix's letters have a different case | The prefix itself is case-sensitive (`bot.` is not `BOT.`). Command names are not. |

### A user or role name is not found

Prefix arguments accept mentions, IDs, or **exact** names. Names are matched against members the bot has in its cache, so for users, a mention or ID is the most reliable. Names with spaces need quotes: `!cmd "My Role"`.

### "Missing required argument" or "is not a valid ..."

The arguments do not match the command's options. The card shows the correct usage; `<...>` is required, `[...]` is optional, and arguments are read in that order.

## Other messages users see

| Message | Meaning |
| --- | --- |
| **🔒 Owner only** | The command has `ownerOnly: true`. Add the user's ID to `OWNER_IDS` if they should use it. |
| **🚫 Missing permissions** "You need ..." | The user lacks a permission the command requires. |
| **🚫 Missing permissions** "I need ..." | The bot lacks a permission. Give its role that permission in the server or channel. |
| **⏳ Slow down** | Cooldown. Wait until the time shown. Owners skip cooldowns. |
| "This menu belongs to someone else." | Only the user who ran `/help` can use its menu. Run `/help` yourself. |
| **❌ Something went wrong** | An unexpected error. The full error is in the terminal, starting with `Command "<name>" failed` (or `Component "<custom ID>" failed` for a button or menu). |

## Other issues

### The health check always returns 503

`503` means "starting": not all shards are ready yet. If it stays that way, look at the log for shard errors. Also note the health check only exists under `npm start`, not `npm run dev`.

### `/stats` says "Some shards are still starting"

The other shards have not finished connecting, so only the current shard's numbers are shown. Try again a little later.

### `Skipped <file>: a command must export "data" (SlashCommandBuilder) and "execute".`

A `.js` file inside `src/commands/` is not a command. Every file there is treated as one, so move helper files to `src/utils/`, or fix the exports. The same goes for `src/events/`: a file there without `name` or `execute` is reported as `Skipped event <file>: missing "name" or "execute".`

### Log lines have no colors

Colors are only used when output goes to a terminal and `NO_COLOR` is not set. Process managers and log files usually get plain text; that is expected.

## FAQ

**Can I make a slash-only bot?**
Yes. Set `PREFIX_ENABLED=false`. The bot then does not need the Message Content intent and does not read messages at all.

**Can a single command be slash-only or prefix-only?**
Yes. Add `prefix: false` or `slash: false` to that command. See [Writing Commands](Writing-Commands#slash-only-or-prefix-only-commands).

**How do I change the prefix?**
Set `PREFIX` in `.env`, for example `PREFIX=?`. Mentioning the bot always works too.

**Does the bot work in DMs?**
No. All commands are server-only, and the handlers ignore DMs.

**Do I have to run `npm run deploy` every time?**
No. With `DEPLOY_ON_START=true` (default), `npm start` syncs on every start, and `npm run dev` always syncs. Use `npm run deploy` when you turned `DEPLOY_ON_START` off.

**Do I need sharding for a small bot?**
No setup is needed: `TOTAL_SHARDS=auto` starts one shard for a small bot, and you can also use `npm run dev`, which does not shard at all.

**My bot is growing. What about the Message Content intent?**
Once a bot reaches 100 servers it must be verified by Discord, and privileged intents such as Message Content then need Discord's approval. If you do not get it, switch to slash commands with `PREFIX_ENABLED=false`; every command keeps working as a slash command.

**Is there a database?**
No. The template stores nothing permanently. Cooldowns are in memory and reset on restart. Add the database of your choice if your commands need one.

**Is it TypeScript?**
No, it is plain JavaScript (CommonJS) with JSDoc comments, so editors still show types and autocomplete.

**Can I use embeds?**
The helpers build Components V2 messages, which cannot contain `content` or `embeds`. You can still send a normal message with embeds if you do not use `ui.payload()`, but the template's style is Components V2.

**Why do some aliases look Turkish (`yardim`, `gecikme`, `afis`, `istatistik`)?**
They are extra aliases next to the English ones. Remove or change them in each command's `aliases` list if you do not want them. Prefix yes/no options also accept `evet`, `hayir` and `hayır`; those words are in the `TRUTHY` and `FALSY` lists in `src/structures/PrefixOptionResolver.js`.

**How do I find a user or server ID?**
In Discord, turn on **User Settings** → **Advanced** → **Developer Mode**. Then right-click a user or server and choose **Copy User ID** or **Copy Server ID**.

**Where do I report a bug?**
See [Contributing](Contributing#reporting-bugs).
