This page shows how to add your own commands. You write a slash command definition and one `execute(ctx)` function; the template turns it into a prefix command too, checks permissions and cooldowns, and handles errors.

![How a slash or prefix command flows through CommandContext and runCommand to a reply](images/command-flow.png)

## Where command files go

```text
src/commands/
├── general/        ← folder name = category in /help
│   ├── help.js
│   └── ping.js
└── info/
    ├── avatar.js
    ├── banner.js
    └── stats.js
```

- Every `.js` file under `src/commands/` is loaded automatically, including files in deeper folders.
- The **category** is the first folder under `src/commands/`. A file placed directly in `src/commands/` gets the category `general`.
- To add a category, just create a new folder. `/help` lists it automatically (with a 📁 icon unless you add one to `CATEGORY_EMOJIS` in `help.js`).
- A file that does not export `data` and `execute` is skipped with a warning, so keep helper files in `src/utils/`, not in `src/commands/`.
- Two commands with the same name, or an alias that is already used by another command or alias, stop the bot at startup with an error: `Duplicate command name "…" in <file>.` or `Alias "…" of "…" is already in use.`

After adding or changing a command, restart the bot. With `DEPLOY_ON_START=true` (the default) or `npm run dev`, slash commands are synced automatically; otherwise run `npm run deploy`.

## Your first command

`src/commands/fun/say.js`:

