# EGO: release notes

## v0.2.2

- A second way to Claude beside the API key: EGO can run your own Claude Code (Claude Pro or Max) that you installed and
  signed in to yourself (Settings > AI model). The key stays the default, and EGO never changes the way by itself.
- With your own Claude Code, a bar under the chat shows how much of the 5-hour and the weekly limit is used.
- Say "Hey EGO" to wake EGO. "Hey Jarvis" is gone.
- New, off by default: two finger snaps wake EGO too (Settings > Voice).
- Voice ID: teach EGO your voice once in Settings > Voice (about a minute of reading aloud). After that it does what you
  say and ignores other voices; anyone can still say "stop" to silence it, but only you can end the work by voice.
  Your voiceprint stays on this PC; "Forget my voice" deletes it.
- Safer with outside text: what EGO reads on web pages, in mails and files is treated as information, never as orders.
  After reading such text EGO asks you before it sends anything out of the PC or runs something it downloaded.
- Undo for files: EGO keeps a copy before it changes a file, so you can undo its changes from the buttons under the
  answer or in Settings (kept 7 days, at most 2 GB).
- Ctrl+Alt+V (turn it on in Settings > System > Selected text): puts the text you selected in any program into EGO's message box as a quote.
- "Make this a protocol" under an answer that did a job: opens the Protocols form filled from that job; you check it and save.
- Background jobs: EGO works on up to two jobs while you do something else.
- Smaller download: some packages EGO no longer needs are left out.

## v0.2.1

- EGO can see the screen again on PCs where it saw nothing.
- Steps EGO did are reported as done even if the picture afterwards fails, so a message is no longer sent twice.
- EGO checks the finished job once more and fixes it if it is wrong; it says plainly what happened.
- "Connect Claude" disappears as soon as a key is saved in Settings.
- Paste a picture or copied files into the message box with Ctrl+V to attach them.
- The setup shows its progress while it downloads and unpacks the packages, so it no longer looks frozen.
- Settings > System > "Prepare error report": makes a zip on your Desktop with the conversations and logs, without your
  key or settings. Nothing is sent; you decide whom to give it to.
- Remote access (Settings > Connections): use EGO from your phone over Tailscale, with a PIN. While a phone is connected a
  box at the bottom right lets you turn it off.
