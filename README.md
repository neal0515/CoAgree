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
  <a href="https://github.com/neal0515/CoAgree/releases"><img src="images/badge-version.svg" height="20" alt="Latest beta version" /></a>
  <a href="#license"><img src="images/badge-free.svg" height="20" alt="Free to use" /></a>
  <a href="#status"><img src="images/badge-macos.svg" height="20" alt="macOS version in development" /></a>
  <a href="https://github.com/neal0515/CoAgree/releases"><img src="images/badge-downloads.svg" height="20" alt="Downloads of all releases" /></a>
  <a href="https://github.com/neal0515/CoAgree/stargazers"><img src="images/badge-stars.svg" height="20" alt="Stars" /></a>
</p>

<p>
  <a href="https://github.com/neal0515/CoAgree/releases"><img src="images/download.svg" height="52" alt="Download for Windows" /></a>
  <br />
  <sub>During the Closed Beta, downloads are only open to invited people. Testers get the ZIP directly.</sub>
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

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/hero-dark.png" />
  <img src="images/hero-light.png" width="920" alt="A CoAgree conversation where Claude Code and Codex share the work" />
</picture>

</div>

<br />

CoAgree puts Claude Code and Codex on the same task. They discuss it, divide the work, and review the results. Anything that doesn't pass is fixed and checked again. If they can't settle something, they stop and ask you.

Use it for everyday work or for code: proposals, research, meeting notes, product plans, and documents. You don't need a terminal.

## See it work

<div align="center">
  <img src="images/demo.gif" width="920" alt="A request becomes a plan, the user approves it, and the second AI reviews the result" />
  <p><sub>A real run, sped up. The book club is fictional.</sub></p>
</div>

## What it helps with

| If this sounds familiar | With CoAgree |
|---|---|
| **"What if the AI missed something?"** | A second AI reviews the result against the same request. |
| **"I don't know where to start."** | The AIs plan and discuss it first. You decide what happens next. |
| **"This task has too many parts."** | Pipeline gives planning, doing, and reviewing to separate models. |
| **"I keep copying text between AI tools."** | Both AIs work in one conversation, with the same files and context. |
| **"What did it change in my files?"** | Every change is listed, with before and after. Most can be restored. |
| **"I'm not comfortable with a terminal."** | Setup, sign-in, approvals, and results all happen in the app. |

## Four ways to work

| | Best for | What happens | Changes your files? |
|---|---|---|---|
| **Plan only** | Research, outlines, advice | Both AIs agree on a plan or a text | No |
| **Do it now** | Small, clear tasks | One AI does the work and the other checks it | Yes |
| **Consensus** | Larger or unclear tasks | Both agree on a plan first, then do the work and check it | Yes, after both agree |
| **Pipeline** | Tasks with separate stages | You choose who plans, who builds, and who reviews | Yes, after you approve the plan |

The first three finish when both AIs accept the same version. Pipeline has a single reviewer, so it ends with "Review passed" and is never called a consensus.

## A closer look

<table>
  <tr>
    <td width="50%" valign="top">
      <img src="images/home.png" alt="Home page with a request and the four ways to work" />
      <p><b>Start with a request.</b> Choose a folder and how the AIs should work.</p>
    </td>
    <td width="50%" valign="top">
      <img src="images/setup.png" alt="Collaboration setup with a role for each AI" />
      <p><b>Decide who does what.</b> Swap roles or choose models before you begin.</p>
    </td>
  </tr>
  <tr>
    <td valign="top">
      <img src="images/discussion.png" alt="One AI reviewing the other's work" />
      <p><b>Follow the review.</b> See what each AI checked and why.</p>
    </td>
    <td valign="top">
      <img src="images/approval.png" alt="A Pipeline plan waiting for approval" />
      <p><b>Approve the plan.</b> In Pipeline, no file changes until you say so.</p>
    </td>
  </tr>
  <tr>
    <td valign="top">
      <img src="images/result.png" alt="The finished result" />
      <p><b>Get the result.</b> Read it, copy it, or open the file.</p>
    </td>
    <td valign="top">
      <img src="images/changes.png" alt="A list of file changes with their content" />
      <p><b>Check every change.</b> Compare files, and restore most changes if needed.</p>
    </td>
  </tr>
