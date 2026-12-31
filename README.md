<div align="center">

<br />

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/logo-dark.svg" />
  <img src="images/logo.svg" width="200" alt="CoAgree" />
</picture>

<h3>Let AI discuss, divide the work, and review the results.</h3>

<p>
  CoAgree is a free desktop app for multi-model AI collaboration.<br />
  Your Claude Code and Codex check each other, share the work, and pass it along, so you don't have to copy and paste between them.
</p>

<br />

<a href="https://youtu.be/4OYMqyBsQSY"><img src="images/video.png" width="820" alt="Watch the CoAgree video on YouTube, 2 minutes 59 seconds" /></a>
<p><sub><a href="https://youtu.be/4OYMqyBsQSY">Watch on YouTube</a> · 2:59 · English captions</sub></p>

<table>
  <tr>
    <th align="center">Windows · Open Beta</th>
    <th align="center">macOS · Open Beta</th>
  </tr>
  <tr>
    <td align="center"><a href="https://github.com/neal0515/CoAgree/releases/download/v0.2.0-beta.6/CoAgree-Windows-v0.2.0-beta.6.zip"><img src="images/download.svg" height="52" alt="Download for Windows" /></a></td>
    <td align="center"><a href="https://github.com/neal0515/CoAgree/releases/download/v0.2.0-beta.6/CoAgree-macOS-arm64.dmg"><img src="images/download-macos.svg" height="52" alt="Download for macOS, Apple silicon" /></a></td>
  </tr>
  <tr>
    <td align="center"><sub>Open to everyone. You don't need a GitHub account.</sub></td>
    <td align="center"><sub><b>Not tested on a real Mac.</b> <a href="#install-on-a-mac">Read this first</a> · <a href="https://github.com/neal0515/CoAgree/releases/download/v0.2.0-beta.6/CoAgree-macOS-x64.dmg">Intel Mac</a></sub></td>
  </tr>
</table>

<p>
  <a href="https://github.com/neal0515/CoAgree/releases/tag/v0.2.0-beta.6"><img src="images/badge-version.svg" height="20" alt="Open Beta 0.2.0-beta.6" /></a>
  <a href="#license"><img src="images/badge-free.svg" height="20" alt="Free to use" /></a>
</p>

<p>
  <a href="#get-started">Get started</a>
  &nbsp;·&nbsp;
  <a href="docs/CoAgree-User-Guide-EN.pdf">User guide (PDF)</a>
  &nbsp;·&nbsp;
  <a href="CHANGELOG.md">Changelog</a>
  &nbsp;·&nbsp;
  <a href="#feedback">Feedback</a>
</p>

</div>

<br />

## Why CoAgree

You ask one AI to write something and another to check it. Then you carry the text back and forth, decide who is right, and keep track of what's left to do.

CoAgree does that part for you. The AIs work on the same request and the same files, in one conversation. Work that doesn't pass review is fixed and checked again. If they can't settle something, they stop and ask you. **You have the last word.**

## Two core features

They matter equally. Use either one alone, or combine them.

<table>
  <tr>
    <th align="left" width="50%">AI Consensus</th>
    <th align="left" width="50%">AI Pipeline</th>
  </tr>
  <tr>
    <td valign="top">
      <b>Different views, one agreed version.</b><br /><br />
      Two AIs discuss your request, question each other's points, and revise. The work starts only when both accept the same plan, and it's finished only when both accept the same result and the required review items pass.
    </td>
    <td valign="top">
      <b>The right AI for each stage.</b><br /><br />
      One AI plans, one does the work, and one reviews. You choose the AI and the model for each role, and CoAgree hands the work from one stage to the next. Failed reviews go back for fixes.
    </td>
  </tr>
  <tr>
    <td valign="top"><b>Good for</b> decisions, and content that needs a second opinion</td>
    <td valign="top"><b>Good for</b> work with clear steps, or a plan you already have</td>
  </tr>
</table>

**Together:** let two AIs agree on the plan, then hand it to Pipeline in the same conversation. The plan is kept word for word.

### The Pipeline roles

| Role | What it does |
|---|---|
| **Planner** | Understands the request and splits it into steps |
| **Worker** | Carries out the plan. The app labels this role **Executor** |
| **Reviewer** | Checks the result against the request and the review items |

You approve the plan before any file changes. You can turn that step off.

### Choose how to work

| In the app | What happens |
|---|---|
| **Plan only** | The AIs discuss and write a plan, an article, or advice. Your files don't change. Afterwards, the same two AIs or Pipeline can carry it out |
| **Do it now** | One AI does the work, and the other checks it |
| **Consensus** | Both AIs agree on a plan first. Then they carry it out, or Pipeline does |
| **Pipeline** | Planner, Worker, and Reviewer take turns. Start from a request or paste your own plan |

Not sure which one fits? CoAgree suggests one from your request and tells you why. The choice stays yours.

## What you can use it for

