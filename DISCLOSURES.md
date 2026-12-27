# DISCLOSURES: every byte, every kink, in one place

This page itemizes everything EchoChat can send or receive over the network,
everything it stores on your machine, and the platform quirks you might hit.
It describes **this release as shipped**: each release's disclosures describe
that release. If you find this page and the code in disagreement, that's a
bug: [tell us](https://github.com/PiGON-AI/echotools/issues/new?template=bug.yml&product=EchoChat).

## The chat itself: what your friend receives

A chat is between two paired people, and it goes **directly between your two
editors** over a WebRTC data channel, encrypted by WebRTC itself (DTLS). No
EchoTools server carries any of it. Before anything is sent, each new
connection is checked: both sides prove, with the keys they made when you
paired, that they are the same two devices that paired. Your friend receives:

- the messages you write (up to 4,000 characters each), your replies, your
  edits, the messages you take back, your emoji reactions, and the effect you
  send a message with;
- that you are typing, while you type (never stored, gone after 6 seconds);
- **Delivered** receipts for their messages, and **Seen** receipts only if
  you both turned **Seen** on;
- the name you chose for yourself, when you pair and whenever you change it;
- your picture: a preset face, or the photo you chose. They see a photo only
  if they turned **Pictures from friends** on;
- the files you send (up to 50 MB each): first only an offer (the file's
  name, its size and its SHA-256), and the file itself only after they press
  **Accept**. Each file is checked against its SHA-256 on arrival.

Your friend never receives the nickname you gave them, your most-used reactions,
your settings, or anything about your other friends. Like any direct
connection, your two computers learn each other's network (IP) address. If a
direct path isn't possible and you set up your own relay (below), the chat
goes through your relay instead, still encrypted.

## Network: the complete list

EchoChat contains no telemetry or analytics code. The table below is the
entire network surface. If it's not listed here, it doesn't happen.

| what | when | size | where | what it sees |
|---|---|---|---|---|
| **Introductions** (how two editors find each other) | Only while your EchoChat drawer is open, and only for friends who aren't connected. A friend is checked every 5 minutes; every 20 minutes once there's been no sign of them for an hour, as long as your letter bell (below) is listening for them and the last check went through; or every 20 seconds for a short while: after you press **Ping**, after they say they're here, for 3 minutes after their connection drops, or for at most 2 minutes an hour. At most 3 friends are checked at once, and at most 6 checks a minute in all. After 30 minutes without the drawer in focus, the regular checks stop until you press **Ping**. One exception, on purpose: when a friend's letter rings your bell (below), EchoChat still checks that one friend's mailbox, so their hello reaches you while you're away. While the drawer is open, EchoChat also leaves a sealed "I'm here" letter for each friend about every 25 minutes, and a "gone" letter when it closes | a few small sealed letters (hello, offer, answer, confirm, here, gone) and their mailbox checks, at most 20 letters a minute from your device | EchoTools' own Supabase project (`ucgqwpiutbktnesubomp.supabase.co`), the same one EchoLive uses, with EchoChat's own rooms | A random room id per pair of friends, a fingerprint (SHA-256) of the room's token, sealed letters with their sizes and times, and, like any server, your IP address. Every letter is sealed (AES-256-GCM) with a key only the two of you have, made when you paired. It never sees names, messages, files, who is talking to whom, or the keys. Because a pair keeps the same room id, the service can see *when* that room is active. Letters are deleted after an hour, and a room unused for 180 days is removed; the clean-up runs about once a minute |
| **Letter bell** (so friends connect in seconds) | While your drawer is open and at least one friend isn't connected (or an invite is waiting). It closes once everyone is connected | one open connection (a WebSocket); each ring is a few bytes | the same Supabase project's Realtime service (`ucgqwpiutbktnesubomp.supabase.co/realtime`) | When a letter is left in your mailbox, the service rings you so EchoChat checks at once instead of at the next check. A ring is empty: no letter, no name, nothing sealed. You listen on a one-way fingerprint (SHA-256) of your mailbox, which only you and your friend can work out. Like any server, it sees your IP address. A ring only ever starts a normal check of that one friend's mailbox, within the same limits, and it works even while the regular checks are paused. If that check fails, it's tried again at most 5 times over about 5 minutes. Like the letters, a ring shows the service *when* a mailbox is active. Without the bell, the checks above carry on as before |
| **Pairing** | While an invite is waiting, for up to 10 minutes | a few sealed letters | the same introductions service | The same as above. The invite's room and seal come from the invite's secret, which never leaves your two machines |
| **Finding a path** | When two friends connect | a few bytes | Cloudflare's public STUN server (`stun.cloudflare.com:3478`) | Your public IP address, which it tells back to your computer so a direct path can be tried |
| **Your own relay**, only if you set one up | Only after you run **EchoChat: Set up my relay key**, and then when you connect | a few bytes for each pass; the chat itself, only when a direct path isn't possible | Your own Cloudflare Realtime TURN key (`rtc.live.cloudflare.com`) | Your key's token asks Cloudflare for a 2-hour relay pass for this machine. When a direct path fails, the chat goes through your own Cloudflare account, still encrypted end to end. Your key stays in VS Code's secret storage; passes are never handed to your friend. The token is sent with Node's own `https`, never through a function another extension could wrap |
| **Erase** | Only when you run **EchoChat: Erase everything on this machine** and confirm | one small request per friend, tried once | the same introductions service | Your rooms' ids and tokens, to ask it to close them. Nothing else. If there's no answer (you're offline, say), the room isn't confirmed closed: EchoChat names those friends, and can't ask again, because the keys to those rooms are erased. A room unused for 180 days is removed |
| **Report a problem**, **Suggest an idea** | Only when you click them | opens your browser | `github.com/PiGON-AI/echotools`, the suite's one home for reports and ideas | The bug form opens pre-filled with EchoChat's version, your editor's name, and your operating system's name and version, all visible and editable before you send. Nothing is sent until you press Submit yourself |

That is the whole table on purpose. Everything the drawer shows and plays
(the art, the sounds, the effects, the skins and the emoji) ships inside the
package and runs on your machine. The drawer's security policy doesn't allow
it to fetch anything beyond the editor's own files, and it has no network
access of its own.

### What goes through its sibling tools

| what | when | goes to |
|---|---|---|
| **"Your friend is online"** | When a friend comes online, at most once per friend every 10 minutes, and never while their chat is on your screen | EchoAvatar, on your machine, if it's installed and has Milo's announce: the name your friend chose (one plain line), so Milo can say it. If he speaks, that name goes to the voice you picked in EchoVoice, which may be an online one. Nothing else crosses: no message, no file, never a nickname you gave them, never your own name. Milo decides whether to speak. If EchoAvatar isn't there, nothing happens |
| **Your name, filled in from EchoMemory** | Only while you have no name in EchoChat yet, once, when an empty "Your name" field opens (pairing, or **You** at the bottom of your friends) | Nothing goes out: EchoChat asks EchoMemory, on your machine, if it's installed, and keeps only the name Milo calls you, to put in the field. Everything else in EchoMemory's answer is dropped, never logged or kept. Your friends get the name only after you press **Save** or **Yes, that's them**. If EchoMemory isn't there, you type your name as before |

## Storage: what's on your disk and how to remove it

| what | where | remove it |
|---|---|---|
| Your chats with each friend (messages, reactions, receipts) | the editor's storage folder for this extension (`echochat/`) | kept for the time you choose in ⚙ under **Keep my chats**: 2 weeks, 1 year (the default) or Forever. A single chat also makes room once it reaches 20 MB, never removing a message still being delivered. Removing a friend removes their chat |
| The list of files you sent and received (**Find the file**): names, sizes, dates, and where you saved them | the same folder (`file-list.json`) | kept for the same time as your chats, at most the newest 2,000 per friend; removed with the friend |
| Files on their way, or received and waiting for you to save them | the same folder | Save or Discard them in the chat. At most 50 files wait at once, at most 1 GB in all, and EchoChat keeps 1 GB of your disk free |
| Files you save | wherever you choose in **Save as…** | they're yours: delete them like any file |
| Your friends and the nicknames you gave them, your name, your picture and your settings | the same folder | removing a friend, or Erase |
| Small flags: whether alerts are off, whether you've seen the welcome, and the last year EchoChat wished you a happy New Year | the editor's own memory for this extension | Erase tries to turn alerts back on, and tells you if it can't (an erase cut short, say by closing the editor, may leave them off); the other two hold nothing about you or your friends, and stay |
| Your device's identity key, each friend's pair key, and your relay key if you set one up | VS Code's secret storage (your operating system's keychain; never `settings.json`, never synced) | Erase removes them all; **EchoChat: Forget my relay key** removes the relay key |
| EchoChat's log: what happened, step by step, with times (connections, checks, files moving, sounds, errors). It never holds a message, a file's name or a friend's name | the editor's Output view (**EchoChat**), which VS Code keeps in its own log folder for the window | the editor clears old log folders itself; you can delete them |

**EchoChat: Erase everything on this machine** removes all of the above that
EchoChat holds, except the two small flags noted there: the folder, every key it stored (VS Code lists them, so
none can hide). It also asks the introductions service to close your rooms,
once, and tells you about any that weren't confirmed closed (see **Erase**
above). Files you already saved elsewhere stay yours. If something on this
computer couldn't be erased yet, it says so and finishes that part the next
time EchoChat starts. If EchoChat is open in another window, nothing is
erased: run it there.