```js
'use strict';

const { InteractionContextType, PermissionFlagsBits, SlashCommandBuilder } = require('discord.js');
const ui = require('../../utils/ui');

/** @type {import('../../utils/loader').Command} */
module.exports = {
  data: new SlashCommandBuilder()
    .setName('say')
    .setDescription('Repeats your message.')
    .setContexts(InteractionContextType.Guild)
    .setDefaultMemberPermissions(PermissionFlagsBits.ManageMessages)
    .addStringOption((option) => option.setName('text').setDescription('What to say').setRequired(true)),

  aliases: ['echo'], // !say, !echo
  cooldown: 5, // seconds per user
  permissions: { user: [PermissionFlagsBits.ManageMessages] }, // also checked for prefix usage
  // prefix: false,   // slash only
  // slash: false,    // prefix only
  // ownerOnly: true, // OWNER_IDS only

  async execute(ctx) {
    // Same API for `/say text:hello` and `!say hello world`
    const text = ctx.options.getString('text', true);

    const container = ui.container().addTextDisplayComponents((t) => t.setContent(`### 💬 ${ctx.user.username} says\n${text}`));
    return ctx.reply(ui.payload([container]));
  },
};
```

Because `text` is the last option and a text option, `!say hello world` passes the whole `hello world`. `/say`, `!say` and `!echo` now all work, and `/help command:say` (or `!help say`) shows its usage.

> **Note:** `setDefaultMemberPermissions` only controls who sees the **slash** command in Discord. The `permissions.user` list is what the template checks itself, so it protects the **prefix** form too. Use both when a command needs a permission.

> **Note:** Keep `.setContexts(InteractionContextType.Guild)`. The interaction handler ignores anything that does not come from a server.

## Command properties

| Property | Type | Required | What it does |
| --- | --- | --- | --- |
| `data` | `SlashCommandBuilder` | **Yes** | The slash command definition: name, description, options. Prefix arguments are parsed from these same options. |
| `execute(ctx)` | async function | **Yes** | Runs the command for both slash and prefix. Receives a [`CommandContext`](#the-ctx-object). |
| `aliases` | `string[]` | No | Extra prefix names, for example `['av', 'pp']`. |
| `cooldown` | number | No | Per-user cooldown in seconds. Defaults to `3`. Use `0` for no cooldown. |
| `permissions` | `{ user?: bigint[], bot?: bigint[] }` | No | Required permissions (`PermissionFlagsBits`) for the user and for the bot, checked in the current channel. |
| `ownerOnly` | boolean | No | Only users in `OWNER_IDS` can run it. |
| `slash` | boolean | No | `false` disables the slash version (it is not registered with Discord). |
| `prefix` | boolean | No | `false` disables the prefix version. |
| `handleComponent(interaction, params)` | async function | No | Handles buttons and select menus whose custom ID starts with `<command name>:`. |
| `autocomplete(interaction)` | async function | No | Answers autocomplete for options created with `.setAutocomplete(true)`. |
| `category` | string | (set for you) | Filled in by the loader from the folder name. |

### What happens when a command runs

The shared runner (`src/utils/runCommand.js`) does these steps in order:

1. **Owner check:** if `ownerOnly` is set and the user is not an owner, reply "🔒 Owner only".
2. **User permissions:** missing ones are listed in a "🚫 Missing permissions" card.
3. **Bot permissions:** the same, for the bot.
4. **Parse options:** for prefix commands, turn the text into typed values (this is where usage errors appear).
5. **Cooldown:** owners skip it. The cooldown only starts once the arguments were valid.
6. **`execute(ctx)`**.

Any `UsageError` becomes an "Invalid usage" card; any other error is logged with the shard scope and the user gets a short error card. You do not need `try/catch` in normal commands.

## The `ctx` object

`ctx` is a `CommandContext` (`src/structures/CommandContext.js`). It looks the same whether the command came from a slash interaction or a message.

| Member | What it is |
| --- | --- |
| `ctx.options` | The same getters as `interaction.options`: `getString`, `getInteger`, `getNumber`, `getBoolean`, `getUser`, `getMember`, `getChannel`, `getRole`, `getMentionable`, `getAttachment`, `getSubcommand`, `getSubcommandGroup`. |
| `ctx.user` | The user who ran the command. |
| `ctx.member` | Their server member. |
| `ctx.guild` | The server. |
| `ctx.channel` | The channel. |
| `ctx.client` | The discord.js client (`ctx.client.commands`, `ctx.client.aliases` are available). |
| `ctx.command` | The command object that is running (its `data`, `aliases`, `category`...). |
| `ctx.prefix` | `/` for slash commands, the prefix for prefix commands, or `@BotName ` when the bot was mentioned. |
| `ctx.isInteraction()` | `true` for slash commands. Then `ctx.interaction` is the interaction; otherwise `ctx.message` is the message and `ctx.args` the raw arguments. |
| `ctx.memberPermissions` / `ctx.appPermissions` | The user's and the bot's permissions in this channel. |
| `ctx.createdTimestamp` | When the command was sent. |
| `ctx.reply(options)` | Sends the response. Further calls send follow-ups (slash) or more replies (prefix). After `deferReply()` it fills in the deferred reply. |
| `ctx.editReply(options)` | Edits the first response. |
| `ctx.deferReply({ ephemeral })` | For slow work: shows "thinking..." for slash commands and "typing..." for prefix commands. |

> **Note:** Discord expects an answer to a slash command within about three seconds. If your command calls slow APIs, start with `await ctx.deferReply()`, as `/stats` does.

`ctx.reply()` returns the sent message (or `null` if Discord did not return it), so you can keep it for later. To change your first answer, call `ctx.editReply()`: `/ping` times its first `ctx.reply()` and then updates the same message with `ctx.editReply()`.

## Building replies with `ui`

`src/utils/ui.js` has small helpers for Components V2 messages:

| Helper | What it does |
| --- | --- |
| `ui.container(color?)` | A new `ContainerBuilder` with the accent color (`ACCENT_COLOR` by default). |
| `ui.payload(components, { ephemeral })` | Wraps components into a message with the `IsComponentsV2` flag and no pings. `ephemeral` works for slash commands and is removed automatically for prefix replies. |
| `ui.divider(container, spacing?)` | Adds a thin separator line. |
| `ui.success(text, { title, ephemeral })` | A green notice. Title `✅ Done`, not ephemeral by default. |
| `ui.warning(text, { title, ephemeral })` | A yellow notice. Title `⚠️ Hold on`, ephemeral by default. |
| `ui.error(text, { title, ephemeral })` | A red notice. Title `❌ Something went wrong`, ephemeral by default. |
| `ui.timestamp(date, style?)` | Discord timestamp markdown, like `<t:1700000000:R>` ("in 5 minutes"). |
| `ui.duration(ms)` | Readable duration, like `3d 4h 12m 5s`. |
| `ui.megabytes(bytes)` | Bytes as MB with one decimal. |
| `ui.Colors` | `brand`, `success`, `warning`, `danger`. |

```js
return ctx.reply(ui.success('Your settings were saved.'));
return ctx.reply(ui.warning('Nothing to do here.', { title: '🤔 Hmm' }));
```

> **Note:** A Components V2 message cannot also have `content` or `embeds`. Put all text in text display components, as the built-in commands do.

## Wrong arguments: `UsageError`

Throw a `UsageError` when the input is not valid. The user sees your message plus the command's usage lines:

```js
const UsageError = require('../../structures/UsageError');

async execute(ctx) {
  const amount = ctx.options.getInteger('amount', true);
  if (amount > 100) throw new UsageError('You can delete at most 100 messages.');
  // ...
}
```

Simple limits can also go into the option itself (`setMinValue`, `setMaxValue`, `setMinLength`, `setMaxLength`, `addChoices`). The prefix parser checks those too and produces matching messages.

## Buttons and select menus

Give the component a custom ID in the form `<command>:<action>:<params...>` and export `handleComponent` from the same file. The interaction handler splits the ID on `:`, finds the command by the first part, and calls `handleComponent(interaction, ['<action>', ...params])`.

```js
'use strict';

const { ButtonBuilder, ButtonStyle, InteractionContextType, SlashCommandBuilder } = require('discord.js');
const ui = require('../../utils/ui');

function view(ownerId, count) {
  const container = ui.container().addSectionComponents((section) =>
    section
      .addTextDisplayComponents((text) => text.setContent(`### Clicked ${count} times`))
      .setButtonAccessory(
        new ButtonBuilder().setCustomId(`counter:add:${ownerId}:${count}`).setLabel('+1').setStyle(ButtonStyle.Primary),
      ),
  );
  return ui.payload([container]);
}

