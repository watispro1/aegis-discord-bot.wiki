# Getting started

1. **Invite Aegis.** Open https://aegisdeno.fly.dev/invite (or press **Add to Discord** on the website). Discord's authorize page opens in your browser; pick your server, review the permissions and press Authorize. Aegis asks for the `bot` and `applications.commands` scopes and only the permissions its commands use, never Administrator. Slash commands appear once it joins.
   - If Discord offers to open its app and that stalls, choose to continue in the browser, or copy the link into a browser where you are signed in to discord.com.
   - From the [[Dashboard]], the **Add Aegis** button next to a server preselects that server.
2. **Pick a log channel** so moderation actions, joins, leaves and deleted messages are recorded:
   `/logging channel channel:#mod-log`
3. **Turn on the filters you want.** Start with links and blocked words:
   `/automod links toggle enabled:true`
   `/automod words toggle enabled:true`
4. **Check the setup.** `/diagnostics` lists missing permissions, role-order problems and channels Aegis cannot see.
5. **Move the Aegis role up.** Aegis can only time out, kick, ban or change nicknames for members whose highest role is below its own.

Optional next steps:
- Escalation rules (`/escalation`) to turn a number of warnings into a timeout, kick or ban.
- Presets (`/preset view`, `/preset apply`) to apply a bundle of automod and escalation settings: Casual Server, Standard Community, Gaming Hub, Strict Security.
- Tickets (`/ticket setup`), verification (`/verify`), role panels (`/rolepanel`), welcome messages and the starboard. Most settings are also on the [[Dashboard]].

Full guide: https://aegisdeno.fly.dev/docs#quickstart
