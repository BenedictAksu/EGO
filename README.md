# EGO

**Built by Aksu.** A personal assistant for Windows that does things: it runs commands, works with your files and programs, uses the mouse and keyboard, has a browser of its own, searches the web, keeps reminders and tasks, and can listen and speak.

This is version 0.2, a first trial: things can go wrong. Tell Aksu what you noticed. *(Türkçe: `README.tr.md`)*

## What you need
- Windows 10 or 11 (64 bit), about 3.3 GB of free disk, internet (the setup downloads about 2.3 GB). No graphics card needed; without one, understanding speech takes a few seconds longer.
- **One of two ways to Claude.** EGO itself is free.
  - **Your own Anthropic API key** (the default): every request is billed **to you** by Anthropic.
  - **Your own Claude Code**, if you have Claude Pro or Max: EGO runs the Claude Code that you installed and signed in to yourself. Usage counts against your own plan. EGO offers no claude.ai sign-in and never reads, saves or passes on your login. Using this way means Anthropic's terms apply.

## Set it up
1. Get `EGO_Setup.exe` from the [releases page](https://github.com/BenedictAksu/EGO/releases/latest) and double-click it. Windows may say **"Windows protected your PC"**, because this file has no paid signature. If you got the file from that page or from Aksu directly: *More info*, then *Run anyway*. If not, do not run it.
2. The setup asks for a **password**: Aksu gives it to you. Then follow the setup. No administrator rights are needed. A download that breaks off goes on where it stopped; if it was stopped, start the setup again.
3. Start EGO and press **Connect Claude**: open Anthropic's page, make a key there (it wants an account and some credit), paste it. EGO tests it.
   Or, for your own Claude Code: install it from [Anthropic's page](https://code.claude.com/docs/en/setup), run `claude auth login` in a terminal, then choose a model under *My Claude Code* in Settings > AI model.
4. With a key: **set a monthly limit** when EGO asks. It then stops at that amount (its own estimate). On Anthropic's page you can set a limit too; that one is exact.
5. Want to hear EGO? Switch "Spoken replies" on. "Hey EGO" wakes it. Speak any language: EGO answers in it, aloud in 31 languages and in writing in every other.

Closing the window does not end EGO: it waits beside the clock at the bottom right. Right-click its icon there and choose *Close EGO*.

## A newer version
Once a day EGO asks GitHub whether a newer version is out. If so, a window shows what changed, with **Update** and **Close**. Nothing is downloaded before you press Update; then EGO fetches the setup, checks it and starts it; the setup asks for the password from Aksu again. Or double-click the new `EGO_Setup.exe`; do not uninstall first. It goes over the old one: settings, key, chats and notes stay, and only what is new is downloaded.

## Remove it
Windows Settings > Apps > Installed apps > EGO > Uninstall. It asks whether to keep your notes, chats and settings; if you keep them, they stay in EGO's folder (usually `%LOCALAPPDATA%\Programs\EGO`), with your API key in `ego_config.json`.

## The five questions
EGO works on its own, but asks you before it does one of these, also when it clicks in a program or on a page:
**deleting · installing or downloading · sending a message · buying · changing a system setting.**
After it has read a web page, a mail or a downloaded file it also asks before it saves a fact, a note, a reminder or a routine you did not ask for. If you named the exact message, program or setting yourself, that is your yes. Deleting and buying are always asked. These checks are done by an AI and can be wrong: keep backups, and do not leave EGO alone with things you cannot lose. The Stop button ends what EGO is doing at once. A job in the background goes on (EGO says so) and has its own STOP; closing EGO ends everything.

## What leaves your PC
- **To Anthropic:** what you write or say (as text), the conversation, facts you let EGO remember, and whatever EGO reads for a job: files, web pages, command results, pictures of the screen when it looks (camera only if you switch it on).
- **Local AI (Ollama), only if you choose such a model:** the conversation goes to the Ollama program on your PC instead of to Anthropic. It can talk and use a few simple tools, no files or programs. Routines still go to Claude while your key or your Claude Code is connected.
- **Elsewhere:** once a day a question to GitHub whether a newer EGO is out (nothing about you goes with it); your IP address to ip-api.com once at the start, for the place and the weather; weather, prices and news from public services; web pages EGO opens. Gmail only if you connect it.
- **Stays here:** your voice (speech is recognised and made on this PC), your key (`ego_config.json`, not encrypted: give this file to nobody), conversations, notes and lists (`runtime`).

EGO's browser keeps its own profile in `runtime/browser`. Sign in there only where EGO may act for you.

## Licences
EGO's own code is not public, all rights reserved. `LICENSES.md` lists everything EGO uses. **The voice (Supertonic 3) has rules for its use that also bind you; they are in that file.**
EGO is not made by or connected to Anthropic. "Claude" is a trademark of Anthropic.
