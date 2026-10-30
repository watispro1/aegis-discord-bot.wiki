# Commands

Aegis has **49 slash commands** (119 subcommands), grouped by category below. This page is generated from the command definitions in `src/commands/`. The full reference, with every option, choice, limit and copyable examples, is on the website: **https://aegisdeno.fly.dev/commands**.

Each command links to its entry on the site. "Members need" is the Discord permission Aegis checks before running it; "Aegis needs" is what the bot itself must have in that channel.

- [General](#general)
- [Moderation](#moderation)
- [Config](#config)
- [Logging](#logging)
- [Automod](#automod)
- [Welcome](#welcome)
- [Community](#community)
- [Automation](#automation)
- [Tickets](#tickets)
- [Verification](#verification)
- [Auto-Responder](#auto-responder)
- [Role Panels](#role-panels)
- [Developer](#developer)

## General

Status, help, and bot information.

| Command | What it does | Members need | Aegis needs |
|---|---|---|---|
| [`/about`](https://aegisdeno.fly.dev/commands#cmd-about) | Show live system status, runtime telemetry, and bot information for Aegis. (works in DMs) | Anyone | Embed Links |
| [`/dashboard`](https://aegisdeno.fly.dev/commands#cmd-dashboard) | Display an interactive server management and stats dashboard. | Anyone | Embed Links |
| [`/help`](https://aegisdeno.fly.dev/commands#cmd-help) | Browse the commands you can use, or search for one. (works in DMs) | Anyone | Embed Links |
| [`/ping`](https://aegisdeno.fly.dev/commands#cmd-ping) | Check real-time gateway heartbeat, round-trip message latency, and database performance. (works in DMs) | Anyone | Embed Links |
| [`/remindme`](https://aegisdeno.fly.dev/commands#cmd-remindme) | Personal reminders that Aegis will DM you, even across restarts.<br>Subcommands: `set`, `list`, `cancel` (works in DMs) | Anyone | — |
| [`/serverinfo`](https://aegisdeno.fly.dev/commands#cmd-serverinfo) | View comprehensive stats, metrics, and information about this server. | Anyone | Embed Links |
| [`/userinfo`](https://aegisdeno.fly.dev/commands#cmd-userinfo) | View detailed member profile, permissions, activity, and moderation record. | Anyone | Embed Links |

## Moderation

Enforce rules and punish violations.

| Command | What it does | Members need | Aegis needs |
|---|---|---|---|
| [`/appeal`](https://aegisdeno.fly.dev/commands#cmd-appeal) | Manage ban appeals. Banned users receive an appeal code via DM.<br>Subcommands: `list`, `view`, `review`, `submit` | Anyone | — |
| [`/ban`](https://aegisdeno.fly.dev/commands#cmd-ban) | Ban a member from the server with confirmation prompt. | Ban Members | Ban Members |
| [`/case`](https://aegisdeno.fly.dev/commands#cmd-case) | Moderation case lookup, reason edits, deletion, and log export.<br>Subcommands: `view`, `user`, `edit`, `delete`, `export` | Moderate Members | — |
| [`/clearwarnings`](https://aegisdeno.fly.dev/commands#cmd-clearwarnings) | Clear all warnings for a user. | Moderate Members | — |
| [`/escalation`](https://aegisdeno.fly.dev/commands#cmd-escalation) | Configure automatic escalation actions when users hit warning thresholds.<br>Subcommands: `status`, `toggle`, `add`, `remove`, `clear`, `expiry` | Manage Server | — |
| [`/infractions`](https://aegisdeno.fly.dev/commands#cmd-infractions) | View the complete moderation record for a member. | Moderate Members | — |
| [`/kick`](https://aegisdeno.fly.dev/commands#cmd-kick) | Kick a member from the server with confirmation. | Kick Members | Kick Members |
| [`/lock`](https://aegisdeno.fly.dev/commands#cmd-lock) | Lock or unlock channels to control @everyone message permissions.<br>Subcommands: `channel`, `category`, `unlock`, `server`, `status` | Manage Channels | Manage Channels |
| [`/modhistory`](https://aegisdeno.fly.dev/commands#cmd-modhistory) | View paginated moderation case history for a user. | Moderate Members | — |
| [`/modreport`](https://aegisdeno.fly.dev/commands#cmd-modreport) | Generate an interactive moderation digest with analytics, top offenders, and AutoMod trends. | Moderate Members | — |
| [`/modstats`](https://aegisdeno.fly.dev/commands#cmd-modstats) | View an interactive moderation activity dashboard for this server. | Moderate Members | — |
| [`/nickname`](https://aegisdeno.fly.dev/commands#cmd-nickname) | Set or clear a member's server nickname. | Manage Nicknames | Manage Nicknames |
| [`/note`](https://aegisdeno.fly.dev/commands#cmd-note) | Manage private staff notes attached to members.<br>Subcommands: `add`, `view`, `delete`, `clear` | Moderate Members | — |
| [`/purge`](https://aegisdeno.fly.dev/commands#cmd-purge) | Bulk-delete messages from this channel with advanced filters and a preview. | Manage Messages | Manage Messages |
| [`/removetimeout`](https://aegisdeno.fly.dev/commands#cmd-removetimeout) | Remove a timeout from a member. | Moderate Members | Moderate Members |
| [`/slowmode`](https://aegisdeno.fly.dev/commands#cmd-slowmode) | Manage message rate limits on text channels.<br>Subcommands: `set`, `custom`, `check` | Manage Channels | Manage Channels |
| [`/timeout`](https://aegisdeno.fly.dev/commands#cmd-timeout) | Temporarily mute a member with an interactive confirmation. | Moderate Members | Moderate Members |
| [`/trustscore`](https://aegisdeno.fly.dev/commands#cmd-trustscore) | View a member's Trust Score: account age, tenure, infractions and message activity. | Moderate Members | — |
| [`/unban`](https://aegisdeno.fly.dev/commands#cmd-unban) | Unban a user and view their ban details before confirming. | Ban Members | Ban Members |
| [`/warn`](https://aegisdeno.fly.dev/commands#cmd-warn) | Issue a formal warning to a member. | Moderate Members | — |
| [`/warnings`](https://aegisdeno.fly.dev/commands#cmd-warnings) | View a member's active warnings, five per page. | Moderate Members | — |
| [`/watchlist`](https://aegisdeno.fly.dev/commands#cmd-watchlist) | Ghost-watch a member: receive instant private DM alerts on their server activity.<br>Subcommands: `add`, `remove`, `list`, `info` | Moderate Members | — |

## Config

Review and change server settings.

| Command | What it does | Members need | Aegis needs |
|---|---|---|---|
| [`/config`](https://aegisdeno.fly.dev/commands#cmd-config) | View or update server configuration settings.<br>Subcommands: `view`, `logging`, `welcome`, `suggestions`, `language` | Manage Server | — |
| [`/diagnostics`](https://aegisdeno.fly.dev/commands#cmd-diagnostics) | Run a diagnostic check on the server's configuration and bot permissions. | Manage Server | — |
| [`/preset`](https://aegisdeno.fly.dev/commands#cmd-preset) | Apply curated 1-click server moderation presets.<br>Subcommands: `apply`, `view` | Anyone | — |

## Logging

Route events to an audit channel.

| Command | What it does | Members need | Aegis needs |
|---|---|---|---|
| [`/logging`](https://aegisdeno.fly.dev/commands#cmd-logging) | Configure the server audit log channel and event categories.<br>Subcommands: `channel`, `toggle`, `status`, `test` | Manage Server | — |

## Automod

Filter content automatically.

| Command | What it does | Members need | Aegis needs |
|---|---|---|---|
| [`/automod`](https://aegisdeno.fly.dev/commands#cmd-automod) | Configure automoderation settings.<br>Subcommands: `status`, `words toggle`, `words add`, `words remove`, `words action`, `links toggle`, `links action`, `mentions toggle`, `mentions limit`, `mentions action`, `spam toggle`, `spam limit`, `spam action`, `caps toggle`, `caps limit`, `caps action`, `exempt addrole`, `exempt removerole`, `exempt addchannel`, `exempt removechannel` | Manage Server | Manage Messages, Moderate Members |

## Welcome

Greet new members on arrival.

| Command | What it does | Members need | Aegis needs |
|---|---|---|---|
| [`/welcome`](https://aegisdeno.fly.dev/commands#cmd-welcome) | Configure and preview welcome messages for new members.<br>Subcommands: `status`, `channel`, `message`, `preview`, `toggle` | Manage Server | — |

## Community

Polls, announcements, and suggestions.

| Command | What it does | Members need | Aegis needs |
|---|---|---|---|
| [`/activitysummary`](https://aegisdeno.fly.dev/commands#cmd-activitysummary) | View server moderation and community activity summary metrics. | Anyone | — |
| [`/announce`](https://aegisdeno.fly.dev/commands#cmd-announce) | Send a polished announcement embed to any channel. | Manage Messages | Embed Links, Send Messages |
| [`/embed`](https://aegisdeno.fly.dev/commands#cmd-embed) | Create and post a fully customized rich embed message.<br>Subcommands: `builder`, `quick` | Manage Messages | Embed Links, Send Messages |
| [`/giveaway`](https://aegisdeno.fly.dev/commands#cmd-giveaway) | Manage server giveaways with automated winner selection.<br>Subcommands: `start`, `end`, `reroll`, `list` | Manage Server | Add Reactions, Send Messages |
| [`/poll`](https://aegisdeno.fly.dev/commands#cmd-poll) | Create a poll with live results; timed polls close on their own and post results. | Anyone | Embed Links, Send Messages |
| [`/starboard`](https://aegisdeno.fly.dev/commands#cmd-starboard) | Configure or inspect the server's starboard.<br>Subcommands: `setup`, `threshold`, `emoji`, `selfstar`, `ignore`, `list`, `config`, `toggle` | Manage Server | Embed Links, Send Messages |
| [`/suggest`](https://aegisdeno.fly.dev/commands#cmd-suggest) | Submit ideas or manage server suggestions.<br>Subcommands: `submit`, `setup`, `approve`, `deny`, `consider`, `info` | Anyone | Embed Links, Send Messages |

## Automation

Scheduled messages and reminders.

| Command | What it does | Members need | Aegis needs |
|---|---|---|---|
| [`/automation`](https://aegisdeno.fly.dev/commands#cmd-automation) | Manage scheduled tasks and reminders.<br>Subcommands: `remind`, `message`, `list`, `cancel`, `repeat` | Anyone | Embed Links, Send Messages |

## Tickets

Private support ticket channel management.

| Command | What it does | Members need | Aegis needs |
|---|---|---|---|
| [`/ticket`](https://aegisdeno.fly.dev/commands#cmd-ticket) | Support ticket system operations and panel setup.<br>Subcommands: `setup`, `close`, `add`, `remove`, `claim`, `transcript`, `settings` | Anyone | — |

## Verification

Anti-raid member verification workflows.

| Command | What it does | Members need | Aegis needs |
|---|---|---|---|
| [`/verify`](https://aegisdeno.fly.dev/commands#cmd-verify) | Server anti-raid and member verification settings.<br>Subcommands: `setup`, `autokick`, `user`, `batch`, `info`, `disable` | Manage Server | — |

## Auto-Responder

Custom keyword triggers and automated replies.

| Command | What it does | Members need | Aegis needs |
|---|---|---|---|
| [`/autoresponder`](https://aegisdeno.fly.dev/commands#cmd-autoresponder) | Configure custom automated triggers and bot responses.<br>Subcommands: `add`, `create`, `remove`, `delete`, `list` | Anyone | — |

## Role Panels

Self-assignable button role panels.

| Command | What it does | Members need | Aegis needs |
|---|---|---|---|
| [`/rolepanel`](https://aegisdeno.fly.dev/commands#cmd-rolepanel) | Self-assign role panels with buttons or a dropdown menu.<br>Subcommands: `create`, `list`, `delete` | Anyone | — |

## Developer

Diagnostics for bot operators.

| Command | What it does | Members need | Aegis needs |
|---|---|---|---|
| [`/developer`](https://aegisdeno.fly.dev/commands#cmd-developer) | Developer-only commands.<br>Subcommands: `stats`, `guilds`, `commands` (works in DMs) | Anyone | — |
| [`/sync`](https://aegisdeno.fly.dev/commands#cmd-sync) | Force re-register all slash commands without restarting the bot. (Developer only) (works in DMs) | Anyone | — |

