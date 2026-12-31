---
title: utilities
description: the small stuff - browsing commands, looking up a member or the server, translating a message, ticket transcripts, and posting an embed you built on the dashboard.
order: 9
icon: fa-toolbox
card: /help, member and server lookups, translation, ticket transcripts, posting an embed you built on the dashboard, vc stats, and analytics.
---

the small stuff that doesn't belong to a module - browsing commands, looking someone up, pulling a ticket transcript back, posting an embed you built on the dashboard, vc stats, and analytics.

## lookups {#lookups}

::: commands
- `/help` - browse every command taz has, by category, without leaving discord. pick a category, then a command to see its subcommands or options (long ones are split into pages), or press **search** and type a name or a word like "xp". posted publicly rather than just to you, so it's useful to point someone at - the menu only responds to whoever ran it, and stops after five minutes without a click.
- `/whois user:` - a member's ID, when their account was made, when they joined this server, their nickname, badges, roles, and how long they've been boosting. defaults to you. works on someone who isn't in the server, too - it just says so.
- `/serverinfo` - a snapshot of the server: owner, creation date, member count, boost tier and count, roles, and how many text and voice channels there are.
- `/info` - taz's own version and uptime, and how many servers and users she's currently across.
- `/misc ping` - latency, for when she feels slow and you want to know whether it's her or discord.
:::

all five are open to everyone - no permission or setup needed.

## ticket transcripts {#transcripts}

a closed ticket's messages are saved as a transcript. this is how you get one back afterwards, rather than digging through an archive category.

::: commands
- `/transcripts mine` - your own saved transcripts. anyone can run this on themselves.
- `/transcripts user target:` - a specific member's transcripts. staff only.
- `/transcripts all` - every member who has a saved transcript. staff only.
:::

ticket panels themselves are set up under [tickets & tools](/docs/tickets-and-tools).

## standalone embeds {#embed}

build an embed on the dashboard's embeds page - title, color, image, fields, footer, the lot - give it a short key, and post it into any channel whenever you want. rules posts, info panels, anything you'd otherwise be rebuilding by hand each time.

::: commands
- `/embed post key: channel:` - posts a saved embed. `key` autocompletes from what you've built, and `channel` defaults to the one you're in.
:::

### posting as someone else {#embed-webhook}

an embed doesn't have to come from taz. turn on **send through a webhook** for it on the embeds page, give it a **name** and a **profile picture**, and it's posted under those instead - "tmsg staff", your server's mascot, whatever fits. the picture can be uploaded (png, jpg, gif or webp, up to 8 MB) or a link. leave the name empty and it uses the server's name; leave the picture empty and it uses the server icon. turn the switch off and taz posts it herself again, with the name and picture kept for later.

- taz needs **Manage Webhooks** in the channel to post this way. she makes one webhook per channel for embeds and reuses it.
- pictures are checked against taz's image rules before they're saved, the same as her own avatar.
- editing the embed on the dashboard still updates the posted message. a new name or picture only shows on the next post, because discord keeps a message's name and picture from when it was sent.
- works in threads too, through the parent channel's webhook.

::: note
the embed itself can only be built on the [dashboard](/dashboard) - there's no discord-side editor for it, because a twelve-option embed builder crammed into slash-command options would be miserable. posting needs Manage Server, Administrator, or an **edit** dashboard grant on embeds.
:::

## translation {#translation}

translate a message without leaving discord. it's **off until a server turns it on**, and only the person who asked sees the result.

