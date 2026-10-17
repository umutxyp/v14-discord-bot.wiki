The template ships with five commands in two categories. Each one works as a slash command and as a prefix command, and each is a normal command file you can read, change or delete.

![The five built-in commands with their aliases and cooldowns](images/commands-overview.png)

## How to run a command

| Way | Example | Notes |
| --- | --- | --- |
| **Slash** | `/avatar user:@Umut` | Discord shows the options and checks their types for you. |
| **Prefix** | `!avatar @Umut` | Default prefix `!`, changed with `PREFIX`. Command names are not case-sensitive. |
| **Mention** | `@YourBot avatar @Umut` | Always works when prefix commands are on, whatever the prefix is. |
| **Alias** | `!av @Umut` | Every alias works with the prefix and with a mention. Slash commands use only the main name. |

> **Note:** All commands work **in servers only**. Slash commands are registered for servers, and the bot ignores interactions and prefix messages that come from DMs. Prefix messages from other bots and webhooks are ignored too.

In usage lines, `<name>` means **required** and `[name]` means **optional**. These lines are generated from each command's slash options, so they are always up to date.

## Summary

| Command | Prefix forms | Category | Cooldown | Options |
| --- | --- | --- | --- | --- |
| [`/help`](#help) | `!help` `!h` `!commands` `!yardim` | General | 3 s | `[command]` |
| [`/ping`](#ping) | `!ping` `!latency` `!gecikme` | General | 5 s | none |
| [`/avatar`](#avatar) | `!avatar` `!av` `!pp` `!pfp` | Info | 3 s | `[user]` |
| [`/banner`](#banner) | `!banner` `!bnr` `!afis` | Info | 5 s | `[user]` |
| [`/stats`](#stats) | `!stats` `!botinfo` `!info` `!istatistik` | Info | 10 s | none |

None of the built-in commands are owner-only, and none of them need special permissions from the user. For prefix commands, the bot needs **View Channel** and **Send Messages** (or **Send Messages in Threads** inside a thread) in that channel; otherwise it stays silent.

## help

Lists every command, or shows details about one.

| | |
| --- | --- |
| **Usage** | `/help [command]` · `!help [command]` |
| **Aliases** | `h`, `commands`, `yardim` |
| **Option** | `command` (text, up to 32 characters, with autocomplete): the command to describe |
| **Cooldown** | 3 seconds |
| **File** | `src/commands/general/help.js` |

**Without an option** it shows an overview card:

- the bot's avatar as a thumbnail, how to run commands, and how many commands and categories there are;
- the commands of **one category** at a time, each with its slash form, its prefix forms and its description;
- a **Choose a category** select menu to switch category. Only the person who ran the command can use it; anyone else is told "This menu belongs to someone else. Run `/help` to get your own."

**With an option** it shows a details card: description, category, aliases, cooldown, required permissions (if any), whether it is owner-only, and the usage lines for both the slash and the prefix form.

Examples:

```text
/help
/help command:avatar
!help ping
!h av          (aliases work too)
```

While typing `/help command:`, Discord suggests matching command names (up to 25). If the name does not exist, the reply is "There is no command called `…`." together with the usage.

## ping

Shows the bot's latency.

| | |
| --- | --- |
| **Usage** | `/ping` · `!ping` |
| **Aliases** | `latency`, `gecikme` |
| **Cooldown** | 5 seconds |
| **File** | `src/commands/general/ping.js` |

The bot first answers "🏓 Pinging...", measures how long that took, then edits the same message into **🏓 Pong!** with:

| Line | Meaning |
| --- | --- |
| **WebSocket heartbeat** | The gateway ping of the bot's connection (`n/a` right after startup). |
| **API round-trip** | How long sending the first reply took. |
| **Shard** | Which shard serves this server, and how many shards there are. |

The card's color shows the result at a glance: **green** under 150 ms, **yellow** under 400 ms, **red** above (it uses the higher of the two numbers). The **🔄 Refresh** button measures again and updates the card.

## avatar

Shows a user's global and server avatar.

| | |
| --- | --- |
| **Usage** | `/avatar [user]` · `!avatar [user]` |
| **Aliases** | `av`, `pp`, `pfp` |
| **Option** | `user` (user): whose avatar to show. Defaults to you. |
| **Cooldown** | 3 seconds |
| **File** | `src/commands/info/avatar.js` |

The card shows the user's name, mention and ID, and a gallery with the **global avatar** and, if the member has one in this server, the **server avatar** (both at 4096 px). Below each, link buttons open the image as **PNG**, **JPG** or **WEBP**, plus **GIF** for animated avatars. If the user has no custom avatar, there is a single **Open** button for the default one.

Examples:

```text
/avatar
/avatar user:@Umut
!av @Umut
!pp 123456789012345678      (a user ID works)
!avatar umut                (an exact username or display name of a cached member works)
```

## banner

Shows a user's profile and server banner.

| | |
| --- | --- |
| **Usage** | `/banner [user]` · `!banner [user]` |
| **Aliases** | `bnr`, `afis` |
| **Option** | `user` (user): whose banner to show. Defaults to you. |
| **Cooldown** | 5 seconds |
| **File** | `src/commands/info/banner.js` |

Discord only includes banners when a user is fetched directly, so the command fetches the user and the server member fresh from the API. It shows the **profile banner** and the **server banner** (whichever exist) with buttons to open them. If the user has neither, it says "This user has no banner." and, if they have one, shows their **profile accent color** as a hex code (the card's side stripe uses that color).

## stats

Shows bot statistics across all shards.

| | |
| --- | --- |
| **Usage** | `/stats` · `!stats` |
| **Aliases** | `botinfo`, `info`, `istatistik` |
| **Cooldown** | 10 seconds |
| **File** | `src/commands/info/stats.js` |

Collecting data from every shard can take a moment, so the command first shows "thinking..." (slash) or "typing..." (prefix). The card then shows:

| Section | Content |
| --- | --- |
| **Header** | Total **servers**, **members** and number of **shards**, with the bot's avatar. |
| **Details** | **Uptime** (and since when), **average ping** across shards, total **memory (RSS)** of all shard processes, number of **commands**, and the **Node.js and discord.js versions**. |
| **Shards** | One line per shard process: 🟢 ready or 🟡 not ready, shard ID, servers, ping and memory. At most 15 lines, then "…and N more shard processes". |
| **Invite me** | A button with an invite link (scopes `bot` and `applications.commands`; permissions View Channels, Send Messages, Send Messages in Threads, Read Message History). |

The numbers come from all shards through `broadcastEval`. If other shards are still starting, the card shows only the current shard and says "Some shards are still starting, showing this shard only."

## Writing prefix arguments

Prefix commands read their arguments from the same options as the slash command. Arguments are separated by spaces and read **in the order the options are defined**.

| Option type | What you can type | Example |
| --- | --- | --- |
| **Text** | Any word. Use `"double quotes"` for text with spaces. If a text option is the **last** option of the command, it takes the rest of the message. Min/max length limits are checked. | `"hello world"` |
| **Whole number** | Digits, optionally negative. Min/max limits are checked. | `42` |
| **Number** | A number; a comma works as the decimal mark. | `2.5` or `2,5` |
| **Yes/no** | `true` `yes` `y` `on` `1` `evet` / `false` `no` `n` `off` `0` `hayir` `hayır` | `yes` |
| **User** | A mention, a user ID, or an exact username or display name of a cached member (not case-sensitive). | `@Umut`, `umut` |
| **Channel** | A channel mention, an ID, or the channel name (with or without `#`). Channel type limits are checked. | `#general` |
| **Role** | A role mention, an ID, or the role name (with or without `@`). | `@Moderators` |
| **User or role** | A role is tried first, then a user. | `@Moderators` |
| **Attachment** | Attach the file to the message. | (upload a file) |
| **Choices** | The choice's name or value (not case-sensitive). | `gif` |
| **Subcommand** | Its name, as the first argument (then the group's subcommand, if there are groups). | `!role info @Mods` |

If something is missing or wrong, the user gets an **Invalid usage** card with the reason and the correct usage, for example:

```text
❔ Invalid usage
`abc` is not a valid user for **user**.

Usage
`!avatar [user]`
```

## Messages users may see

These cards come from the shared command runner, so they look the same for every command, including yours.

| Card | When it appears |
| --- | --- |
| **🔒 Owner only** | A command with `ownerOnly: true` was used by someone not in `OWNER_IDS`. |
| **🚫 Missing permissions** (You need …) | The user lacks a permission listed in the command's `permissions.user`. |
| **🚫 Missing permissions** (I need …) | The bot lacks a permission listed in the command's `permissions.bot`. |
| **⏳ Slow down** | The user is on cooldown. The card shows when they can use the command again. |
| **❔ Invalid usage** | Wrong or missing arguments, with the usage lines. |
| **❌ Something went wrong** | The command threw an unexpected error. The details are logged for you; the user only sees a short apology. |
| "This command is no longer available." | A slash command is still registered with Discord but no longer exists in the code. Run `npm run deploy`. |
| **👋 Hi there!** | Someone only mentioned the bot. It replies with its prefix and suggests `/help`. |

For slash commands, the error and warning cards are **ephemeral** (only the user who ran the command sees them). The exception is a command that has already deferred its reply, like `/stats`: the card then fills in that reply and everyone sees it. For prefix commands they are normal replies, because messages cannot be ephemeral.

Want to add your own command? Continue with [Writing Commands](Writing-Commands).