</table>

## Get started

1. **[Download CoAgree for Windows](https://github.com/neal0515/CoAgree/releases)** and extract the ZIP. During the Closed Beta, downloads are only open to invited people. Testers get the ZIP directly.
2. **Run `CoAgree-Setup.exe`** and follow the steps.
3. **Open CoAgree and connect your AI.** The app checks for Claude Code and Codex. If one is missing, select **Install**, then **Sign in** on its official page.
4. **Describe your task**, choose a folder and [a way to work](#four-ways-to-work), and start.
5. **Read the result**, check the file changes, or ask for a further change.

The installer isn't digitally signed yet, so Windows may show a warning. Continue only if you downloaded it from this page or got it directly from Neal Wang. You can compare its SHA-256 with `SHA256SUMS.txt` in the [release](https://github.com/neal0515/CoAgree/releases).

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
- A Claude account that can use Claude Code, a ChatGPT account that can use Codex, or both. With one account, two models from the same company can work together.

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
| Windows 11 (64-bit) | Closed Beta |
| macOS | In development. No release date yet |

**Working now**

- All four ways to work, with models from both companies or from the same one
- Attachments, file comparison, restore, and saved conversations
- Several conversations at a time, queued when the limit is reached
- Usage display, limits for tokens and AI calls, and optional automatic resume after a reset
- Offline access to history, results, settings, and simulation. If the connection drops, work is saved and can continue later
- Update checks in the app. The update method for the public release is still being verified
- Light and dark themes
- An interface in [six languages](#supported-languages)

**Known limits**

- The installer isn't signed.
- No updates are published during the Closed Beta. New versions go to testers directly.
- Installation hasn't been tested on a clean Windows 11 PC yet, or on ARM-based PCs.
- Choosing a way to work automatically only understands Chinese and English.

## Roadmap

I build CoAgree on my own, one careful step at a time. This is where it stands and what comes next.

| | Status |
|---|---|
| **CoAgree for Windows**, with Claude Code and Codex | Available in the Closed Beta |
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
- **You control what the AIs may do.** By default, CoAgree asks before riskier actions. Plan only never changes your files.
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
<summary><b>Do I need both Claude and ChatGPT?</b></summary>
<br />
No. One is enough. Using both gives you a reviewer from a different company.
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

**Closed Beta testers:** reply to the person who sent you CoAgree. You don't need a GitHub account.

If you have access to this page, you can also [open an issue](https://github.com/neal0515/CoAgree/issues/new/choose) to report a bug, suggest a feature, or tell us what was confusing. A few sentences are enough.

**Issues are public.** Don't post API keys, tokens, private conversations, personal files, or screenshots that show them. Report [security problems](SECURITY.md) privately.

## License

CoAgree is free to use and independently developed. Its source code is proprietary and is not publicly available.

The [CoAgree Software License](LICENSE) lets you use it for personal, educational, and work purposes. Please don't resell, repackage, or modify it. During the Closed Beta, don't forward the files either. Giving `COAGREE_GUIDE.md` to your own AI assistant is fine.

This repository contains the product page and downloads. It doesn't contain the source code. Third-party components keep their own licenses, which are included in the installation folder.

## Creator

Created by [Neal Wang](https://github.com/neal0515)

Copyright © 2026 Neal Wang. All rights reserved.

<sub>CoAgree is an independent project. It is not an official product of Anthropic, OpenAI, or Microsoft. Claude and Claude Code are trademarks of Anthropic. ChatGPT, Codex, and OpenAI are trademarks of OpenAI. Windows is a trademark of Microsoft.</sub>
