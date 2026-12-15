# TicketFlow Engine

[![CI](https://github.com/Pufulete11/ticketflow-engine/actions/workflows/ci.yml/badge.svg)](https://github.com/Pufulete11/ticketflow-engine/actions/workflows/ci.yml)
[![Node.js 18.17+](https://img.shields.io/badge/node-%3E%3D18.17.0-339933.svg)](https://nodejs.org/)
[![discord.js v14](https://img.shields.io/badge/discord.js-v14-5865F2.svg)](https://discord.js.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

**TicketFlow Engine** is a modern, modular, self-hosted Discord support & ticket bot built with **Node.js** and **discord.js v14**. Configured entirely through a single `config.yml` file, it includes interactive modals, automatic user language detection, temporary role access grants, anti-spam rate limiting, and standalone dark-mode HTML/Markdown transcripts—with zero paywalls.

---

## Key Features

- **100% YAML-Configurable (`config.yml`):** Customize ticket categories, Discord category channels, staff permissions, embed branding, cooldowns, and panel styles (`select` dropdown or `buttons`) in one place.
- **Interactive Modals & Ticket Controls:** Users submit a structured **Subject + Description** modal before opening a private channel (`ticket-0001-username`), complete with in-ticket **Claim**, **Close (with Reason)**, and **Save Transcript** buttons.
- **Bilingual Greeting & Auto Language Detection:** Greets users with instant language switcher buttons (`English` / `Română`) and automatically detects their language from their first message without repetitive prompts.
- **Temporary Role Access (`tempRoleId`):** Optionally grants a temporary role (e.g., `Customer` or `Client` preview access) when a user opens a specific ticket category and automatically revokes it on expiration or ticket closure.
- **Anti-Spam & Staff/Founder Exemptions:** Protects tickets from message flooding and duplicate ticket spam while automatically exempting staff and founder roles.
- **Standalone Dark-Mode HTML & Markdown Transcripts:** Exports self-contained Discord-styled `.html` and `.md` archives to your staff log channel and user DMs whenever a ticket closes.
- **Crash-Safe Atomic Persistence:** Stores ticket counters, open ticket metadata, and active temporary role timers in atomic JSON snapshots (`data/state.json`).

---

## Quick Start

### 1. Prerequisites
- **Node.js 18.17+** (Node 20 LTS or 22 LTS recommended)
- A Discord Bot Token & Application Client ID from the [Discord Developer Portal](https://discord.com/developers/applications)
  - Enable **Server Members Intent** and **Message Content Intent** under **Bot → Privileged Gateway Intents**.

### 2. Installation
```bash
git clone https://github.com/Pufulete11/ticketflow-engine.git
cd ticketflow-engine
npm install
```

*(On Windows, you can also double-click `scripts\setup.bat` and `scripts\start.bat`.)*

### 3. Configure Environment & `config.yml`
1. Copy `.env.example` to `.env` and fill in your credentials:
   ```env
   DISCORD_TOKEN=your_bot_token_here
   CLIENT_ID=your_application_client_id_here
   GUILD_ID=optional_test_server_id
   AUTO_SYNC_COMMANDS=true
   ```
2. Open `config.yml` and set your `staffRoleIds`, `transcriptLogChannelId`, and support categories.

### 4. Start the Bot
```bash
npm start
```

Run `/ticket panel` in any channel on your Discord server to post the interactive ticket widget.

---

## Slash Commands

| Command | Access | Description |
| :--- | :--- | :--- |
| `/ticket panel [channel]` | Admin / Staff | Post the interactive ticket creation panel in a channel. |
| `/ticket claim` | Staff | Claim the active ticket and update the ticket header embed. |
| `/ticket close [reason]` | Creator / Staff | Close the ticket, archive HTML/Markdown transcripts, and remove the channel. |
| `/ticket add <user>` | Staff | Grant a user view & send permissions in the current ticket. |
| `/ticket remove <user>` | Staff | Revoke a user's access to the current ticket. |
| `/ticket rename <name>` | Staff | Rename the current ticket channel. |
| `/ticket stats` | Everyone | View total created, currently open, claimed, and closed ticket metrics. |

---

## Project Structure

```text
ticketflow-engine/
├── .github/workflows/ci.yml   # Automated syntax & unit test workflow
├── locales/
│   ├── en.json                # English localization strings
│   └── ro.json                # Romanian localization strings
├── scripts/
│   ├── setup.bat              # One-click Windows setup helper
│   └── start.bat              # One-click Windows start helper
├── src/
│   ├── commands/ticket.js     # Slash command definitions & subcommand handlers
│   ├── config/loader.js       # YAML config loader, validator & locale interpolator
│   ├── core/
│   │   ├── cooldown.js        # Anti-spam rate limiter & staff/founder exemptions
│   │   ├── language.js        # Heuristic message language detector
│   │   ├── roles.js           # Persistent temporary role grant & expiry manager
│   │   ├── store.js           # Atomic JSON state persistence
│   │   └── transcript.js      # Dark-mode HTML & Markdown transcript generator
│   ├── handlers/interactions.js # Select menus, buttons, modals & ticket lifecycle
│   ├── deploy-commands.js     # Standalone slash-command registration script
│   └── index.js               # Bot entrypoint & message event pipeline
├── tests/                     # Built-in `node:test` unit test suite
├── config.example.yml         # Documented configuration template
├── config.yml                 # Default active configuration
└── package.json
```

---

## Running Tests

`ticketflow-engine` uses Node's built-in test runner with zero extra test dependencies:

```bash
npm test
```

---

## License

Released under the [MIT License](LICENSE).