| You are | You could ask | A good start |
|---|---|---|
| In marketing | "Check launch-plan.md against notes.md. Correct anything that conflicts." | Consensus |
| Planning a project | "Turn these meeting notes into a one-page proposal with goals, schedule, and budget." | Pipeline |
| Doing research | "Compare these three options and show what supports each point." | Plan only |
| Managing a product | "Follow this plan and write the announcement, the FAQ, and the emails." | Pipeline, with your own plan |
| A developer | "Fix this bug, run the tests, and have the change reviewed." | Do it now |

## See it in action

<table>
  <tr>
    <td width="50%" valign="top"><img src="images/suggested.png" alt="Home page: a request, a working folder, and the suggested way to work with its reason" /><br /><sub>Describe what you need. CoAgree suggests a way to work.</sub></td>
    <td width="50%" valign="top"><img src="images/consensus.png" alt="Consensus: Claude Code and Codex review the same version and reach agreement" /><br /><sub><b>Consensus.</b> Both AIs check the same version until they agree.</sub></td>
  </tr>
  <tr>
    <td width="50%" valign="top"><img src="images/pipeline.png" alt="Pipeline: Planner, plan approval, Executor, and Reviewer are complete, and the review passed" /><br /><sub><b>Pipeline.</b> Each stage hands over to the next, and you approve the plan.</sub></td>
    <td width="50%" valign="top"><img src="images/relay.png" alt="Collaboration setup: two AIs agree on the plan, then Pipeline carries it out" /><br /><sub><b>Both together.</b> Agree first, then divide the work.</sub></td>
  </tr>
</table>

<sub>Real screens from CoAgree 0.2.0-beta.6 with made-up content. The AIs and models shown are examples, not recommendations.</sub>

### Also included

- **Models your way.** Combine Claude Code and Codex, or two models from one company. Pick each model yourself, or let CoAgree choose from the ones you allow.
- **Long tasks.** Work continues while there is progress. Set limits, pause at any time, and continue after a restart or a usage reset.
- **Several conversations at once.** They queue when the limit you set is reached.
- **Your own MCP servers and skills.** Off by default. You choose MCP servers one by one for each conversation.
- **Every run is kept.** Run a task again and compare the versions. A new run never replaces an earlier discussion, review, or result.
- **Changes you can check.** Compare every changed file, and restore most of them.
- **Six languages, light and dark.** English, Traditional Chinese (繁體中文), Simplified Chinese (简体中文), Japanese (日本語), Korean (한국어), and Spanish (Español).

## Get started

