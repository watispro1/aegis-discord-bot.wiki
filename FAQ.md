# FAQ

**Is it free?**
Yes. There is no paid tier.

**What permissions does it ask for?**
Only the ones its commands use. The invite link is built from each command's declared bot permissions, and Administrator is never requested. See [[Permissions and Hidden Channels]].

**Is there a web dashboard?**
Yes, at https://aegisdeno.fly.dev/dashboard. It only lists servers where you have Manage Server or Administrator and checks that on every page. See [[Dashboard]].

**Is data shared between servers?**
No. Settings, warnings, cases, tickets and rules are stored per server ID. Warnings, cases and staff notes are deleted automatically after a year. Details: https://aegisdeno.fly.dev/privacy

**Commands are not showing up. What now?**
Check that the bot was invited with the `applications.commands` scope, then restart your Discord client. See [[Troubleshooting]].

**Does it run on Deno?**
No. Despite the repository name it is Node.js (TypeScript, discord.js v14, MongoDB, Express).

**Can I run my own copy?**
The code is readable but proprietary; ask the author first. See [[Self Hosting]].

**How do I report a security problem?**
Privately, as described in [SECURITY.md](https://github.com/watispro1/AegisDeno/blob/main/SECURITY.md) and https://aegisdeno.fly.dev/security.