/** @type {import('../../utils/loader').Command} */
module.exports = {
  data: new SlashCommandBuilder()
    .setName('counter')
    .setDescription('A button you can click.')
    .setContexts(InteractionContextType.Guild),

  async execute(ctx) {
    return ctx.reply(view(ctx.user.id, 0));
  },

  async handleComponent(interaction, [action, ownerId, count]) {
    if (action !== 'add') return;
    if (interaction.user.id !== ownerId) {
      return interaction.reply(ui.warning('This button belongs to someone else.'));
    }
    return interaction.update(view(ownerId, Number(count) + 1));
  },
};
```

The same pattern powers the built-in commands: `/help` uses `help:category:<userId>` for its select menu (only the user who opened it can use it), and `/ping` uses `ping:refresh` for its button. If `handleComponent` throws, the error is logged and the user gets an error card.

> **Note:** `handleComponent` receives the raw discord.js interaction, not `ctx`. Use `interaction.update()`, `interaction.reply()`, `interaction.deferUpdate()` and so on.

## Autocomplete

Turn it on for an option with `.setAutocomplete(true)` and export `autocomplete`. This is the one from `/help`:

```js
async autocomplete(interaction) {
  const focused = interaction.options.getFocused().toLowerCase();
  const choices = interaction.client.commands
    .filter((command) => command.data.name.includes(focused))
    .first(25)
    .map((command) => ({ name: `${command.data.name} — ${command.data.description}`.slice(0, 100), value: command.data.name }));
  return interaction.respond(choices);
},
```

Discord allows at most 25 suggestions, and each name at most 100 characters. Autocomplete only exists for slash commands; with the prefix, users simply type the value.

## Subcommands

Subcommands work for both forms. With the prefix, the subcommand name is the first argument:

```js
data: new SlashCommandBuilder()
  .setName('role')
  .setDescription('Role tools.')
  .setContexts(InteractionContextType.Guild)
  .addSubcommand((sub) =>
    sub
      .setName('info')
      .setDescription('Shows information about a role.')
      .addRoleOption((option) => option.setName('role').setDescription('The role').setRequired(true)),
  ),

async execute(ctx) {
  if (ctx.options.getSubcommand() === 'info') {
    const role = ctx.options.getRole('role', true);
    // ...
  }
},
```

Now `/role info role:@Mods`, `!role info @Mods` and `!role info Mods` all work. If the user leaves out the subcommand, they are told which subcommands exist, and the usage lists one line per subcommand (`!role info <role>`). Subcommand groups work the same way: `!cmd <group> <subcommand> ...`.

## Owner-only and permission-checked commands

```js
const { PermissionFlagsBits } = require('discord.js');

module.exports = {
  // data, execute ...
  ownerOnly: true, // only OWNER_IDS
  permissions: {
    user: [PermissionFlagsBits.ManageGuild], // the user needs Manage Server
    bot: [PermissionFlagsBits.ManageRoles], // the bot needs Manage Roles
  },
};
```

`/help <command>` shows the required user permissions and "Owner only: yes" automatically.

## Slash-only or prefix-only commands

```js
prefix: false, // only /command (the prefix and its aliases are ignored)
slash: false, // only !command (not registered with Discord)
```

A command with `slash: false` still needs `data`, because the prefix arguments are parsed from it.

## Logging

Use the shared logger instead of `console.log`, so every line has a time, a level and the shard it came from:

```js
const logger = require('../../utils/logger');

logger.info('Something happened');
logger.success('Saved');
logger.warn('Careful');
logger.error('Failed:', error);
logger.debug('Details');
```

## Adding an event listener

Event files live in `src/events/` and are loaded automatically. Each exports `{ name, once?, execute(...args) }`:

```js
'use strict';

const { Events } = require('discord.js');
const logger = require('../utils/logger');

module.exports = {
  name: Events.GuildCreate,
  /** @param {import('discord.js').Guild} guild */
  async execute(guild) {
    logger.info(`Joined ${guild.name} (${guild.id}).`);
  },
};
```

`once: true` runs the listener only the first time the event fires (like `clientReady.js`). Errors thrown in a listener are caught and logged. A file without `name` or `execute` is skipped with a warning.

> **Note:** The bot only connects with the `Guilds` intent (plus `GuildMessages` and `MessageContent` when prefix commands are on). Events that need other intents, such as member joins, also need that intent added in `src/bot.js` and, for privileged ones, turned on in the Developer Portal.

## Checklist for a new command

- [ ] File is in `src/commands/<category>/` and exports `data` and `execute`.
- [ ] The name is unique and does not clash with any alias.
- [ ] `.setContexts(InteractionContextType.Guild)` is set.
- [ ] Slow work starts with `await ctx.deferReply()`.
- [ ] Invalid input throws a `UsageError`.
- [ ] Slash commands are synced (restart with `DEPLOY_ON_START=true`, or run `npm run deploy`).
- [ ] `npm run lint` passes.
