This page explains how the pieces of the template fit together, so you know where to look when you change something. It is plain JavaScript (CommonJS, `'use strict'`), with JSDoc type hints for editor autocomplete.

## Project structure

```text
v14-discord-bot/
├── .env.example                 # Documented list of settings (copy to .env)
├── .gitignore                   # Keeps .env, node_modules/ and logs out of Git
├── package.json                 # Scripts, engines (Node >= 20.12), dependencies
├── package-lock.json            # Exact dependency versions (npm ci)
├── eslint.config.js             # ESLint flat config
├── .prettierrc.json             # Prettier style
├── .prettierignore              # Files Prettier skips
├── README.md
├── SECURITY.md                  # How to report a vulnerability
├── .github/CODEOWNERS           # Every change is reviewed by the maintainer
└── src/
    ├── index.js                 # ShardingManager entry point (npm start)
    ├── bot.js                   # Code that runs in each shard process
    ├── deploy.js                # Slash command sync (npm run deploy)
    ├── config.js                # Reads and validates .env
    ├── commands/
    │   ├── general/             # Folder name = category shown in /help
    │   │   ├── help.js
    │   │   └── ping.js
    │   └── info/
    │       ├── avatar.js
    │       ├── banner.js
    │       └── stats.js
    ├── events/                  # Loaded automatically: { name, once?, execute }
    │   ├── clientReady.js       # "Logged in as ..." log line
    │   ├── interactionCreate.js # Slash commands, autocomplete, buttons, select menus
    │   ├── messageCreate.js     # Prefix and mention commands
    │   └── shardDisconnect.js   # Clear messages for unrecoverable gateway errors
    ├── structures/
    │   ├── CommandContext.js        # One API for interactions and messages
    │   ├── PrefixOptionResolver.js  # Turns "!cmd args" into typed slash-style options
    │   └── UsageError.js            # Error type for wrong arguments
    └── utils/
        ├── fatal.js             # Stops everything on unrecoverable errors
        ├── loader.js            # Loads commands and events
        ├── logger.js            # Small colored logger with a scope per process
        ├── permissions.js       # Readable names of missing permissions
        ├── runCommand.js        # Owner/permission/cooldown checks and error handling
        ├── ui.js                # Components V2 helpers
        └── usage.js             # Builds usage lines from slash options
```

## Processes: manager and shards

![What npm start does: six startup checks, then shard processes under a ShardingManager](images/startup-flow.png)

`npm start` runs `src/index.js`, the **manager**. It never connects to the Discord gateway itself. In order, it:

1. Loads and validates the settings (`src/config.js`).
2. Stops if `DISCORD_TOKEN` is empty.
3. Calls the Discord API once to read the application. A `401` means the token is wrong; any other failure means the API could not be reached. Either way the manager exits with a clear message.
4. If prefix commands are enabled, checks that the application has the Message Content intent (full or limited). If not, it exits and tells you how to fix it.
5. If `DEPLOY_ON_START` is on, registers the slash commands (see [Slash command sync](#slash-command-sync)).
6. If `PORT` is set, starts the health-check server.
7. Spawns the shards with `TOTAL_SHARDS` (`auto` by default) and does not wait on slow shards; each shard logs when it is ready.

Each **shard** is a separate Node.js process running `src/bot.js`. It creates the discord.js client, loads the commands and events, and logs in. The manager watches every shard:

| Event | What the manager does |
| --- | --- |
| A shard becomes ready | Logs `Shard N is ready.` |
| A shard reconnects | Logs a warning. |
| A shard process dies | Logs it and **starts it again** (`respawn: true`). |
| A shard reports a **fatal** error | Stops **every** shard and exits with code 1. |
| `SIGINT` / `SIGTERM` (Ctrl + C, `kill`, a platform stopping the app) | Stops every shard and exits with code 0. |

### Fatal errors versus temporary errors

Some problems will never fix themselves, and restarting would only hammer the Discord API. A shard reports these to the manager through `src/utils/fatal.js`, and the whole bot stops:

- the token is invalid at login;
- the gateway closes with **Authentication failed**, **Disallowed intents**, **Invalid intents** or **Sharding required** (handled in `events/shardDisconnect.js`, each with a hint on how to fix it).

Temporary problems, such as a network error or a Discord outage during login, are logged as `retrying in 10s`; the shard exits after 10 seconds and the manager starts it again. Any other permanent gateway disconnect is only logged as a warning (`Shard N disconnected permanently (code X).`).

### `npm run dev`

`npm run dev` runs `src/deploy.js` and then `src/bot.js` directly, as a single process with no manager. That means: no sharding, no automatic restart, no health-check server, and no up-front Message Content intent check (a disabled intent shows up as a gateway error instead). The token is still checked first: `deploy.js` fails with a bad or missing token, and then `bot.js` is not started. It is ideal for local development and fine for small bots.

## The client (`src/bot.js`)

| Setting | Value | Why |
| --- | --- | --- |
| Intents | `Guilds`, plus `GuildMessages` and `MessageContent` when prefix commands are enabled | Only what the bot uses. |
| Partials | `Channel` | |
| Allowed mentions | none, and replies do not ping | Command output never pings people by accident. |
| Presence | online, custom status from `BOT_STATUS` | |
| Cache | default limits, but 100 messages per channel and no reaction cache | Keeps memory predictable on large bots. |
| Sweepers | default, plus cached messages older than 30 minutes removed every hour | |

The client also gets `client.commands`, `client.aliases` and `client.cooldowns` (all discord.js `Collection`s), and logs unhandled promise rejections and uncaught exceptions instead of crashing.

## Loading commands and events (`src/utils/loader.js`)

- **Commands:** every `.js` file under `src/commands/` (recursively) that exports `data` (with `toJSON()`) and `execute`; other files are skipped with a warning. The category is the first folder name (`general` for a file placed directly in `src/commands/`). Duplicate names and aliases throw an error at startup. The loader logs `Loaded N commands (M aliases).`
- **Events:** every `.js` file under `src/events/` that exports `name` and `execute`. Each listener is wrapped so an error is logged instead of crashing the shard. The loader logs `Registered N event listeners.`

## The life of a command

1. **Input**
   - A slash command arrives in `events/interactionCreate.js`. Interactions from outside a server are ignored. If the command is unknown (or has `slash: false`), the user sees "This command is no longer available."
   - A message arrives in `events/messageCreate.js`. It is ignored if prefix commands are off, or if it comes from a bot, a webhook or a DM. It must start with the prefix or a mention of the bot. The bot also checks that it may view and send messages in that channel. The first word is looked up as a command name, then as an alias.
2. **Context:** both paths create a `CommandContext` (`structures/CommandContext.js`), which gives the command one API (`ctx.options`, `ctx.user`, `ctx.reply()`...).
3. **Runner:** `utils/runCommand.js` checks owner-only, user permissions, bot permissions, parses prefix arguments, applies the cooldown and calls `execute(ctx)`.
4. **Arguments:** for prefix commands, `structures/PrefixOptionResolver.js` splits the text (keeping `"quoted text"` together) and converts each piece using the slash option definitions, then offers the same getters as `interaction.options`.
5. **Errors:** a `UsageError` produces an "Invalid usage" card with lines built by `utils/usage.js`. Any other error is logged with the command name, whether it was slash or prefix, and the shard, and the user gets a short error card.
6. **Components:** buttons and select menus arrive in `interactionCreate.js` too. Their custom ID (`<command>:<action>:<params>`) routes them to that command's `handleComponent()`.

A diagram of this flow is on [Writing Commands](Writing-Commands).

## Cooldowns

Cooldowns are kept in memory per shard process, keyed by command and user (`<command>:<userId>`). Each entry removes itself when it expires. Because they are in memory, they reset when the bot restarts. Owners (`OWNER_IDS`) never get a cooldown.

## Slash command sync

`src/deploy.js` exports `deployCommands()`, used by `npm start` (when `DEPLOY_ON_START=true`), and runs on its own for `npm run deploy` and `npm run dev`. It:

1. Loads every command and leaves out the ones with `slash: false`.
2. **Overwrites** the registered command list with this set, either in the server from `DEV_GUILD_ID` or globally.
3. Logs `Registered N slash commands globally.` or `... in guild <id>.`

Because it overwrites, a command you delete from the code also disappears from Discord on the next sync.

## Logging (`src/utils/logger.js`)

Every line looks like this:

```text
12:00:03 OK    [Shard 0] Logged in as YourBot#1234 — 1 guilds on shard(s) 0 of 1.
```

| Part | Meaning |
| --- | --- |
| Time | `HH:MM:SS` in UTC. |
| Level | `DEBUG`, `INFO`, `OK`, `WARN` or `ERROR`. Warnings and errors go to standard error, the rest to standard output. |
| Scope | `[Manager]` for `src/index.js`, `[Deploy]` for the sync, `[Shard N]` inside shard processes, `[Bot]` when `bot.js` runs without the manager (`npm run dev`). |

Colors are used only in a terminal, and never when `NO_COLOR` is set.

## Related pages

- [Configuration](Configuration): every setting used above
- [Writing Commands](Writing-Commands): building on this structure
- [Deployment](Deployment): running the manager in production