On a Mac, see [Install on a Mac](#install-on-a-mac). On Windows:

1. **[Download CoAgree for Windows](https://github.com/neal0515/CoAgree/releases/download/v0.2.0-beta.6/CoAgree-Windows-v0.2.0-beta.6.zip)** and extract the ZIP.
2. **Run `CoAgree-Setup.exe`** and follow the steps.
3. **Open CoAgree.** It finds Claude Code and Codex on your PC and uses the sign-in you already have. If you don't have one yet, select **Install** or **Sign in** next to it. There is no CoAgree account.
4. **Describe your first task.** Start with a copy of your files.

The installer isn't digitally signed yet, so Windows may show a warning. Continue only if you downloaded it from this page. You can compare its SHA-256 with `SHA256SUMS.txt` in the [release](https://github.com/neal0515/CoAgree/releases/tag/v0.2.0-beta.6).

**Want help?** The ZIP includes a [guide with pictures](docs/CoAgree-User-Guide-EN.pdf) in English and Traditional Chinese. You can also give [COAGREE_GUIDE.md](COAGREE_GUIDE.md) to an AI assistant that reads documents, and ask it anything about CoAgree.

### Install on a Mac

> [!WARNING]
> **The macOS version hasn't been tested on a real Mac.** It passes automated tests on virtual Macs with Apple silicon and Intel, using simulated AIs. Expect problems, and start with a copy of your files.

1. **Download** the file for your Mac: [Apple silicon](https://github.com/neal0515/CoAgree/releases/download/v0.2.0-beta.6/CoAgree-macOS-arm64.dmg) (M1 or later) or [Intel](https://github.com/neal0515/CoAgree/releases/download/v0.2.0-beta.6/CoAgree-macOS-x64.dmg). To check which one you have, select Apple menu › About This Mac.
2. **Open the file** and drag CoAgree to **Applications**.
3. **Open CoAgree** from Applications. It uses the Claude Code or Codex sign-in you already have.

macOS blocks the app the first time, because it isn't signed with an Apple Developer ID or notarized by Apple. Apple hasn't checked it for malicious software. If you downloaded it from this page and decide to trust it, follow [Apple's instructions](https://support.apple.com/guide/mac-help/mh40616/mac). If you aren't sure, wait for a notarized version. Never turn off your Mac's security features for CoAgree.

- **Updates:** CoAgree tells you about new versions and opens the download page. Replace the old app with the new one.
- **Your data:** `~/Library/Application Support/CoAgree`, and `.coagree` in each working folder. Moving the app to the Trash keeps it.
- **License and terms:** by using the app you accept the [license](LICENSE), the same as on Windows. There is no installer that shows it to you. The [terms](legal/terms.md), [privacy](legal/privacy.md), and [good to know](legal/notice.md) pages were written for the Windows version, so details such as folders and removal are different on a Mac.

### What you need

- A 64-bit (x64) PC with Windows 11, or a Mac with macOS 13 or later
- Claude Code, Codex, or both, with an account that can use them: a paid Claude plan or an API account for Claude Code, or a ChatGPT account that can use Codex. One is enough
- An internet connection while the AIs are working

**CoAgree is free. The AI services are not part of it.** They have their own plans, usage limits, and prices. Discussions and repeated reviews use more of your allowance than a single answer. CoAgree doesn't switch you to a paid API on its own, but your account settings can still lead to charges from the provider.

### Platforms

| Platform | Status |
|---|---|
| Windows 11 (64-bit) | **Open Beta.** Free to download for everyone. A beta can still have bugs |
| macOS 13 or later (Apple silicon and Intel) | **Open Beta, not tested on a real Mac.** Free to download for everyone. Not signed with a Developer ID or notarized |

Both versions use the same code and have the same features. Only things that belong to the system differ, such as ⌘ instead of Ctrl.

## Updates

Already using CoAgree? You don't need to download it again.

1. Go to **Settings › Updates and about** and select **Check for updates**.
2. Read what's new, then select **Update and restart**. On a Mac, select **Open download page** instead.

Your conversations, projects, and settings are kept. CoAgree looks for new versions at startup and every 6 hours, and you can turn that off. Nothing is downloaded or installed until you choose it. If an update doesn't work, download the new version here and install it over the old one.

## Privacy and limits

- **Your data stays on your PC, except what the AIs need.** CoAgree has no server and doesn't upload diagnostic data automatically. During a task, Claude Code or Codex may send your request, related files, and the conversation to Anthropic or OpenAI.
- **Your sign-in stays with the official programs.** CoAgree doesn't read passwords, cookies, or tokens.
- **You control what the AIs may do.** By default, the automatic permissions built into Claude Code and Codex decide what needs your approval, and most actions run without asking. Choose **Ask when needed** to be asked before actions CoAgree recognizes as risky. It can't recognize all of them.
- **Use it only with projects you trust.** On native Windows, Claude Code has no command sandbox, and MCP servers run outside the sandbox. They can affect things outside the working folder.
- **Agreement isn't proof.** Different AIs can make the same mistake. Check important content yourself.
- **Restore isn't a backup.** Some changes can't be restored. Keep your own copy.

<details>
<summary><b>What hasn't been tested yet</b></summary>
<br />

- The macOS version on a real Mac, including its first start, real AI tasks, notifications, and sleep
- Installation on a clean Windows 11 PC at home or at work, and other versions of Windows
- The Simplified Chinese, Japanese, Korean, and Spanish texts are complete, but native speakers haven't reviewed them
- Suggestions made without an AI only understand Chinese and English

</details>

The app's language is separate from where AI services are available. Anthropic and OpenAI decide which countries and regions can use Claude and ChatGPT.

Read the full [privacy information](legal/privacy.md), [terms of use](legal/terms.md), and [good to know](legal/notice.md).

## What's next

| | Status |
|---|---|
| **CoAgree for macOS** | Open Beta. Tests on real Macs, signing, and notarization are still to come |
| **Gemini CLI** as a third AI provider | Planned |
| **More AI providers and ways to work together** | Planned, step by step |

Planned features aren't in the app yet, and plans can change.

## Feedback

Ideas, bug reports, and "this confused me" all help. [Open an issue](https://github.com/neal0515/CoAgree/issues/new/choose). A few sentences are enough. You need a free GitHub account.

**Issues are public.** Don't post API keys, tokens, private conversations, or personal files. Report [security problems](SECURITY.md) privately.

Know someone who would find CoAgree useful? Send them the link to this page.

## License

CoAgree is free to use and independently developed. Its source code is proprietary and is not publicly available.

The [CoAgree Software License](LICENSE) lets you use it for personal, educational, and work purposes. Please don't resell, repackage, or modify it. This repository contains the product page and downloads, not the source code. Third-party components keep their own licenses, which are included in the installation folder.

Created by [Neal Wang](https://github.com/neal0515) · Copyright © 2026 Neal Wang. All rights reserved.

<sub>CoAgree is an independent project. It is not an official product of Anthropic, OpenAI, Apple, or Microsoft. Claude and Claude Code are trademarks of Anthropic. ChatGPT, Codex, and OpenAI are trademarks of OpenAI. macOS is a trademark of Apple Inc. Windows is a trademark of Microsoft.</sub>
