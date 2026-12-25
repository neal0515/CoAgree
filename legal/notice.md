# Good to know

> Windows Beta. Version 2026-12-25, in effect from December 25, 2026. Developer: Neal Wang (individual developer).

## What CoAgree is

CoAgree is a free desktop app. It lets AI discuss, divide the work, and review the results. Each conversation uses two AIs. It operates the official Claude Code and Codex programs on your computer and doesn't provide any AI itself.

## AI accounts and usage

- You need your own Claude or ChatGPT account with access to Claude Code or Codex. One of them is enough to start.
- Both AIs use your subscription's allowance, usually more than a single AI would.
- When both roles use an account from the same company, they share one allowance.
- CoAgree is free and never switches you to a paid API. If you sign in with API access yourself, that company charges you.

## Files and commands

- In every mode except "Plan only", the AIs can read, create, change, and delete files in the folder you choose, and can run commands.
- **On native Windows, Claude Code doesn't support its command sandbox.** Commands you allow may run with your Windows account's permissions and affect things outside the working folder.
- Start with a test folder, and check what will happen before you approve it.
- Don't allow commands in projects from sources you don't trust.

## Risks when restoring files

- "Restore" and "Restore all" return files to how they were before the conversation started. **Changes you made yourself while the AIs were working may be undone too.**
- Back up your files before you start, and avoid editing files the AIs are working on.
- Not every change can be restored. Examples are files over 100 MB, excluded sensitive files, and changes outside the working folder.

## AIs make mistakes

Two AIs checking each other can catch more, but it doesn't guarantee correct results. Both can be wrong. Check important content yourself, especially for legal, medical, financial, or safety matters.

## Limits of this Beta

- It has only been verified on 64-bit Windows 11.
- The installer isn't digitally signed yet, so Windows may show a security warning. First make sure Neal Wang gave you the file directly. If you aren't sure, don't install it.
- No updates are published during the Closed Beta. Neal Wang gives you new versions directly. After the public release, you can update with one click in Settings › Updates and about.
- Simplified Chinese, Japanese, Korean, and Spanish haven't been reviewed by native speakers.
- Features and screens may change. Some features may stop working for a while after the official AI programs update.

## Reporting problems and vulnerabilities

During the Closed Beta, reply to the person who gave you this version. You don't need a GitHub account. The public issue page opens with the public release.

Report security vulnerabilities privately in the same way. Don't make them public.

- Include the version shown in Settings › Updates and about.
- Describe the steps to reproduce it: what you did, what you expected, and what happened.
- Remove passwords, keys, and private content first. Check your screenshots too.
