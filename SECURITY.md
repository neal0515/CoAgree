# Security

## Report a vulnerability

Please don't open a public issue. Go to the [Security tab](https://github.com/neal0515/CoAgree/security) and select **Report a vulnerability**. Only you and Neal Wang can see the report.

Include:

- your CoAgree version, shown in Settings › Updates and about
- the steps to reproduce the problem
- what an attacker could do with it

Remove passwords, keys, and private content first. Only the latest version receives security fixes.

## Before you use CoAgree

- Claude Code has no command sandbox on native Windows. A command you allow runs with your Windows account's permissions.
- Don't let the AIs change files in a project you don't trust. **Plan only** is the safer choice.
- MCP servers run with your account's permissions. The Claude Code and Codex sandboxes don't limit them, and CoAgree doesn't isolate them. They may reach other files, system resources, and the network. Choose only servers you trust.
- MCP servers load only after you choose them for a conversation. CoAgree asks again if a server's settings change, but it can't tell when the server's own program changes.
- What an MCP tool returns is saved with the conversation and given to the reviewing AI, which may come from another company. Secrets and personal data that CoAgree recognizes are hidden first.
- Content the AIs read is sent to Anthropic or OpenAI.
- Sensitive files such as `.env` and keys are blocked by file name. CoAgree can't recognize every secret.
