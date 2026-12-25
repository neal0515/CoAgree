<div align="center">

<br />

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/logo-dark.svg" />
  <img src="images/logo.svg" width="200" alt="CoAgree" />
</picture>

<h3>Two AIs. Working together.</h3>

<p>Plan, build, discuss, and review with two AIs in one desktop workspace.</p>

<p>
  <a href="#what-you-need"><img src="images/badge-windows.svg" height="20" alt="Windows 11, 64-bit" /></a>
  <a href="https://github.com/neal0515/CoAgree-Releases/releases/tag/v0.2.0-beta.1"><img src="https://img.shields.io/github/v/release/neal0515/CoAgree-Releases?include_prereleases&label=beta&style=flat&labelColor=EAF2F6&color=C2552B" height="20" alt="Latest beta version" /></a>
  <a href="#license"><img src="images/badge-free.svg" height="20" alt="Free to use" /></a>
  <a href="#supported-languages"><img src="images/badge-languages.svg" height="20" alt="Six interface languages" /></a>
  <a href="https://github.com/neal0515/CoAgree-Releases/releases"><img src="https://img.shields.io/github/downloads/neal0515/CoAgree-Releases/total?label=downloads&style=flat&labelColor=EAF2F6&color=336B7B" height="20" alt="Downloads of all releases" /></a>
  <a href="https://github.com/neal0515/CoAgree-Releases/stargazers"><img src="https://img.shields.io/github/stars/neal0515/CoAgree-Releases?label=stars&style=flat&labelColor=EAF2F6&color=336B7B" height="20" alt="Stars" /></a>
</p>

<p>
  <a href="https://github.com/neal0515/CoAgree-Releases/releases/download/v0.2.0-beta.1/CoAgree-Windows.zip"><img src="images/download.svg" height="52" alt="Download for Windows" /></a>
</p>

<p>
  <a href="docs/CoAgree-User-Guide-zh-TW.pdf">User guide (PDF, Chinese)</a>
  &nbsp;·&nbsp;
  <a href="#get-started">Get started</a>
  &nbsp;·&nbsp;
  <a href="CHANGELOG.md">Changelog</a>
  &nbsp;·&nbsp;
  <a href="https://github.com/neal0515/CoAgree-Releases/issues/new/choose">Report a problem</a>
</p>

<br />

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/hero-dark.png" />
  <img src="images/hero-light.png" width="920" alt="A CoAgree conversation where Claude Code and Codex share the work" />
</picture>

</div>

<br />

CoAgree puts Claude Code and Codex on the same task. One does the work, the other checks it, and anything that doesn't pass is fixed and checked again. If they can't settle something, they stop and ask you.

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
| **"I don't know where to start."** | Two AIs plan and discuss it first. You decide what happens next. |
| **"This task has too many parts."** | Pipeline gives planning, doing, and reviewing to separate models. |
| **"I keep copying text between AI tools."** | Both AIs work in one conversation, with the same files and context. |
| **"What did it change in my files?"** | Every change is listed, with before and after, and can be restored. |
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
      <p><b>Check every change.</b> Compare files and restore them if needed.</p>
    </td>
  </tr>
</table>

## Get started

1. **[Download CoAgree for Windows](https://github.com/neal0515/CoAgree-Releases/releases/download/v0.2.0-beta.1/CoAgree-Windows.zip)** and extract the ZIP. You don't need a GitHub account.
2. **Run `CoAgree-Setup-x64.exe`** and follow the steps.
3. **Open CoAgree and connect your AI.** The app checks for Claude Code and Codex. If one is missing, select **Install**, then **Sign in** on its official page.
4. **Describe your task**, choose a folder and [a way to work](#four-ways-to-work), and start.
5. **Read the result**, check the file changes, or ask for a further change.

The installer isn't digitally signed yet, so Windows may show a warning. Continue only if you downloaded it from this page. You can compare its SHA-256 with `SHA256SUMS.txt` in the [release](https://github.com/neal0515/CoAgree-Releases/releases/tag/v0.2.0-beta.1).

The [user guide](docs/CoAgree-User-Guide-zh-TW.pdf) shows every step with pictures. It's in Traditional Chinese for now. The ZIP includes a copy.

### What you need

- A 64-bit (x64) PC with Windows 11. Other versions of Windows haven't been tested.
- A Claude account that can use Claude Code, a ChatGPT account that can use Codex, or both. With one account, two models from the same company can work together.

**CoAgree is free. The AI services are not part of it.** They have their own plans, usage limits, and account rules, and two AIs use more of your allowance than one. CoAgree never switches you to a paid API.

## Status

CoAgree is in beta, for Windows only.

**Working now**

- All four ways to work, with models from both companies or from the same one
- Attachments, file comparison, restore, and saved conversations
- Several conversations at a time, queued when the limit is reached
- Usage display, limits for tokens and AI calls, and optional automatic resume after a reset
- Light and dark themes
- An interface in [six languages](#supported-languages)

**Known limits**

- The installer isn't signed, and this version doesn't update itself.
- Installation hasn't been tested on a clean Windows 11 PC yet.
- Choosing a way to work automatically only understands Chinese and English.
- There is no macOS version.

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
- **Restoring can undo your own edits.** If you edit a file while the AIs are working, restoring it may undo your changes too. Keep a backup.

Read the full [privacy information](legal/privacy.md), [terms of use](legal/terms.md), and [good to know](legal/notice.md).

## Questions

<details>
<summary><b>Does agreement mean the answer is correct?</b></summary>
<br />
No. Two AIs can catch more, but both can be wrong. Check important content yourself.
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

[Open an issue](https://github.com/neal0515/CoAgree-Releases/issues/new/choose) to report a bug, suggest a feature, or tell us what was confusing. A few sentences are enough.

**Issues are public.** Don't post API keys, tokens, private conversations, personal files, or screenshots that show them. Report [security problems](SECURITY.md) privately.

## What's next

- Test on a clean Windows 11 PC and improve CoAgree with your feedback
- Sign the installer and add updates from GitHub
- Have the other languages reviewed by native speakers
- macOS, after the Windows version is stable

These are plans, not promises.

## License

CoAgree is free to use during the beta, under the [Windows Beta license](LICENSE). Please share the link to this page, not the files.

The source code is not publicly available. Third-party components keep their own licenses, which are included in the installation folder.

<sub>CoAgree is an independent project. It is not affiliated with or endorsed by Anthropic or OpenAI. Claude and Claude Code are trademarks of Anthropic. ChatGPT, Codex, and OpenAI are trademarks of OpenAI. Windows is a trademark of Microsoft.</sub>
