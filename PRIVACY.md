# Sam Privacy Policy

Last updated: 2 January 2027

This policy covers Sam, a Discord bot. It explains what Sam collects, why, who can see it, how long it is kept and how to have it deleted.

Sam is run by its developer, [03x01](https://github.com/03x01) on GitHub ("we" below). Discord handles your account and messages under its own [privacy policy](https://discord.com/privacy).

## The short version

- Sam reads messages so its features can work. It does not save your ordinary chat messages in its database.
- Sam does save activity totals, such as how many messages you send per day in public channels, and changes to your username, display name and nicknames.
- Everything else is saved because you or a server's staff used a feature that needs it.
- We don't sell your data, show ads or use your data to train AI models.
- You can ask us to delete your data at any time.

## What Sam reads but does not save

**Messages.** Sam receives messages in channels it can see. It checks them for commands, automatic responses, highlight words, away statuses, level points, emoji use and game answers. A limited number of recent messages stay in memory while Sam runs, and are gone when it restarts.

**Member details.** Discord sends Sam usernames, nicknames, avatars, roles, join dates and voice channel status. Sam uses these to answer commands and apply server settings.

**Voice.** Sam may sit in a voice channel. It joins muted and deafened, and never records or listens to audio.

**Files.** Images, videos or audio you give to a command are processed for that command and then discarded, unless you save them as a tag.

## What Sam saves

### Automatically

| Data | Details |
| --- | --- |
| Activity totals | Your user ID with daily message counts, voice time and screen share time for each public channel. Private channels are not counted. |
| Interaction totals | How often two members reply to each other or share a voice channel each day, and replies that got more reactions than the original message. |
| Nickname history | Up to 20 of your previous nicknames or display names per server, with the time of each change. Previous server names are kept the same way. |
| Username history | Your user ID with up to 20 of your previous usernames and 20 previous display names, and the time of each change. These belong to your account, so they are kept once and not per server. Recording started on 1 January 2027. |
| Usage counts | How often each command and server emoji is used in a server. These are not linked to you. |

You can turn off name tracking for yourself with `/names tracking`, which also deletes your recorded names in every server.

A member with Manage Server can pause activity and nickname tracking in their server with `/stats config`. Pausing does not delete earlier records. Username changes are still recorded if you share another server with Sam that has not paused tracking.

### When you use a feature

| Feature | What is saved |
| --- | --- |
| Reminders and to-do lists | Your user ID, the text you wrote and any reminder times |
| Time zone | Your user ID and the time zone you chose |
| Highlights | Your user ID and the words you want alerts for |
| Away status | Your user ID, status text and start time, and links to up to 10 messages that mentioned you |
| Birthdays | Your user ID and the month and day. Never the year. |
| Last.fm | Your user ID and Last.fm username. If account sign-in is available and you use it, also your artists, play counts, preferences, votes and scores. |
| Tags | Your user ID and the text or image you saved |
| Confessions | Your user ID, the channel, the message ID and the time. See the note below. |
| Giveaways | The user IDs of people who entered |
| Kiss and vape games | User IDs and totals. Kiss totals count across all servers. |
| Marriage game | Both user IDs and the date, once the other person accepts. It counts across all servers. Couples from an earlier version of Sam were carried over without a date. |
| Avatar sharing | Your user ID and your sharing choice |
| Staff updates | For server owners, administrators and moderators: user ID, whether an announcement was delivered or read, and whether you want DMs |

**Confessions are not anonymous to the server owner.** Members can't see who wrote a confession, but the server owner can look up the author. Deleting a confession with `/confessions delete` also removes the link to its author.

### When server staff set something up

Sam saves server settings, such as the prefix, channel and role IDs, welcome messages, automatic responses, server rules, embeds and level settings. Depending on what staff turn on, Sam also saves:

- **Levels:** your user ID, points and the time you last earned them.
- **Confession blocks:** the user ID and how long the block lasts.
- **Starboard and clownboard:** message IDs. Sam reposts popular public messages in a channel that staff choose.
- **Embeds:** the content and the user ID of the staff member who posted it.
- **Locked channels:** the channel's previous permissions, so unlocking can restore them.
- **Invite permission:** the server owner's user ID, if they let Sam create invites for its developer.
- **Suggestions:** the message ID and status. The suggestion is posted in the server with your name.
- **Avatar feeds:** the channel to post in. Sam posts new profile pictures of members there. It keeps no gallery of its own.
- **Pinterest feeds:** the pins already posted, so they don't repeat.

### Deleted and edited messages (snipe)

Snipe is off unless a server administrator turns it on. When it is on, Sam remembers deleted messages, edits and removed reactions, with the author's name and ID, for five minutes. Members who can read the channel can view them. This is held in memory only and is never written to the database.

## How we use this data

Only to run Sam's features, prevent abuse, fix errors and answer support requests.

## Who can see it

- **Members of your server** can see what a feature shows, such as activity statistics, name history, birthdays, time zones, levels and away statuses.
- **Members of other servers with Sam** can see things that are not tied to one server: your time zone, Last.fm profile, kiss totals, marriage, and previous usernames and display names. They need to share a server with both you and Sam to look up your names. Your new avatars are only shared to servers you aren't in if you choose `/pfp share on`.
- **Server staff** can see and manage the features they set up.
- **Sam's developer** can access the database to run the bot, and can see the servers Sam is in, including their names, IDs and member counts.

We may also share data if the law requires it.

## Other services

Some commands send information to another service to get a result. Sam does not send your Discord name or ID with these requests.

| Command | Service | What is sent |
| --- | --- | --- |
| Screenshots | [Thum.io](https://www.thum.io/) | The web address you enter |
| Translation | Google Translate, or [MyMemory](https://mymemory.translated.net/) as a backup | The text you want translated |
| Image search | Bing Images, or Google Images through [SerpApi](https://serpapi.com/) | Your search words |
| Pinterest pictures | Pinterest and Bing | The style or search words |
| Hugs and other actions | [nekos.life](https://nekos.life/) and [OtakuGIFs](https://otakugifs.xyz/) | The type of action |
| Animal pictures | [TheCatAPI](https://thecatapi.com/), [TheDogAPI](https://thedogapi.com/) and nekos.life | Nothing about you |
| Verses | [bible-api.com](https://bible-api.com/) and [Al Quran Cloud](https://alquran.cloud/) | The verse you ask for |
| Profile lookup | Roblox or GitHub | The username you enter |
| Movie lookup | [IMDb](https://www.imdb.com/privacy), Cinemeta, a movie database by [Stremio](https://www.stremio.com/), and [OMDb](https://www.omdbapi.com/) | The movie name or IMDb ID you enter. With the slash command, the name is also sent while you type so Sam can suggest movies. OMDb only gets the movie's IMDb ID |
| Last.fm | [Last.fm](https://www.last.fm/legal/privacy) and a [public Last.fm lookup service](https://lastfm-last-played.biancarosa.com.br/) | Your Last.fm username |

Each service handles what it receives under its own privacy policy. Please don't put private information in these commands.

Everything Sam posts, and every DM it sends, also goes through Discord.

## How long data is kept

- **Snipe:** five minutes.
- **One-time reminders:** until they are delivered or you remove them.
- **Away status:** until your next message in that server. The 10 most recent links to messages that mentioned you stay.
- **Name history:** the 20 most recent changes of each kind, or until you clear it or turn tracking off.
- **Error logs:** limited in size, with old entries overwritten. They hold an error code, the command name and sometimes a server or channel ID, not your messages.
- **Everything else:** until you, server staff or we delete it. Activity totals do not expire on their own.

When Sam leaves a server, its avatar feed, Pinterest and invite permission settings for that server are deleted. Other data for that server stays until someone asks us to delete it.

We make backup copies before some updates. Deleted data can remain in a backup until that backup is removed.

## Your choices

These work as slash commands:

| To do this | Use |
| --- | --- |
| Clear your nickname history in a server | `/names clear` |
| Clear your username and display name history | `/names clear` with `username` |
| Delete all your recorded names and stop recording them | `/names tracking` set to off |
| End a marriage and delete its record | `/marriage divorce` |
| Remove your time zone | `/timezone set off` |
| Remove a highlight word | `/highlight remove` |
| Remove a reminder | `/remind remove` |
| Remove a to-do item | `/utility todo remove` and its number |
| Remove your birthday | `/birthday set remove` |
| Delete one of your tags | `/tags remove` |
| Remove your Last.fm profile | `/lastfm account logout` |
| Keep your avatar out of all feeds | `/pfp share off` |
| Stop staff update DMs | `/updates off` |

`/privacy` shows a short summary inside Discord.

## Deleting or getting a copy of your data

You can ask for a copy of your data, or ask us to correct or delete it, including activity totals that have no command of their own. Server owners can ask us to delete their server's data.

- Ask in the support server: [discord.gg/iot](https://discord.gg/iot)
- Or [open an issue](https://github.com/03x01/Sam/issues) on GitHub. Issues are public, so only say that you have a data request. Don't include personal details.

We will need your Discord user ID, and the server ID if the request is about one server. We may check that the account or server is yours first.

## Security

Sam's database is on a private server managed by the developer, and access is restricted. No system is completely secure, so please don't store passwords or other sensitive information in reminders, tags or any other feature.

## Age

Sam is only for people old enough to use Discord in their country. If you believe someone younger has used Sam, contact us and we will delete their data.

## Changes

If this policy changes, we will update this page and the date at the top. Earlier versions stay visible in this repository's history.
