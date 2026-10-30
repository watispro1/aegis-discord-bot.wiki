# Web dashboard

The dashboard at https://aegisdeno.fly.dev/dashboard covers the day-to-day jobs without slash commands.

## Who can use it
Log in with Discord. The login asks only for the `identify` and `guilds` scopes. The dashboard lists the servers where you are the owner or have **Manage Server** or **Administrator**, and checks that again on every page, using a server list re-read from Discord at least every 10 minutes.

Servers you manage that do not have Aegis yet are listed under **Servers without Aegis**, with an **Add Aegis** button that opens Discord's invite page with that server already chosen, and a **Copy link** button. After adding Aegis, press **Refresh the list**.

## Pages
- **Overview**: counts for the server at a glance.
- **Cases**: cases and warnings filtered by type, member or moderator; edit a reason, or revoke one (revoking a ban can also unban).
- **Appeals**: read and decide ban appeals (needs Ban Members).
- **Panels**: post or re-post the ticket, verification and role panels.
- **Settings**: logging, escalation, automod (word list and exemptions included), welcome, tickets, verification and starboard.
- **Activity**: who changed what in the dashboard, kept for 180 days.

Everything the dashboard does is also available as a slash command. In Discord, `/dashboard` shows a private summary for the server.

## Running it yourself
The dashboard stays off, and `/dashboard` says so, until `DISCORD_CLIENT_SECRET` and a `DASHBOARD_SESSION_SECRET` of at least 32 characters are set. `DASHBOARD_REDIRECT_URI` must match a redirect under OAuth2 in the Developer Portal (default `https://aegisdeno.fly.dev/dashboard/callback`). See [[Self Hosting]].

Changelog: https://aegisdeno.fly.dev/dashboard/changelog
