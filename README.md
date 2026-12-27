<div align="center">

<br />

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/logo-dark.svg" />
  <img src="images/logo.svg" width="200" alt="CoAgree" />
</picture>

<h3>Let AI discuss, divide the work, and review the results.</h3>

<p>Choose who plans, who does the work, and who reviews. You stay in charge.</p>

<p><b>Free to use. Closed source.</b></p>

<p>
  <a href="#what-you-need"><img src="images/badge-windows.svg" height="20" alt="Windows 11, 64-bit" /></a>
  <a href="https://github.com/neal0515/CoAgree/releases/tag/v0.2.0-beta.2"><img src="https://img.shields.io/github/v/release/neal0515/CoAgree?include_prereleases&label=beta&style=flat&labelColor=EAF2F6&color=C2552B" height="20" alt="Latest beta version" /></a>
  <a href="#license"><img src="images/badge-free.svg" height="20" alt="Free to use" /></a>
  <a href="#status"><img src="images/badge-macos.svg" height="20" alt="macOS version in development" /></a>
  <a href="https://github.com/neal0515/CoAgree/releases"><img src="https://img.shields.io/github/downloads/neal0515/CoAgree/total?label=downloads&style=flat&labelColor=EAF2F6&color=336B7B" height="20" alt="Downloads of all releases" /></a>
  <a href="https://github.com/neal0515/CoAgree"><img src="https://img.shields.io/github/stars/neal0515/CoAgree?label=stars&style=flat&labelColor=EAF2F6&color=336B7B" height="20" alt="Stars" /></a>
</p>

<p>
  <a href="https://github.com/neal0515/CoAgree/releases/download/v0.2.0-beta.2/CoAgree-Windows-v0.2.0-beta.2.zip"><img src="images/download.svg" height="52" alt="Download for Windows" /></a>
  <br />
  <sub>You don't need a GitHub account.</sub>
</p>

<p>
  <a href="docs/CoAgree-User-Guide-EN.pdf">User guide (PDF)</a>
  &nbsp;·&nbsp;
  <a href="COAGREE_GUIDE.md">Guide for AI assistants</a>
  &nbsp;·&nbsp;
  <a href="#get-started">Get started</a>
  &nbsp;·&nbsp;
  <a href="CHANGELOG.md">Changelog</a>
  &nbsp;·&nbsp;
  <a href="#report-a-problem">Report a problem</a>
</p>

<br />

<a href="https://youtu.be/vHyoDLWhTA4"><img src="images/video.png" width="920" alt="Watch the CoAgree introduction video, 2 minutes 27 seconds" /></a>
<p><sub><a href="https://youtu.be/vHyoDLWhTA4">Watch the introduction on YouTube</a> (2:27, English captions)</sub></p>

</div>

<br />

CoAgree puts Claude Code and Codex on the same task. These are the AI agents from the makers of Claude and ChatGPT, and they can work with the files on your PC. You don't need a terminal. The video shows a real task from start to finish, and when to use each of the four ways to work. If the AIs can't settle something, they stop and ask you.

Prefer reading? The [user guide](docs/CoAgree-User-Guide-EN.pdf) walks you through it with pictures.

## Get started

