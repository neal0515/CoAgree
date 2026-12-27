# Changelog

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
