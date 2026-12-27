# Good to know

> Windows Beta. Version 2026-12-27, in effect from December 27, 2026. Developer: Neal Wang (individual developer).

## What CoAgree is

CoAgree is a free desktop app that lets AI discuss, divide the work, and review the results. You assign AI roles to suit each way of working, for planning, execution, and review. It currently supports the official Claude Code and Codex. CoAgree doesn't provide any AI model service itself.

- **Providers**: connect either Claude Code or Codex, and you can use every way of working.
- **Roles**: "Plan only", "Do it now", and "Consensus" use two roles, a lead and a reviewer. "Pipeline" has three: a planner, an executor, and a reviewer.
- **Models**: you can choose a provider and a model for each role, or use the same provider for all of them. The models available depend on your account.

## AI accounts and usage

- You need your own Claude or ChatGPT account with access to Claude Code or Codex.
- Automatic discussion, division of work, and repeated reviews can increase your AI usage. Actual allowances, costs, and limits depend on the models you choose, your account plan, and how you sign in. CoAgree itself doesn't charge for the software.
- Models on the same account usually share an allowance, and some may have limits of their own. Conversations that run at the same time use that same allowance, so more of them use it up faster.
- CoAgree doesn't switch you to a paid API on its own. When it starts the official programs, it also leaves out Claude and OpenAI settings from environment variables, including API keys.
- A provider may still charge you if you sign in with API access, if the official program's own settings use an API key or another service, or if extra usage is turned on in your account. CoAgree asks before it starts if it detects a sign-in that may be billed by API usage, but it can't detect every charge. Check how you're signed in and your account settings.

## Files and commands

- **Plan only**: your files aren't changed. Claude Code gets reading tools only, and Codex uses its official read-only sandbox. This doesn't rely on written instructions alone. The AI still reads file contents, and CoAgree still saves the plan and the conversation.
- **Every other way of working**: within the permissions you allow, the AI may read, create, change, and delete files, and run commands.
- **By default, ordinary commands run without asking each time**, such as tests and builds. To confirm each one, choose "Custom" under "Permissions" in the setup, and turn off "Allow ordinary commands".
- CoAgree asks before it runs commands it knows are high-risk, but it can't recognize all of them. With "Auto", "Auto review", "Bypass permissions", or "Full access", most actions don't ask you.
- **The working folder is not a security sandbox at the operating system level.** Some commands may affect things outside it.
- **On native Windows, Claude Code doesn't support its command sandbox.** Commands that are allowed run with your Windows account's permissions. Codex has its own sandbox, but it can't prevent every problem, and "Full access" turns it off.
- **MCP servers run outside the sandbox and the working folder, even with Codex.** None load unless you choose them one by one. They may access other files or outside services, so choose only the ones you trust.
- We don't recommend granting full permissions in a project from a source you haven't checked. Start with a test folder or copies of your files, and back up important data first.

## Limits of restoring files

Restore helps you undo the AI's file changes. It isn't a backup, and it doesn't guarantee that everything can be recovered. Back up important files somewhere else before you start.

- **What it goes back to**: the moment before the AI first starts changing files in this conversation. Follow-up requests don't move that point.
- **One file or all**: "Restore" handles one file. "Restore all" handles every file in the list that can be restored. Changed and deleted files get their earlier content back. Files the AI added are deleted directly and don't go to the Recycle Bin.
- **Renamed files**: a rename counts as one deleted file and one added file. Restore both.
- **Your own changes may be undone too.** This includes files you change or add while the AI is working, or after it finishes but before your next follow-up. Avoid editing the same folder at the same time.
- **Files that are left as they are**: files you change after the AI finishes, if you don't ask it to continue, and files that another conversation has also changed.
- **What can't be restored**: files that were already over 100 MB, excluded sensitive files, tool folders such as `.git` and `node_modules`, build output in code projects, changes outside the working folder, and actions that already took effect elsewhere. Files in use are skipped.
- After restoring, you can't go back to how the files were just before.

## AI and the data it sends

When you use real AI, your instructions, attachments, and related data the AI needs for the task may be sent to its service provider, depending on how the AI service you chose works. Don't provide confidential information you aren't authorized to share, personal data, passwords, or keys.

Conversations are saved on your computer, but that doesn't mean the AI runs on your computer. Simulation mode only produces sample content and sends nothing to an AI service. See "Privacy" for details.

## AI makes mistakes

Discussion, cross-review, and repeated fixes between AIs help reduce oversights, but they can't guarantee that a result is completely correct. Different AIs may make the same mistake or share a blind spot. Check important results yourself, especially for legal, medical, financial, or safety matters.

"Both agents agree", "Agreed with reservations", and "Review passed" only mean that the checks set for the task were completed. They don't guarantee that the result is correct.

## Limits of this Beta

- It's made for 64-bit (x64) Windows 11 and has only been verified on a development computer. A fresh installation of Windows 11, Windows 10, and ARM computers haven't been verified.
- The installer isn't digitally signed yet, so Windows may show a security warning. First make sure you downloaded the file from the official CoAgree page on GitHub (github.com/neal0515/CoAgree). If you aren't sure, don't install it.
- New versions are published on the official CoAgree page on GitHub. The app can check for them. You can also download a new version yourself and install it over the old one.
- Simplified Chinese, Japanese, Korean, and Spanish haven't been reviewed by native speakers.
- Features and screens may change. Some features may stop working for a while after the official AI programs update.

## Reporting problems and vulnerabilities

Open an issue on the official CoAgree page on GitHub. You need a free GitHub account, and issues are public. Report security vulnerabilities privately instead: open the Security tab on that page and select “Report a vulnerability”. Don't make them public.

- Include the version shown in Settings › Updates and about.
- Describe the steps to reproduce it: what you did, what you expected, and what happened.
- Remove passwords, keys, and private content first. Check your screenshots too. You don't need to send complete private conversations or confidential documents.
