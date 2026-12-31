# Changelog

## 0.2.0-beta.6 (December 31, 2026)

Open Beta for Windows 11, and now for macOS 13 or later.

**CoAgree for macOS**

- The first public version for Macs with Apple silicon and Intel. It uses the same code and has the same features as the Windows version.
- **It hasn't been tested on a real Mac.** It passes automated tests on virtual Macs with simulated AIs.
- It isn't signed with a Developer ID or notarized by Apple, so macOS blocks it the first time. For updates, it opens the download page.

**Nothing gets overwritten**

- Every run is kept as its own version: V1, V2, and so on. Running a conversation again, with the same or different settings, no longer mixes with or replaces earlier discussions, reviews, and results.
- Open **Run history** next to the title to read any version, compare two, continue from an earlier one, run it again, restore its files, or export it. Looking and comparing don't use your AI allowance.
- Restoring leaves files alone that changed after that version, and tells you how many. It can't undo actions in other services.

**AIs that know where they are**

- Both AIs now know that they're working in CoAgree: their role, who else is involved, what they may change, and what happens next. Your project's `CLAUDE.md` and `AGENTS.md` aren't changed.
- When an AI needs something only you can provide, the task stops and shows its question once. Reply, or let it continue with what it has.

**Fixes**

- An instruction sent just as a task was finishing could be left waiting and never used.
- Closing CoAgree right after a task finished could skip saving part of its record.

**Good to know**

- Conversations from earlier versions become V1 and keep their files. Once you continue one in this version, 0.2.0-beta.5 and earlier can't open it anymore.
- The installer isn't digitally signed, so Windows may show a warning.
- With **Auto** or **Skip prompts**, Claude Code or Codex may change files outside the working folder.
- When you update from 0.2.0-beta.2 or earlier, the app closes and reopens without showing installation progress. Later updates show it.

## 0.2.0-beta.5 (December 30, 2026)

Open Beta for Windows 11. macOS is currently in closed beta, with an open beta release planned soon.

**Fewer interruptions**

- Choose permissions before you start: **Auto** (default), **Ask when needed**, **Skip prompts**, or **Custom**. You can change them while a conversation is running.
- Files and folders you name in your request can be read without asking, even outside the working folder. Places that may hold sign-in details still ask.
- The text of Word documents (`.docx`) you attach or mention is available to both AIs. Pictures and comments in them aren't included.
- Paste a long prompt straight into the request box. Mark it as content to revise only when you want it kept or edited as it is.

**Works like the Claude Code and Codex apps**

- Type **@** to pick a file from the working folder. In a conversation, you can also attach, drop, or paste files.
- Press Up in an empty box to bring back your last message, Esc to interrupt, and Ctrl+/ to see every shortcut.
- An instruction that hasn't been applied yet can be edited or taken back.

**Fixes**

- Interrupting or stopping while Codex was still connecting could leave the task stuck.
- **Allow for this conversation** asked again for every file outside the working folder.
- A conversation could start by reviewing pasted text because of an earlier choice. It now starts with creating unless you choose otherwise for that content.
- The time spent waiting for your answer counted as working time.
- Searches in the activity list didn't say where they looked.
- Deleting a conversation showed an error when its result folder was already gone.

**Known issues**

- The installer isn't digitally signed, so Windows may show a warning.
- With **Auto** or **Skip prompts**, Claude Code or Codex may change files outside the working folder.
- When you update from 0.2.0-beta.2 or earlier, the app closes and reopens without showing installation progress. Later updates show it.

## 0.2.0-beta.4 (December 29, 2026)

Open Beta for Windows 11. macOS is currently in closed beta, with an open beta release planned soon.

**Fixes: a steadier connection to Claude Code and Codex**

- On a slow connection, or when IPv6 didn't work, an AI could show as offline although it could be reached. Conversations could pause because of this.
- After a short interruption, an AI could stay **Offline** or on **Could not check** until you selected **Check again**. CoAgree now checks again by itself, and also when your network returns, your PC wakes up, or you come back to the window.
- If signing in took too long or ended with an error, the status could stay at **Not signed in** although the sign-in had worked.