::: commands
- right-click a message, then **Apps > Translate** - translates it into the language your discord is set to.
- `/translate text: to:` - translates whatever you type. `to` picks the language; leave it off and it uses the language your discord is set to.
- `/translate` with nothing in it - shows how many translations you and this server have used this month. your own count is also on [my profile](https://taz.bot/dashboard/me) on the dashboard.
- `/general toggle feature:translation state:on|off` - turns translation on or off for the server. needs Manage Server, Administrator, or an **edit** dashboard grant on general. there's a switch for it on the dashboard's general page too.
:::

translation is done by an AI language model (Claude Haiku, made by Anthropic). taz sends the text of the message you asked about and gets the translation back - that's all it does. it isn't a chatbot, and nothing is sent for messages nobody asked to translate (apart from [auto-translate channels](#auto-translate), if a server sets any up). taz doesn't store the message or the translation, and Anthropic's terms don't let it train on them. while translation is off in a server, nothing from that server is translated or sent anywhere.

### auto-translate channels {#auto-translate}

pick a channel and a language, and any message there written in another language gets swapped for a translation. the translation is posted under the sender's own name and avatar, with the original underneath in small text, and the original message is removed. messages already in the channel's language are left alone.

::: commands
- `/general autotranslate add channel: language: style:` - start translating a channel, or change its language or style. free servers get 1 channel, taz plus servers as many as they want.
- `/general autotranslate remove channel:` - stop.
- `/general autotranslate list` - what's set up.
:::

you can also set these up on the dashboard: general page, **auto-translate channels**.

`style:` picks how the translation shows up:

- **replace the message** - the default, described above.
- **reply under the message** - the original stays, and taz replies to it with the translation.
- **reply with an embed** - the same, but in an embed with a dropdown under it. anyone can pick a language there to read that message in it; only they see the result, and it counts like a right-click translate.

a few things can't be carried over to the swapped message, so taz leaves these where they are and replies under them with the translation instead: messages with files, stickers or a poll, and forwarded messages. a reply to another message is swapped like any other, with a small line on top that links to the message it answers. she also needs **Manage Webhooks** and **Manage Messages** in the channel to do the swap - without them she replies instead. once a message is swapped its author can't edit it any more, since it's no longer theirs as far as discord is concerned.

auto-moderation covers these channels too. a message goes through your filters first, and then its translation goes through your keyword filters and safeguards before taz posts it - so a filtered word written in another language isn't reposted in the channel's language. when a translation is caught, taz removes the message, posts no translation and writes it to your mod log with both the original and the translation. nobody is warned or timed out for it, since a translation can be wrong.

auto-translate only runs while translation is on for the server. if a server with several channels loses taz plus, they all stay set up but only the one added first keeps being translated. every message taz checks in one of these channels counts toward the server's month, including ones that turn out to already be in the right language.

every server gets 1,000 translations a month, and taz plus servers get 50,000. if you've added taz to your own account you also get 100 a month of your own: they're used in DMs and in servers that don't have taz, and they take over in a server whose month has run out. translations in a server with some left never touch your own 100. everything resets on the 1st of the month (UTC). `/general status` shows how many a server has used.

## vc stats {#vc-stats}

taz keeps track of time spent in voice, for the dashboard's analytics page and for anyone who wants to see it in discord. it's on by default, and only counts time that passes this server's rules.

::: commands
- `/vcstats member user:` - someone's time in voice: all time, the last 30 days, their rank, and their top channels. defaults to you. open to everyone.
- `/vcstats leaderboard` - most time in voice, all time.
- `/vcstats channels` - the busiest voice channels over the last 30 days.
:::

what counts is a manager's call, with `/analytics vcstats rules` and `/analytics vcstats exclude`, or the settings tab on the dashboard's analytics page: time in the AFK channel, deafened, muted, or alone. by default muted time counts and the rest doesn't. bots never count. these rules are separate from [voice xp](/docs/leveling#voice-xp). members who turned off data collection with `/me` aren't tracked by name - their minutes still count toward the server's total, anonymously.

## analytics {#analytics}

the dashboard's analytics page splits into tabs - overview, members, messages, voice, moderation, community - so you're not scrolling past everything at once. it covers member growth, where joins came from, how old new accounts are (a spike of brand-new ones usually means a raid), whether new members stick around, busiest channels and posters, voice time, automod catches by filter, mod actions by type and by moderator, level distribution, tickets, giveaways and counting. free servers see the last 7 days; taz plus goes back 90.

::: commands
- `/analytics toggle` - turns analytics off (or back on) for the server. off means taz stops collecting stats here, and vc stats stop with it. what's already collected stays until it ages out, and the mod log keeps working either way.
- `/analytics vcstats toggle|rules|exclude` - vc stats on or off, and what counts (see above).
- `/analytics status` - the current settings.
:::

changing analytics settings needs Manage Server or Administrator. a dashboard grant for analytics is view-only.

## elsewhere {#elsewhere}

other member-facing commands are documented with the module they belong to:

::: commands
- [`/rank`, `/leaderboard` (`/lb`), `/prestige`](/docs/leveling) - leveling.
- [`/me`, `/afk`](/docs/profile) - your cross-server profile.
- [`/invites`](/docs/tickets-and-tools#invites) - invite tracking.
- [`/cats`, `/dogs`, `/rps`, `/caption`, `/imgfx`, `/ship`, `/pfp`, `/flip`, `/roll`](/docs/fun) - fun and image tools.
:::

and the [full command list](/commands) always has the current, raw details for all of them.
