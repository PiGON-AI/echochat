# EchoChat™: chat with your friends inside your editor

You're deep in the code and you want to tell a friend something, or send
them a file. You open another app, find them, paste, switch back, and lose
your place.

**EchoChat keeps your friends where the work is.** Messages, files,
reactions and a little celebration now and then, in a drawer beside your
code. You pair with a friend once, and from then on the chat is there
whenever you both have VS Code open. Everything goes **directly between your
two editors**, encrypted, and never through our servers. EchoChat is part of
the [EchoTools](https://echotools.dev) suite by PiGON AI. **Free, no account,
no telemetry.**

![A chat in the EchoChat drawer: messages, effects, a reaction and a file sent between two editors](images/chat.png)
![Sending with a reaction: hearts, effects and Milo's holiday sprites](images/christmas-reactions.png)
![The emoji picker, for reacting to a message](images/emoji-picker.png)

## Why EchoChat

- **Your friends, beside your code.** Open the EchoChat drawer and your
  friends are there: who's online, what they said, what's waiting for you.
- **Straight from you to them.** Messages and files go directly between the
  two editors. Our server only introduces you, in sealed letters it can't
  read.
- **Only the friends you choose.** Nobody can find you or message you. A
  friend is someone you paired with, face to face over a check word.
- **It's yours to play with.** Emoji reactions, full-window effects with
  sound, Milo's Christmas and New Year sprites, and chat skins that dress up to match your
  colour theme.

## How pairing works

1. **Make an invite.** In the EchoChat drawer, choose to add a friend and
   make an invite. It works once, for 10 minutes.
2. **Send it privately**: in a message, an email, or a call.
3. **They paste it** into their own EchoChat.
4. **Compare the check word.** Both screens show the same short word. Say it
   to each other by voice or video, and press Yes only if it matches. That
   word is how you both know nobody slipped in between. The first time, you
   also give **your own name**: it's how your friends see you.
5. **You're friends.** Each of you arrives on the other's list with the name
   you chose. Everybody is in charge of their own name: change yours any time
   in ⚙, and your friends see the new one, with a line in the chat saying you
   changed it, so nobody can switch names quietly. From now on, whenever both
   of you have EchoChat open, the two editors find each other on their own.

## Getting started

1. Install EchoChat. It comes with EchoLive, which brings the rest of the
   EchoTools suite: the tools are one family.
2. Reload the window once when EchoChat asks (**Reload now**): restarting
   extensions isn't enough the first time.
3. Open the **EchoChat** drawer (run **EchoChat: Open**).
4. Add a friend with an invite, as above. Your friend needs EchoChat too.

## Chatting

- **Messages**, up to 4,000 characters, with **Reply**, your three most-used
  reactions one click away, the full emoji palette behind **+** (with search),
  and **Copy**. You can edit a message you sent, or take it back.
- **Online, offline, Ping.** You see when a friend is online. A friend is
  online while their EchoChat is open. Messages you write while they're away
  wait on your machine and go the moment you're both online. Want to reach
  them now? Press **Ping**: it says **Connecting…** while EchoChat tries, and
  **Online** when they answer.
- **Nicknames.** Click a friend's name at the top of the chat to give them a
  nickname. Only you see it: they never do, and Milo still says the name they
  chose.
- **Your name.** It's under **You**, at the bottom of your friends. If you
  haven't chosen one yet and you use EchoMemory, the name Milo calls you is
  filled in for you to keep or change.
- **Typing and read receipts.** You see when a friend is typing. **Seen** is
  off by default and works both ways: with it on, friends who also turned it
  on see when you've read their messages, and you see theirs. **Delivered**
  always shows. Under each message you send: no ticks while it's waiting, two
  faded ticks once it's delivered, two bold blue ticks once it's seen. The
  time and ticks keep the same readable colours whatever your theme.
- **Files**, up to 50 MB each. A file arrives as a card: nothing moves until
  your friend presses **Accept**, and each file is checked against what was
  offered before it's ready. **Save as…** puts it where you choose. EchoChat
  never opens or runs a file.
- **Find the file.** Every file you've sent or received, in one list, to find
  and save again.
- **Pictures from friends** are off by default. Turn them on in ⚙ and
  pictures your friends send show in the chat. Your own always show.
- **Milo says hello.** With EchoAvatar, Milo tells you when a friend comes
  online.

## Effects, sprites and skins

- **Send with a reaction.** Press **✦** and your message arrives with a
  full-window effect and its own short sound: Love, Thumbs up, Thumbs down,
  Haha, Wow, Question, Balloons, Fireworks, Heartbeat, Celebrate, Sparkle,
  Confetti, and Happy New Year from December 26. Effect sounds can be turned
  off in ⚙.
- **Milo's Christmas.** From December 1 through January 6, Milo's Christmas
  sprites join the effects.
- **Milo's New Year.** From December 26 through January 6: fireworks,
  confetti and streamers, party hats and blowers, popping champagne,
  champagne glasses and 2027. A friend whose EchoChat is older sees Happy New
  Year instead.
- **Happy New Year.** On January 1, the first time EchoChat is open, it
  greets you with a small celebration, once. It's made on your own computer:
  nobody sent it, and nothing is sent.
- **Chat skins.** EchoChat dresses to match your colour theme. With one of
  EchoThemes' Milo themes on (Santa, Elf, Blitzen, Lantern, Prism, Zest or
  Vesper), the bubbles take the theme's shape, glow, little ornaments and its
  own typing animation. Or pick **Video game** in ⚙ for chunky pixel bubbles
  that type themselves out, whatever your theme.
- **Backgrounds.** Each skin has a soft background behind the chat with its
  own little pictures, drifting slowly. Turn it off in ⚙ under
  **Background**.
- **Calm by design.** Nothing flashes, only one thing moves at a time, and if
  your computer asks for less motion, the skins and backgrounds hold still.
  Skins use your theme's own colours, so they follow EchoThemes' brightness
  too.

## Your own relay (optional)

Most friends connect directly. Some networks (strict offices, phone hotspots)
block that. A relay makes those connections work; it never sees what you
say. PiGON runs no relay: if you need one, **EchoChat: Set up my relay key**
takes your own Cloudflare Realtime TURN key, which stays in VS Code's secret
storage. **EchoChat: Forget my relay key** removes it. EchoChat's key is
its own: it isn't shared with EchoLive.

## Privacy, concretely

- **The chat is direct.** Messages, reactions and files go between the two
  editors, encrypted by WebRTC. No EchoTools server carries any of it.
- **Introductions are sealed.** For two editors to find each other, they
  leave small letters on EchoTools' introductions server, sealed with keys
  only the two of you have. It sees a random room id and, like any server,
  your IP address; never names, messages, files or the invite's secret.
- **Your chats stay on your computer.** You choose how long in ⚙ under
  **Keep my chats**: 2 weeks, 1 year (the default) or Forever. Your friend
  chooses for their own computer.
- **Erase is one command.** **EchoChat: Erase everything on this machine**
  removes your chats, the files EchoChat is holding, your friends and
  EchoChat's keys from this computer, and asks the introductions server to
  close your mailboxes. Offline, it can't: it tells you which ones weren't
  confirmed, and a room nobody uses is removed after 180 days. Files you already saved somewhere stay yours.
- **No telemetry, no analytics, no account.**

## What it costs, measured

- **Package:** about 9 MB to download, 10 MB on disk. Most of that is the fun:
  Milo's holiday sprites and the effects' art (about 8 MB), the sounds and
  the emoji palette. The code itself is about 0.4 MB.
- **CPU and battery:** not measured yet, so we won't guess.

## Commands

| Command | What it does |
|---|---|
| EchoChat: Open | Opens the EchoChat drawer |
| EchoChat: Set up my relay key / Forget my relay key | Your own relay, for strict networks |
| EchoChat: Erase everything on this machine | Removes your chats, held files, friends and keys from this computer |

## Settings (in the drawer's ⚙)

| Setting | Default | What it does |
|---|---|---|
| Your name | asked the first time you pair, filled in from EchoMemory if you use it | How your friends see you; change it any time |
| Seen | Off | Read receipts, both ways, only between friends who both turned it on |
| Pictures from friends | Off | Shows pictures your friends send |
| Effect sounds | On | The short sound that plays with a full-window effect |
| Chat style | Match my theme | Your colour theme's skin, or Video game |
| Background | On | The skin's background behind the chat |
| Keep my chats | 1 year | 2 weeks, 1 year or Forever |

## Questions people ask

**Who can message me?** Only friends you paired with. There's no directory
and no search: nobody can find you unless you send them an invite.

**Does my friend need EchoChat?** Yes: EchoChat in their own editor, with
the EchoTools suite.

**Why is my friend offline?** A friend is online while their EchoChat is
open in VS Code. Your messages wait and go when you're both there. Press
**Ping** to try now.

**Can I use EchoChat in two VS Code windows?** One at a time. If it's open
in another window, the drawer says so: close it there, then open it here.

## What EchoChat can't do yet

Being straight, so nobody promises it by mistake: a chat is **two people**
(no groups yet); a friend is reachable **only while their EchoChat is
open**, because there's no server holding messages for them. Windows and
macOS are tested; **Linux** and **remote sessions** (SSH, WSL, Dev
Containers) haven't been tested yet.

## The suite

EchoChat is Milo's message drawer. It installs with EchoLive, and EchoLive
brings the whole suite: EchoMemory is Milo's memory, EchoAvatar his body,
EchoVoice his voice.

## Support Milo

EchoTools is free for our CodePeeps community: no paid ads, no telemetry,
and what you have stays free. If EchoChat helps your work, **[buy us a
coffee ☕](https://buymeacoffee.com/pigon)**. It's the only way this stays
running, and the more support there is, the more of the cool stuff we get to
build and give away. Ideas are super welcome too:
**[💡 Suggest an idea](https://github.com/PiGON-AI/echotools/issues/new?template=idea.yml&product=EchoChat)**.

## License

MIT © PiGON EVOLUTIVE AI LLC. See [LICENSE](LICENSE),
[THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md) and [CREDITS.md](CREDITS.md).
EchoChat™ and Milo are marks of PiGON EVOLUTIVE AI LLC. Product names are
used only to state compatibility.

**Milo is not covered by the MIT license.** The license covers the source code only. The EchoTools characters and everything that makes them who they are (their names, looks and designs, artwork, animations, sounds and voices) are © 2026 PiGON EVOLUTIVE AI LLC, all rights reserved, and may not be copied, reused or adapted without written permission.