1. **[Download CoAgree for Windows](https://github.com/neal0515/CoAgree/releases/download/v0.2.0-beta.2/CoAgree-Windows-v0.2.0-beta.2.zip)** and extract the ZIP. You don't need a GitHub account.
2. **Run `CoAgree-Setup.exe`** and follow the steps.
3. **Open CoAgree.** It looks for Claude Code and Codex on your PC.
   - **Already signed in to one of them?** It shows **Ready**. You don't need to sign in again, and there is no CoAgree account.
   - **Not set up yet?** Select **Install** or **Sign in** next to it. You sign in on the official page of Claude or ChatGPT, not to CoAgree.
4. **Start your first task**, as shown in the [video](https://youtu.be/vHyoDLWhTA4).

The installer isn't digitally signed yet, so Windows may show a warning. Continue only if you downloaded it from this page. You can compare its SHA-256 with `SHA256SUMS.txt` in the [release](https://github.com/neal0515/CoAgree/releases/tag/v0.2.0-beta.2).

### What's in the ZIP

| File | What it is |
|---|---|
| `START-HERE.txt` | Read this first. A short overview in English and Traditional Chinese |
| `CoAgree-Setup.exe` | The installer for Windows |
| `CoAgree-User-Guide-EN.pdf` | [User guide](docs/CoAgree-User-Guide-EN.pdf) with pictures, in English |
| `CoAgree-User-Guide-ZH-TW.pdf` | The same guide in Traditional Chinese |
| `COAGREE_GUIDE.md` | [User guide for AI assistants](COAGREE_GUIDE.md) |

### What you need

- An internet connection while the AIs are working
- A 64-bit (x64) PC with Windows 11. Other versions of Windows haven't been tested.
- A Claude account that can use Claude Code (a paid Claude plan or an API account), a ChatGPT account that can use Codex, or both. With one account, two models from the same company can work together.

**CoAgree is free. The AI services are not part of it.** It doesn't include a Claude or ChatGPT subscription, model allowance, or API access. Those services have their own plans, usage limits, and account rules, and automatic discussion and repeated reviews can increase your usage. CoAgree doesn't switch you to a paid API on its own, but your sign-in method and account settings can still lead to charges from the provider.

## Learn CoAgree with AI

Don’t feel like reading a manual? Let your favorite AI read it for you.

Download the CoAgree User Guide, upload it to ChatGPT, Claude, Gemini, or another AI assistant that supports document uploads, and ask anything about CoAgree.

**[CoAgree AI-ready User Guide](COAGREE_GUIDE.md)**

To save the file, open it and select **Download raw file**. The ZIP includes a copy too.

**Example questions:**

- How do I get started?
- Which collaboration mode should I choose?
- How do I configure my AI pipeline?
- How can I use CoAgree for my daily work?
- Why has my task stopped?

No need to memorize the manual. Just ask.

<sub>Not every AI assistant supports document uploads, and an AI can give wrong answers. If something doesn't match your screen, trust your screen.</sub>

## Status

| Platform | Status |
|---|---|
| Windows 11 (64-bit) | Public Beta |
| macOS | In development. No release date yet |

**Working now**

- Models from both companies, or two from the same one
- Attachments, file comparison, restore, and saved conversations
- Several conversations at a time, queued when the limit is reached
- Usage display, limits for tokens and AI calls, and optional automatic resume after a reset
- Offline access to history, results, settings, and simulation. If the connection drops, work is saved and can continue later
- Your own MCP servers, chosen one by one for each conversation
- Update checks in the app. New versions are published on this page
- Light and dark themes
- An interface in [six languages](#supported-languages)

**Known limits**

- The installer isn't signed.
- If an update inside the app doesn't work, download the new version here and install it over the old one. Your conversations are kept.
- MCP servers run outside the sandbox. CoAgree loads only the ones you choose, but doesn't isolate them.
- Installation hasn't been tested on a clean Windows 11 PC yet, or on ARM-based PCs.
- Choosing a way to work automatically only understands Chinese and English.

## Roadmap

I build CoAgree on my own, one careful step at a time. This is where it stands and what comes next.

| | Status |
|---|---|
| **CoAgree for Windows**, with Claude Code and Codex | Available as a Public Beta |
| **CoAgree for macOS** | In development |
| **Gemini CLI** as a third AI provider | Planned for the next feature version |
| **More AI providers and ways to work together** | Planned, added step by step |

Along the way, I also want to test on a clean Windows 11 PC, sign the installer, and have native speakers review the other languages.

Planned features aren't in the app yet, and plans can change. I don't give dates, because each part has to work properly before it ships.

## Supported languages

The whole app and its installer are available in:

- English
- Traditional Chinese (繁體中文)
- Simplified Chinese (简体中文)
- Japanese (日本語)
- Korean (한국어)
- Spanish (Español)

CoAgree follows your system language. You can also choose one yourself in **Settings › Preferences**. The Simplified Chinese, Japanese, Korean, and Spanish texts are complete, but native speakers haven't reviewed them yet.

**The app's language is separate from where AI services are available.** Anthropic and OpenAI decide which countries and regions can use Claude and ChatGPT. An interface language doesn't mean that those services work where you live, including in mainland China. Check their official lists of supported countries first.

## Privacy and permissions

- **Your data stays on your PC, except what the AIs need.** CoAgree has no server and doesn't upload diagnostic data automatically. During a task, Claude Code or Codex may send your request, related files, and the conversation to Anthropic or OpenAI.
- **Your sign-in stays with the official programs.** CoAgree doesn't read passwords, cookies, or tokens.
- **You control what the AIs may do.** By default, CoAgree asks before actions it recognizes as risky, but it can't recognize all of them. Ordinary commands, such as tests, run without asking. **Plan only** never changes your files.
- **Claude Code has no command sandbox on native Windows.** A command you allow can affect things outside the working folder. Don't use CoAgree on projects you don't trust.
- **Restore isn't a backup.** Some changes can't be restored, and restoring may also undo your own edits. Keep a backup.

Read the full [privacy information](legal/privacy.md), [terms of use](legal/terms.md), and [good to know](legal/notice.md).

## Questions

<details>
<summary><b>Does agreement mean the answer is correct?</b></summary>
<br />
No. Discussion and review help reduce oversights, but different AIs can make the same mistake. Check important content yourself.
</details>

<details>
<summary><b>Can I try it without using my allowance?</b></summary>
<br />
Yes. On the welcome page, open the other options and turn on the simulated AIs. They show the process without calling a real AI.
</details>

<details>
<summary><b>How long will the AIs keep going?</b></summary>
<br />
As long as they make progress. When they stop making progress, they try another approach, then pause and ask you. You can stop at any time and set limits.
</details>

<details>
<summary><b>How do I remove CoAgree and its data?</b></summary>
<br />
Remove it in Windows Settings › Apps. Your conversations and files are kept. The <a href="legal/privacy.md">privacy information</a> explains how to delete them.
</details>

## Report a problem

[Open an issue](https://github.com/neal0515/CoAgree/issues/new/choose) to report a bug, suggest a feature, or tell us what was confusing. A few sentences are enough. You need a free GitHub account.

**Issues are public.** Don't post API keys, tokens, private conversations, personal files, or screenshots that show them. Report [security problems](SECURITY.md) privately.

## License

CoAgree is free to use and independently developed. Its source code is proprietary and is not publicly available.

The [CoAgree Software License](LICENSE) lets you use it for personal, educational, and work purposes. Please don't resell, repackage, or modify it. To share CoAgree, send the link to this page instead of uploading the files somewhere else. Giving `COAGREE_GUIDE.md` to your own AI assistant is fine.

This repository contains the product page and downloads. It doesn't contain the source code. Third-party components keep their own licenses, which are included in the installation folder.

## Creator

Created by [Neal Wang](https://github.com/neal0515)

Copyright © 2026 Neal Wang. All rights reserved.

<sub>CoAgree is an independent project. It is not an official product of Anthropic, OpenAI, or Microsoft. Claude and Claude Code are trademarks of Anthropic. ChatGPT, Codex, and OpenAI are trademarks of OpenAI. Windows is a trademark of Microsoft.</sub>
