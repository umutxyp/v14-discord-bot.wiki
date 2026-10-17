Contributions are welcome: bug fixes, clearer error messages, better docs, or improvements to the command system. This page explains how to set up the project for development, the code style it uses, and how to report bugs and security issues.

## Ways to help

- Report a bug you found while using the template.
- Suggest an improvement in an issue before writing a large change, so it can be discussed first.
- Fix a bug or a typo and open a pull request.
- Improve this wiki: point out anything that is unclear or out of date in an issue.

## Development setup

1. **Fork** the repository on GitHub, then clone your fork:

   ```bash
   git clone https://github.com/<your-username>/v14-discord-bot.git
   cd v14-discord-bot
   npm install
   cp .env.example .env
   ```

2. Create a **separate test bot** in the Developer Portal and a private test server. Put the token in `.env` and set `DEV_GUILD_ID` to the test server's ID, so slash command changes show up instantly.
3. Create a branch for your change:

   ```bash
   git checkout -b fix/short-description
   ```

4. Run the bot while you work:

   ```bash
   npm run dev
   ```

   Before you finish, also test with `npm start`, because that path adds the sharding manager, the startup checks and the health check.

## Scripts

| Script | What it does |
| --- | --- |
| `npm start` | Runs the sharding manager (`src/index.js`). |
| `npm run dev` | Syncs slash commands, then runs one bot process without sharding. |
| `npm run deploy` | Syncs slash commands only. |
| `npm run lint` | Checks the code with ESLint. |
| `npm run format` | Formats every file with Prettier (writes the changes). |

There is no automated test suite. Please test your change by hand in Discord, with both the slash and the prefix form of any command you touched.

## Code style

The repository's own configuration defines the style. Run both tools before you open a pull request:

```bash
npm run format
npm run lint
```

**Prettier** (`.prettierrc.json`):

| Rule | Value |
| --- | --- |
| Quotes | single (`'text'`) |
| Line width | 130 characters |
| Trailing commas | everywhere they are allowed |

`node_modules/` and `package-lock.json` are not formatted (`.prettierignore`).

**ESLint** (`eslint.config.js`, flat config with `@eslint/js` recommended rules):

| Rule | Meaning |
| --- | --- |
| `strict: global` | Every file starts with `'use strict';`. |
| `no-unused-vars` | No unused variables. Unused function arguments are allowed if their name starts with `_`. |
| `prefer-const` | Use `const` when a variable is never reassigned. |
| `eqeqeq: always` | Use `===` and `!==`, never `==` or `!=`. |

Code is **CommonJS** (`require` / `module.exports`) for Node.js, ECMAScript 2023.

**Conventions used across the code:**

- Keep the only runtime dependency `discord.js`. Add a new dependency only when it is really needed, and explain why in the pull request.
- Add JSDoc comments for exported functions and command files (`/** @type {import('../../utils/loader').Command} */`), as the existing files do.
- Use `ctx` and the `ui` helpers in commands, so they keep working for both slash and prefix.
- Throw `UsageError` for invalid input instead of replying with an error by hand.
- Log through `src/utils/logger.js`, not `console.log`.
- Write messages for users in plain, friendly English, and make startup errors say how to fix the problem.
- Put new settings in `src/config.js` **and** document them in `.env.example`, in the README and on the wiki's [Configuration](Configuration) page.

## Pull requests

1. Keep each pull request focused on one change.
2. Make sure `npm run lint` passes and the code is formatted.
3. Describe **what** you changed and **why**, and how you tested it (slash, prefix, `npm run dev`, `npm start`).
4. If you changed behavior or settings, update `README.md` and `.env.example`.
5. Never include a token, a `.env` file or personal IDs in commits or screenshots.

Every pull request is reviewed by the maintainer (`.github/CODEOWNERS` assigns the whole repository to [@umutxyp](https://github.com/umutxyp)).

## Reporting bugs

Open an issue in the [repository](https://github.com/umutxyp/v14-discord-bot/issues) and include:

| Include | How to get it |
| --- | --- |
| Node.js version | `node -v` |
| discord.js version | `npm ls discord.js` |
| How you started the bot | `npm start`, `npm run dev` or `npm run deploy` |
| Your settings | The relevant `.env` lines **without the token** |
| What you did | The exact command or steps, for example `!avatar @user` |
| What happened | The full log lines from the terminal (they do not contain your token) |
| What you expected | One or two sentences |

Please check [Troubleshooting](Troubleshooting) first; many startup errors are explained there.

## Reporting security issues

Do **not** open a public issue for a security problem. Report it privately through GitHub instead: **[Report a vulnerability](https://github.com/umutxyp/v14-discord-bot/security/advisories/new)** (the repository's **Security** tab). This is the process described in `SECURITY.md`.

- Include what you found, how to reproduce it, and what an attacker could do with it.
- You will get an answer as soon as possible. The fix is published together with a security advisory that credits you, unless you prefer otherwise.
- Security fixes are made on the latest version in the `main` branch, so please update to it before reporting.

If you leaked **your own** bot token, that is not a bug in the template: reset the token in the Developer Portal right away.

## License

By contributing, you agree that your contributions are released under the same **MIT License** as the project.
