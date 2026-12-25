# Security

## Report a vulnerability

Please don't open a public issue. Go to the [Security tab](https://github.com/neal0515/CoAgree/security) and select **Report a vulnerability**. Only you and Neal Wang can see the report.

During the Closed Beta, you can also tell the person who sent you CoAgree, privately.

Include:

- your CoAgree version, shown in Settings › Updates and about
- the steps to reproduce the problem
- what an attacker could do with it

Remove passwords, keys, and private content first. Only the latest version receives security fixes.

## Before you use CoAgree

- Claude Code has no command sandbox on native Windows. A command you allow runs with your Windows account's permissions.
- Don't let the AIs change files in a project you don't trust. **Plan only** is the safer choice.
- Content the AIs read is sent to Anthropic or OpenAI.
- Sensitive files such as `.env` and keys are blocked by file name. CoAgree can't recognize every secret.
