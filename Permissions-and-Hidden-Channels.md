# Permissions and hidden channels

## Who can run what
Each command declares the Discord permission members need. Discord hides those commands from members without it, and Aegis checks again when the command runs. The full table is at https://aegisdeno.fly.dev/docs#permissions and per command on https://aegisdeno.fly.dev/commands.

Some subcommands ask for more than their command does:

| Subcommand | Needs |
|---|---|
| `/case delete` | Administrator |
| `/case export` | Manage Server |
| `/preset apply` | Administrator |
| `/note clear` | Manage Server |
| `/appeal list, view, review` | Ban Members |
| `/ticket setup` | Manage Channels |
| `/ticket settings` (changing a value) | Manage Channels |
| `/rolepanel create, delete` | Manage Roles |
| `/verify user` | Manage Roles |
| `/verify autokick` | Kick Members |
| `/suggest setup, approve, deny, consider` | Manage Server |
| `/autoresponder add, create, remove, delete` | Manage Server |
| `/giveaway reroll` | Manage Server, or the giveaway's host |

## What Aegis itself needs
The invite link asks for exactly these, built from the commands' own declarations. Administrator is never requested. Aegis checks what a command needs before it runs and tells you which permissions are missing.

Permissions integer: `1460691659798` (was `1099645938774` before the November 2, 2026 permission audit). A lock (`/lock`, Incident Mode) needs **Manage Roles** plus View Channel and Send Messages in the channel, not Manage Channels; members running `/lock` need Manage Channels. Manage Server is optional (Incident Mode's "pause invites").

| Permission | Why | Used by |
|---|---|---|
| Attach Files | Ticket transcripts, and letting ticket openers attach files. | `/ticket` |
| Ban Members | /ban, /unban, approved appeals and ban escalations. | `/appeal`, `/ban`, `/escalation`, `/unban` |
| Create Private Threads | ModMail threads in a text channel. | `/modmail` |
| Embed Links | Every card Aegis posts in a channel. | `/about`, `/announce`, `/automation`, `/dashboard`, `/embed`, `/giveaway`, `/help`, `/ping`, `/poll`, `/serverinfo`, `/starboard`, `/suggest`, `/userinfo` |
| Kick Members | /kick, kick escalations, verification auto-kick and the Incident Mode join gate. | `/escalation`, `/incident`, `/kick`, `/verify` |
| Manage Channels | /slowmode, Incident Mode slowmode, and creating and deleting ticket channels. | `/incident`, `/slowmode`, `/ticket` |
| Manage Messages | /purge and automod deleting messages. | `/automod`, `/purge` |
| Manage Nicknames | /nickname. | `/nickname` |
| Manage Roles | Locks (/lock and Incident Mode change @everyone's override), adding members to tickets, verification, role panels, welcome and low-trust roles, shop roles. | `/incident`, `/lock`, `/rolepanel`, `/shop`, `/ticket`, `/trust`, `/verify`, `/welcome` |
| Manage Threads | Locking and archiving ModMail threads when they close. | `/modmail` |
| Moderate Members | Timeouts: /timeout, /removetimeout, automod, escalations, the /warn quick timeout and the join gate. | `/automod`, `/escalation`, `/incident`, `/removetimeout`, `/timeout`, `/warn` |
| Read Message History | Purge, starboard, ticket transcripts and replacing its own panels. | `/purge` |
| Send Messages | Replies, logs, notices and panels. Also needed to deny @everyone's Send Messages in a lock. | `/announce`, `/automation`, `/embed`, `/giveaway`, `/poll`, `/starboard`, `/suggest` |
| Send Messages in Threads | Replying in ModMail threads and forum posts. | `/modmail` |
| View Channel | Seeing the channels it works in. Without it Discord hides the channel from Aegis. | reading and posting in configured channels |

Aegis also has to rank above a member (its highest role above theirs) to time out, kick, ban or rename them.

## Hidden channels
From November 16, 2026 Discord hides channel details from bots that lack **View Channel** there: the channel arrives with the placeholder name `___hidden___`, the `CHANNEL_OBFUSCATED` flag and stand-in permissions. Aegis recognises such channels by that flag (a real channel that happens to be called `___hidden___` is treated normally) and then:

- leaves them out of channel pickers and channel counts (`/serverinfo`, `/dashboard`, `/about`, the web dashboard);
- never posts to them and never edits their permissions: `/lock server` and `/lock category` skip them, and `/lock`, `/slowmode`, auto-unlocks and ticket member changes refuse them;
- keeps tickets in them open rather than closing them blind;
- tells you wherever a saved channel has become hidden: "Aegis can't see this channel. Give Aegis the View Channel permission there." This shows in `/diagnostics`, in command replies, and on the dashboard's Settings and Panels pages.

**To fix it:** open the channel's (or its category's) Edit Channel → Permissions, add the Aegis role, and allow View Channel, plus Send Messages and Embed Links where Aegis posts. Then run `/diagnostics` again.

More: https://aegisdeno.fly.dev/docs#hidden-channels