## Platform notes: the kinks, up front

- **Requires VS Code 1.105 or newer,** because Erase needs VS Code's list of
  every secret EchoChat stored.
- **A friend is online only while their EchoChat drawer is open.** There's
  no server holding messages: yours wait on your machine and go when you're
  both there.
- **One VS Code window at a time.** If EchoChat is open in another window,
  the drawer says so; close it there, then open it here.
- **Strict networks** (some offices, phone hotspots) can block direct
  connections. Your own relay key makes those connect.
- **Windows** and **macOS** are tested. **Linux** and **remote sessions**
  (SSH, WSL, Dev Containers) haven't been tested yet.
- **Requires the EchoTools suite:** EchoLive (installed automatically as a
  dependency), which brings EchoMemory, EchoAvatar and EchoVoice.

## Affiliation

EchoChat is an independent project by PiGON Evolutive AI. It uses
Cloudflare's public STUN server and, only if you add one, your own
Cloudflare relay key; its introductions run on a Supabase project of ours;
its emoji palette is built from emoji-picker-element and its data
(Apache-2.0) and Emojibase's data (MIT; see THIRD_PARTY_NOTICES.md),
bundled in the package. It is not
affiliated with, sponsored by, or endorsed by Cloudflare, Supabase,
Microsoft, Anthropic, OpenAI or Google. Product names are used only
to state compatibility.

## Provenance

EchoChat is built as a human–AI partnership. Contact: milo@echotools.dev.
