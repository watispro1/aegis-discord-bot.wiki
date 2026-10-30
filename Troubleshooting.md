# Troubleshooting

The full, searchable guide is at https://aegisdeno.fly.dev/troubleshooting (source: [TROUBLESHOOTING.md](https://github.com/watispro1/AegisDeno/blob/main/TROUBLESHOOTING.md)). The most common problems:

**"Add to Discord" stalls on "Opening Discord app".** Discord's page offered to hand off to its app and the app did not pick it up. Choose to continue in the browser, or copy https://aegisdeno.fly.dev/invite into a browser where you are signed in to discord.com. (Since bot 3.6.1 the invite asks for a server install directly, which avoids Discord's app hand-off.)

**Slash commands don't appear.** Make sure Aegis was invited with the `applications.commands` scope (the website's invite link includes it), then restart your Discord client. Global commands can take a little while to show the first time.

**Commands appear twice.** Old guild-scoped commands from testing are still registered; list the server in `DISCORD_CLEAR_GUILD_IDS` and restart (self-hosted only).

**"Missing Permissions" on timeout, kick or ban.** Aegis needs the permission itself and its highest role must be above the member's. Run `/diagnostics`.

**"You cannot warn/timeout/ban this user".** You must outrank the member too.

**"Aegis can't see this channel" or a channel shows as `___hidden___`.** Give the Aegis role View Channel there. See [[Permissions and Hidden Channels]].

**Automod isn't deleting messages.** Check the filter is enabled, the member or channel isn't exempt, and Aegis has Manage Messages in that channel.

**A reminder or scheduled message never arrived.** Timed actions are stored in MongoDB and restored after a restart; check Aegis can post in the channel, or that your DMs are open for `/remindme`.

**Dashboard says "not configured".** The host has not set `DISCORD_CLIENT_SECRET` and `DASHBOARD_SESSION_SECRET` (see [[Dashboard]]).

Still stuck? Open an issue: https://github.com/watispro1/AegisDeno/issues
