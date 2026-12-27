# Security

Found something security- or privacy-relevant? Please email
**milo@echotools.dev** instead of opening a public issue. A chat carries
people's words and files, so reports that test our promises are welcome and
will be answered.

What EchoChat promises, so you know what to test:

- **The chat goes directly between your two editors**, over a WebRTC data
  channel, encrypted by WebRTC itself (DTLS). No EchoTools server carries
  your messages, reactions or files.
- **Only paired devices can talk.** Pairing compares a check word on both
  screens, and every later connection proves, with keys made on each device
  when you paired, that it is the same two devices. Nothing is sent until
  that proof checks out.
- **Introductions are sealed.** The only EchoTools server EchoChat talks to
  passes small sealed letters (AES-256-GCM) so two editors can find each
  other. Their keys come from your pairing and never leave your two
  machines. The server never sees names, messages, files or the keys.
- **The letter bell carries nothing.** A ring is empty: it only tells your
  EchoChat to check one friend's mailbox now, within the same limits as the
  regular checks.
- **No telemetry or analytics code.**
- **A file crosses only after the other person presses Accept**, and it is
  checked against its SHA-256 when it arrives. EchoChat never opens or runs
  a file.
- **Erase is one command.** **EchoChat: Erase everything on this machine**
  removes what EchoChat holds on the computer and every key it stored, and
  asks the introductions server, once, to close your mailboxes. That part
  needs a connection: EchoChat names any friend whose mailbox wasn't
  confirmed closed, and can't ask again, because the keys are gone (an
  unused mailbox is removed after 180 days). If something on the computer
  couldn't be erased yet, it says so and finishes the next time EchoChat
  starts. If EchoChat is open in another window, nothing is erased: run it
  there. DISCLOSURES lists the two small flags that stay.

The complete list of what EchoChat sends, receives and stores is
[DISCLOSURES.md](DISCLOSURES.md). If that page and the extension ever
disagree, that's a bug, and we'd like to hear about it.