**Known issues**

- The installer isn't digitally signed, so Windows may show a warning.
- When you update from 0.2.0-beta.2 or earlier, the app closes and reopens without showing installation progress. Later updates show it.

## 0.2.0-beta.3 (December 28, 2026)

Open Beta for Windows 11. macOS is currently in closed beta, with an open beta release planned soon.

**Agree first, then divide the work**

- Consensus can hand the agreed plan to Pipeline in the same conversation. The plan is kept word for word, and nothing needs to be copied.
- After Plan only, choose whether the same two AIs or Pipeline carries out the plan.
- Pipeline can start from your own plan. A complete plan is used as it is and split into steps.

**A suggested way to work**

- CoAgree suggests a mode and says why. You can always choose another one.
- If its rules can't tell, selecting **Next** asks a light model of your AI once. Only the text of your request is sent. You can skip it.

**Fixes**

- In a small window, notices could cover the **Next** button.
- Dialogs with a text box weren't ready to type in when they opened, and the one for pasting a plan wasn't centered.
- After Plan only, when the same two AIs carried out the plan, they could treat it as out of scope and remove the result.
- What's new in an update keeps its headings and lists.
- Updates after this one show the installation progress, then reopen the app.
- The output of a Claude Code background session was unreadable.
- Reading a file with a name such as `press-release.md` could ask for confirmation as if it were publishing something.
- In Pipeline, the title briefly said the first review was a repeat review.
- A finished task could stop and ask you to confirm how the work was done, which nobody can check afterwards. The AIs now only set conditions that the result can show.

**Known issues**

- The installer isn't digitally signed, so Windows may show a warning.
- When you update from 0.2.0-beta.2 or earlier, the app closes and reopens without showing installation progress. Later updates show it.

## 0.2.0-beta.2 (December 27, 2026)

**MCP servers: more control, less context**

- Choose MCP servers one by one for each conversation, and revoke them at any time. None load by default, and CoAgree asks again if a server's settings change.
- Conversations from 0.2.0-beta.1 load no MCP servers until you choose them. The old single switch doesn't carry over.
- The reviewer now sees what each MCP tool actually returned, so it can check the sources. Passwords, keys, and personal data that CoAgree recognizes are hidden first.
- Claude Code loads MCP tool descriptions only when it needs them, so they take up less of the conversation.
- The app now says plainly that MCP servers run outside the sandbox and can reach beyond the working folder. The notice and privacy text explain it too.

**Fixes**

- With a request in another language, reviewers could mistake CoAgree's own notes for part of the plan and keep sending it back.
- Reviews could come back in Chinese. CoAgree now asks the AI to rewrite them once, which uses one extra call.
- In Pipeline, a plan that went against the request was often treated as a mistake in the result.
- The AI doing the work could hand in an incomplete report, which cost extra time and sometimes stopped the task even though the files were correct.
- Starting a conversation could take several seconds while the disk was busy. It now opens as soon as your request is saved.
- The discussion moves smoothly to new messages instead of jumping.

**Known issues**

- The installer isn't digitally signed, so Windows may show a warning.
- CoAgree can't tell when an MCP server's program changes while its settings stay the same.
- Installation hasn't been tested on a clean Windows 11 PC yet.

## 0.2.0-beta.1 (December 26, 2026)

The first Public Beta, for Windows 11.

**What you can do**

- Work in four ways: Plan only, Do it now, Consensus, and Pipeline
- Combine Claude Code and Codex, or two models from the same company
- Add your own review items, and have failed items fixed and checked again
- Compare and restore file changes
- Run several conversations at a time, and continue them after a restart
- See your usage and set limits
- See your history and results offline, and continue safely after the network drops
- Use the app and the installer in six languages, with light and dark themes
- Check for new versions inside the app
- Read an illustrated guide in English or Traditional Chinese, or give the AI-ready guide to your own AI assistant

**Known issues**

- The installer isn't digitally signed, so Windows may show a warning.
- Updating inside the app hasn't been tested with a public release yet.
- Installation hasn't been tested on a clean Windows 11 PC yet.
