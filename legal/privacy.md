# Privacy

> Windows Beta. Version 2026-12-27, in effect from December 27, 2026. Developer: Neal Wang (individual developer).

**CoAgree has no servers, accounts, telemetry, or usage analytics of its own, and doesn't automatically upload diagnostic data or error reports to the developer.** Conversations are saved on your computer, but real AI runs in the provider's cloud, so data is sent when a task runs, as described below.

## Data stored on your computer

- **Conversations with a working folder**: `.coagree` inside that folder. It holds your requests, conversations, plans, reviews, things you asked it to remember, and file copies used for restoring.
- **Conversations without a folder**: records are in `%APPDATA%\CoAgree\unfiled`. Results and conversation documents are in Documents\CoAgree. You can change where results are saved in Settings.
- **Settings, project list, review templates, notifications, and the last usage figures**: `%APPDATA%\CoAgree`
- **Diagnostic logs**: `%APPDATA%\CoAgree\logs`. Recognizable keys, email addresses, and your user folder name are masked when written, but the logs may still contain other information.
- **Unsent text on the home page**: `%APPDATA%\CoAgree\draft.json`, removed once sent or cleared.
- **Pasted images**: `%APPDATA%\CoAgree\attachments`. Unused images are removed the next time the app opens. Others are removed when the conversation is permanently deleted.
- **A copy of the installer**: `%LOCALAPPDATA%\coagree-updater`
- **Installation record**: the install location and the version of the terms you agreed to, in the Windows registry. Deleted when you remove CoAgree.

Claude Code and Codex also keep their own conversation records on your computer. Those programs decide where and how.

## Deleting your data

Removing CoAgree only deletes the program, its shortcuts, and the installation record. Everything else is kept. To delete it all:

- **First delete your conversations in CoAgree**: you can choose to delete the Claude Code and Codex records too. Only the ones CoAgree created for that conversation are affected. Conversations stay in "Recently deleted" for 30 days. To remove one immediately, choose "Delete permanently" there.
- **Remove CoAgree**: Windows Settings › Apps.
- **Delete the remaining folders**: `%APPDATA%\CoAgree`, `%LOCALAPPDATA%\coagree-updater`, and `.coagree` in each working folder. After you delete `.coagree`, files can no longer be restored.
- **Delete results**: Documents\CoAgree or the location you chose. Keep any files you need first.

## Data that leaves your computer

- **AI providers**: when you use real AI, your instructions, attachments, and related data the AI needs for the task may be sent to its service provider, depending on how the AI service you chose works. That's Anthropic for Claude Code and OpenAI for Codex. Don't provide confidential information you aren't authorized to share, personal data, passwords, or keys.
- **Retention and training**: whether a provider keeps the data, for how long, and whether it's used to improve models depend on its policies, your plan, and your account settings. CoAgree can't make promises on their behalf. Check the provider's privacy settings.
- **The official programs' own statistics**: Claude Code and Codex may send usage statistics and error reports to their provider or its partners on their own. Their own settings control this. CoAgree doesn't change those settings.
- **Account status**: CoAgree uses these official programs to check your sign-in, available models, and usage. They may connect to their provider to do so.
- **Connection checks**: before work starts, after a connection is lost, and when checking status and usage, CoAgree connects directly to the provider you use to see whether it can be reached, then disconnects. It doesn't sign in or send your request or files. The provider can see your IP address, as it does when the official programs connect.
- **Installing for you**: with your consent, winget, which is part of Windows, downloads the official programs from their providers.
- **AI using the network**: when you allow commands or web lookups to use the network, the AI may connect to other websites and services.
- **Links you select**: opened in your default browser.
- **Your extensions**: off by default. When you turn on "Use my skills, MCP and plugins", the official programs load what you installed yourself and its settings, which may include hooks. These may run commands or send data to their own services, so make sure you trust them.
- **MCP results**: CoAgree saves what the MCP tools you chose returned in the conversation record, and gives it to the AI that reviews the work, which may come from another company. Secrets that CoAgree recognizes are hidden and long results are shortened, but not every kind of private data can be recognized.

Simulation mode only produces sample content on your computer. It doesn't send your request or files to an AI service, and it doesn't check your AI accounts automatically. Update checks still take place.

## Update checks

At startup and every 6 hours, CoAgree asks the official CoAgree page on GitHub whether there is a new version. GitHub receives your IP address, but not your requests, files, conversations, or an ID that identifies you. You can turn off automatic checks in Settings › Updates and about.

CoAgree doesn't download or install a new version by itself. New versions are published on the official CoAgree page on GitHub, and you decide whether to update.

## When you contact us

- What you send to Neal Wang, including attachments and your contact details, is seen only by you and Neal Wang. It isn't made public. The privacy policy of the email or messaging service you use also applies.
- This information is used to understand, reproduce, and fix the problem, and to reply to you.
- There is currently no fixed retention period, and nothing is deleted automatically.
- To have it deleted, tell Neal Wang, who will handle it manually.
- Remove passwords, keys, and private content before you send anything.

## What CoAgree doesn't do

- It doesn't read, store, or send your passwords, cookies, or sign-in credentials.
- By default it doesn't give AIs sensitive files such as `.env` or keys. This is based on file names and can't recognize every secret. When commands are allowed, or with high permissions such as "Full access", it can't guarantee that these files are blocked.
- It doesn't provide, download, or collect your extensions or their credentials.

## Interface language

CoAgree reads the system display language on this computer only to choose the interface text. It doesn't send this setting or use it to infer your region, nationality, or eligibility for AI services.
