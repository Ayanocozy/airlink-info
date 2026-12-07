# airlink

**A voice channel you open like a page.** airlink is a free online walkie-talkie that runs in a browser tab: pick a channel name, hold the button, and everyone in that channel hears you live. No account, no install, no recording.

- Live app: **https://connect.airlink.workers.dev**
- Information page (GitHub Pages): **https://ayanocozy.github.io/airlink-info/**

> This repository is documentation only. The application’s source code is not published here; this is the part worth sharing — what the product is, what it does, and where its limits are.

---

## What it is

A channel is just a name: two to thirty-two characters of letters, numbers, a dash or an underscore. Whoever opens the same name lands in the same room. Voice travels peer to peer over WebRTC — the technology already inside every current browser — so airlink’s server never carries your audio. It helps two browsers find each other, then gets out of the way.

That is also why a channel ends when the last person leaves. There is no recording, no archive and no account holding the history: what was said exists only while people are in the room.

It suits conversations that want a room more than a thread — a small team debugging together, friends watching the same match, a study group keeping each other company, a squad that needs a channel up in five seconds and gone when the match ends.

## How a session works

1. **Name the channel** — and, if you want one, a display name.
2. **Choose who can find it** — Private is the default: not listed anywhere, its link is the only way in. Public adds it to the directory.
3. **Join and talk** — hold the button or the space bar, or lock the mic with `L` for a long call.
4. **Invite or leave** — “Copy channel link” copies the invite, and the address bar carries the channel too. Leaving stops every stream on your device.

## Features

| | |
| --- | --- |
| Push-to-talk voice | Hold a button or the space bar to speak; a lock keeps the mic open. The microphone is closed when you are not talking. |
| Up to 40 people | One channel holds forty; the real ceiling is much lower, because peer-to-peer audio costs each machine more with every person. |
| Connection quality | Each person in the roster shows a live signal reading measured against their own browser. |
| Text chat | Messages go straight to the other browsers in the channel. Nothing is saved, and a late joiner sees an empty log. |
| File sharing | Files up to 5 MB are sent browser to browser, with progress and a download on the other side. |
| Screen sharing | Share a tab, a window or the whole desktop; picture only, up to four viewers. |
| Soundboard | Eight sounds generated in the browser and mixed into your outgoing voice, so the room hears them. |
| Watch together | A YouTube video or playlist plays in every member’s browser at the same second, and play or pause follows the room. |
| Listen together | Music for the channel: YouTube and YouTube Music sync like the video player, and the music has its own volume, remembered on your device. |
| Private and public channels | Private rooms are unlisted; public rooms join the directory of the eight built-in channels and up to sixteen asked-for ones. |
| Channel directory | Three orders — Recommended, Recent, Most people — computed from real occupancy and last use, never invented. |
| Invite link | One button copies the channel link, and joining writes the channel into the address bar. |
| Phone first | One column that works at 390 px, a dark theme by default and a light theme that follows the system setting. |

### What cannot be synced, and why

Spotify, Deezer, Apple Music and SoundCloud links open an embedded player **on your device only**. Those players are tied to one person’s account, and browser security stops a page from driving another site’s player. YouTube and YouTube Music are the two that sync, because the page is allowed to control that player. The label under the player always says which case you are in.

## Privacy and data

What the service stores, and for how long:

| Stored | Contents | Lifetime |
| --- | --- | --- |
| Presence | room, a random id, your display name, last seen | 25 seconds after the last signal |
| Connection handshakes | offers, answers, network candidates, talk flags | 2 minutes |
| Shared player state | a video id, position, play/pause, a server timestamp | 6 hours |
| Channel visibility | the name, public or private, when it was last used | while in use; idle private rows after 30 days |
| The pages themselves | the site’s own files | permanent |

**Never reaches the server:** your voice, chat messages, file names or contents, screen pixels, soundboard audio, and any Spotify, Deezer, Apple Music or SoundCloud link.

**Third parties:** YouTube (a player only when a video or track is shared), the four music services above (only when you paste one of their links), one a-ads banner under the app, a time lookup at timeapi.io with no identifier, and Cloudflare, which hosts the app and its database.

No cookies, no analytics, no tracking pixels, no third-party fonts.

## Limits, stated plainly

- 40 people per channel, with a soft cap that simultaneous joins can briefly exceed.
- No relay server: two people behind strict corporate NATs can fail to connect even though both are online.
- Screen sharing is picture only, up to four viewers at once.
- Music from Spotify, Deezer, Apple Music and SoundCloud plays on one device and never enters the room.
- “Private” means **unlisted, not locked** — anyone with the link can join; there is no passcode.
- No accounts, no moderation tools, no chat history.
- On a phone the tab has to stay open, and the screen on, for the call to continue.

## How it is built, in one paragraph

One Cloudflare Worker and one small SQLite database. The Worker serves the page, the client script and the documentation from that database, and carries only the connection handshakes. There is no framework, no build step and no bundler, and deploys are byte-exact: every file is written, then read back and compared.

## FAQ

**Is it free?** Yes, and it is paid for by one banner ad under the app.

**Do I need an account?** No. A channel name and, optionally, a display name.

**Can I record a conversation?** airlink cannot record, and stores no audio. There is no recording button on either side.

**Does it work on a phone?** Yes, as a web page. The tab has to stay open for the call to continue.

**Who can hear me?** Only the people in your channel. Because the audio is direct, they can see the IP address your connection comes from — the same as any peer-to-peer call.

**Where is the source code?** Not published. This repository documents the product; the app itself runs at https://connect.airlink.workers.dev.

---

Last updated December 2026.
