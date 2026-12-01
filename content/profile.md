---
title: profile
description: /me - one profile that follows you across every server taz is in: birthday, timezone, pronouns, DM opt-out, and leaderboard visibility.
order: 8
icon: fa-id-badge
card: /me - birthday, timezone, pronouns, DM opt-out, and leaderboard visibility, shared across every server. plus /afk, optionally global.
---

one profile that follows you across every server taz is in, instead of re-entering the same details on each one.

## /me {#me}

birthday, timezone, pronouns, DM opt-out, and cross-server leaderboard visibility all live in one place, shared everywhere taz is. not a per-server setting.

::: commands
- `/me view` - your current profile, ephemeral.
- `/me birthday day: month: year: clear_year: visible: age_visible:` - day and month are plain numbers picked from the list - no date format to get wrong or guess the order of. `year` is entirely optional; without one, only the month and day are ever stored or shown, and `clear_year:true` removes one you'd previously set. `visible` and `age_visible` are the two privacy toggles, set right here alongside the date.
- `/me timezone timezone:` - an autocompleting list of real timezones (`America/New_York` and friends), so there's nothing to spell from memory. `none` clears it.
- `/me pronouns pronouns:` - free text - "she/her", "they/them", whatever you use. `none` clears it.
- `/me leaderboards state:` - visible or hidden on cross-server (global) leaderboards - [counting's global leaderboard](/docs/fun#counting-leaderboards) today.
- `/me dms state:` - allow or block DMs from taz - moderation notices and the like.
- `/me download-data` - a file of everything taz keeps about you, in every server - see [your data](#your-data) below.
- `/me delete-data include_levels:` - delete what taz keeps about you, in every server - see [your data](#your-data) below.
- `/me data-collection state:` - turn data collection off (not recommended) or back on - see [your data](#your-data) below.
:::

one subcommand per thing, rather than a single `/me set` with nine options on it, so each one asks you for exactly what it needs and nothing else.

birthday and age visibility both default to hidden - setting either doesn't announce anything until you turn the matching toggle on. a server with your birthday visible can still have your age hidden, or the reverse - they're independent. the dashboard has an equivalent "me" page for all of this too.

## your data {#your-data}

`/me download-data` sends you a file (only you see it) of everything taz keeps about you, in every server: your profile, levels, counting scores, afk statuses, reminders, suggestions and votes, giveaways you entered, closed tickets and modmail, forms you filled in, and activity stats. a server's moderation records about you (warns, cases, bans and the like) aren't in it, since they belong to that server's moderation - see below. other people's data, like who invited you, is left out too. the dashboard's "me" page has the same download, which also works when the file is too big for Discord. you can get a new copy every 10 minutes.

`/me delete-data` deletes the data taz keeps about you, in every server at once: your profile, afk statuses, reminders, suggestion votes, giveaway entries, activity stats and invite tracking. add `include_levels:true` to delete your levels and counting scores too - that part can't be undone, so it's off unless you ask. it shows you what it found and asks before deleting anything. a "block DMs" choice is kept.

it doesn't touch a server's own records about you - warns, bans, ticket bans, tickets and their transcripts. those belong to that server's moderation, and anyone being able to wipe their own record would defeat the point of having one. if you need those removed, ask in the [support server](https://discord.com/invite/CrDKkkxHVy).

`/me data-collection state:off` deletes the same things (levels included) and stops taz keeping anything new about you. **not recommended** - everything that has to remember something about you stops working for you, in every server: levels and xp (staff can't give you any by hand either), counting scores, `/afk`, `/remindme`, your profile and birthday, suggestions and votes, giveaway entries, ticket ratings and activity stats. you still count toward a server's totals (a message is a message), just not as you. server moderation still applies. `state:on` turns it back on, starting fresh.

separately: when taz is removed from a server, everything she stored for that server is deleted 90 days later, unless she's added back before then.

## on your own account {#your-account}

taz can also be added to your own discord account instead of a server, from [taz.bot/invite](/invite) ("add to my account"). her fun and utility commands then come with you into DMs, group chats and servers she isn't in:

::: commands
- `/pfp`, `/banner`, `/caption`, `/imgfx`, `/gif` - profile pictures, banners and image tools.
- `/cats`, `/dogs`, `/flip`, `/roll`, `/ship` - the classics.
- `/remindme amount: unit: what:` - a reminder. outside taz's servers it always comes as a DM, since she can't post in that chat.
- `/me` - your profile and [your data](#your-data), same as anywhere.
- `/info`, `/help` - `/help` there only lists the commands that work there.
:::

right-click a message or a person and open **Apps** for three shortcuts. they work in taz's own servers too:

::: commands
- **Caption this** (on a message) - puts a caption on the message's image, at the top or bottom.
- **Remind me about this** (on a message) - DMs you a link to the message later. type how long, like `30m`, `2h`, `3d` or `1w`, and an optional note.
- **View avatar** (on a person) - shows their avatar, just to you.
:::

`/pfp`, `/banner`, `/caption`, `/imgfx`, `/gif`, `/cats`, `/dogs`, `/flip`, `/roll`, `/ship` and `/info` have a `private:` option, so only you see the reply - handy in someone else's server, where everyone sees it otherwise.

outside taz's servers, an image you upload to `/caption`, `/imgfx`, `/gif` or **Caption this** is checked against taz's image rules before she posts it, the same check her own avatar gets. if it breaks one, she doesn't post it and tells only you. profile pictures aren't checked.

everything else - moderation, levels, counting, tickets and the rest - needs taz in the server itself. in a server that limits outside apps, discord may show her replies only to you.

when you use her outside her servers, taz only gets the command you ran, what you picked in it, and who you are. she can't read that chat's messages or see who else is in it.

## per-server birthday & age visibility {#birthday-override}

the `visible`/`age_visible` toggles on `/me birthday` are the global defaults, but any one server can override either one without touching those defaults - handy if you want your birthday (or just your age) visible everywhere except one rowdy server, or the reverse. those overrides live on [`/birthday hide|show|reset`](/docs/fun#birthdays) and `/birthday hideage|showage|resetage`, run in the server you want to override - birthday and age are overridden independently of each other.

::: note
this is deliberately separate from leveling's own xp exemptions, which stay a per-server admin setting (`/level`) - nothing here ever opts you out of leveling anywhere.
:::

## /afk {#afk}

::: commands
- `/afk reason:` - go afk in this server. anyone who pings you gets told you're away (and why), and posting anything at all clears it automatically.
- `/afk reason: global:true` - go afk everywhere at once, instead of just this one server - handy if you're active across several of your own servers and don't want to set it in each.
:::

an afk reason can't contain a link - a plain URL or a bare discord invite both get refused. an afk reason is shown to anyone who pings you, in any channel, which makes it a lovely place to put an advert if taz let you.

a per-server afk always takes priority over a global one for the same person - going afk in one specific server for a specific reason is more specific than "i'm gone everywhere," so that's the one anyone pinging you sees. posting in a server only ever clears *that* server's own afk, never a different one - but a global afk has no single server to belong to, so posting anywhere at all clears it.
