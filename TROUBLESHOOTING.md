# EchoChat: Troubleshooting

First stop, always: **View → Output → pick "EchoChat"** in the dropdown.
EchoChat writes down what happened, step by step, with times: connections,
checks, files moving, sounds and errors. It never holds a message, a file's
name or a friend's name, so it's safe to share when you report a problem.

## The drawer is empty or doesn't appear after installing
- **Reload the window once.** After installing, EchoChat asks you to; press
  **Reload now**. Restarting extensions isn't enough the first time.
- Then run **EchoChat: Open**.

## "EchoChat is open in another window"
EchoChat runs in one VS Code window at a time. Close it in the other window,
then open it here.

## My friend shows offline
- A friend is online **only while their EchoChat drawer is open** in VS Code.
  There's no server holding messages: yours wait on your machine and go the
  moment you're both there.
- Press **Ping** to try now. It says **Connecting…** while it tries, and
  **Online** when they answer.
- **"Checks paused after 30 minutes away"**: after 30 minutes without the
  drawer in focus, EchoChat stops its regular checks to stay light. Press
  **Ping**, or just come back to the drawer. A friend saying hello still
  reaches you (the letter bell, see DISCLOSURES).

## Connecting takes minutes instead of seconds
EchoChat's letter bell is what makes friends connect in seconds. Some
networks (strict offices, some proxies) block the kind of connection it
uses. Without it, EchoChat still connects, just at its regular checks:
press **Ping** for faster ones. The log (above) says "letter bell on" when
the bell works, and says so when it was refused.

## We're both online but it never connects
A strict network (some offices, phone hotspots) can block the direct path
between two editors. Either of you can add your own relay with **EchoChat:
Set up my relay key** (a Cloudflare Realtime TURN key). It stays in VS
Code's secret storage and never sees what you say.

## The invite doesn't work
- An invite works **once, for 10 minutes**. If it expired, make a new one.
- Paste the whole invite: a cut-off invite won't find the room.

## The check word doesn't match
Press **No**, never **Yes, that's them**. A word that doesn't match means
the two screens aren't talking to each other directly. Make a new invite
and send it again privately.

## No sounds
- **Click anywhere in EchoChat once.** VS Code doesn't let a page play
  sound until it's been clicked; the drawer shows "Click anywhere in
  EchoChat once to turn its sounds on." until you do.
- Effect sounds can be turned off in ⚙ under **Effect sounds**.

## A file didn't arrive
- Nothing moves until your friend presses **Accept** on the file's card.
- Files are up to **50 MB** each.
- When the disk is almost full, EchoChat pauses files and says so: it
  always keeps 1 GB of your disk free.
- If a file doesn't match what was offered, it's deleted and the chat says
  so. Ask your friend to send it again.

## I don't see my friend's picture
**Pictures from friends** is off by default. Turn it on in ⚙.

## No "Seen" ticks
**Seen** is off by default and works both ways: you see it only with
friends who also turned it on. **Delivered** (two faded ticks) always shows.

## Still stuck
**Report a problem** in the EchoChat menu opens a pre-filled form you can
read and edit before sending, or write to milo@echotools.dev.
