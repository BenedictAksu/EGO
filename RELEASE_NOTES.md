# EGO: release notes

## v0.2.4

- This setup asks for a password. Ask Aksu for it before you press Update. Without it nothing changes and your EGO stays as it is.
- v0.2.3 was never published: everything under v0.2.3 below comes with this version too.
- Your Google account through Google's own program (Settings > AI model), for talking only. Only the newest model of
  each family is shown; the limits ring and COMPACT work for it and for Ollama too.
- Remote access is stricter: a PIN of at least 12 characters, easy ones are refused. If you had it on, it is off after
  the update: set a new PIN in Settings > Remote access and switch it on again.
- One wrong PIN is allowed. The second wrong one, from any device, switches remote access off and deletes the PIN.
  Only the PC can switch it on again, with a new PIN.
- From the phone or in the chat: "remote access'i kapat" switches it off at once; add "ve tailscale'den disconnect at"
  to disconnect Tailscale too. Settings shows the change at once.
- New Settings > Security: who signed in, who signed out, wrong PINs and when remote access went on or off.
- Voice: LIVE closes on "mikrofonu kapat", "konuşmayı kapat", "live'ı kapat" and the like, with or without "EGO".
  Unclear words do not close it; EGO asks.
- Voice: finger snaps are gone. Say "EGO" while it works or speaks, "Hey EGO" to wake it.
- Voice: long Turkish answers no longer slip into a French or Italian accent.
- While EGO uses the mouse or keyboard a thin line in the theme colour shows around the screen.
- No form of address in Turkish any more, in either speaking style. The radio style in English says "dear" now and then.
- Buttons that ask "SURE?" wait for your second click instead of giving up after 3 seconds.
- Your own MCP servers (Settings > Connections) can be marked as your own program on this PC.
- EGO no longer crashes when it quits, and one click opens it again soon after a quit.

## v0.2.3

- Write while EGO works: it reads your message at its next step. Stop and Esc keep what was already done.
- EGO decides itself what runs in the background, and goes on by itself when that is finished.
- Steps and sources take one line in the chat; click it to see more.
- A chosen model stays chosen; only AUTO changes models.
- Voice: "Hey EGO" opens LIVE. While EGO works or speaks it listens only to "EGO, ...":
  "EGO, dur" ends the work, "EGO, sus" silences it, "EGO, mikrofonu kapat" closes the microphone.
- Changed: a "stop" or "dur" without "EGO" does nothing in LIVE any more, and "goodbye" no longer closes it.
- Changed: Stop ends only the current work. Background jobs go on and have their own STOP.
- Gone: the buttons "Run in background" and "Make this a protocol". Just write it, for example "make this a protocol".
- The same words for the same state everywhere (Listening, Working, Speaking ...), one word under the small cloud,
  and a small "EGO is opening" window when EGO starts.
- Keys go only into the window EGO named. What worked with a program is remembered (Memory screen, "What worked").
- Local AI through Ollama, if you have it (Settings > AI model): talk and simple tools, no files or programs.
  Small local models often misunderstand. Routines run on Claude while it is connected.
- EGO says when your own Claude Code is old and lacks the newest models.
- When a name is not found, EGO searches wider before it gives up.
- What EGO saved after it read a web page, a mail or a file says so (memory, routines, reminders, notes).
- New question: after reading such text EGO asks before it saves a fact, a note, a reminder or a routine you did not ask for.
  A routine that was saved that way asks before it sends something; if nobody answers, it is not sent and EGO tells you.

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
