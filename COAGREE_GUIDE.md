# CoAgree User Guide for AI Assistants and People

**Let AI discuss, divide the work, and review the results.**

- Applies to: CoAgree 0.2.0-beta.6, Windows Open Beta
- Last updated: December 31, 2026
- Made for: anyone who wants to read it, or upload it to an AI assistant and ask questions

This single file covers everything you need to use CoAgree. It has no pictures and needs no other document.

## Suggested prompt

If you give this file to an AI assistant, you can paste this text along with it. It's optional.

> Act as my CoAgree user assistant. Use this guide as the primary reference for answering my questions. Explain features in simple language and provide step-by-step instructions based on my goals, experience, and preferred language.
>
> Do not invent features, menus, or settings that are not documented. If my installed version differs from this guide, ask me to provide its version number or a screenshot. Clearly state when the available information is insufficient.

An AI assistant can still get things wrong. If its answer doesn't match your screen, trust your screen.

## How to read this guide

- **Bold** text is a label you can see on screen in CoAgree, in its installer, or in Windows.
- "Settings › Preferences" means: open Settings, then select Preferences.
- "Conversation" and "task" mean the same thing: one request and all the work the AIs do for it.
- "AI company" means Anthropic, which makes Claude and Claude Code, or OpenAI, which makes ChatGPT and Codex.
- The labels are in English. If your app uses another language, see [Labels in other languages](#labels-in-other-languages).

## Contents

1. [Product overview](#1-product-overview)
2. [System requirements](#2-system-requirements)
3. [Installation and first launch](#3-installation-and-first-launch)
4. [Interface overview](#4-interface-overview)
5. [Collaboration modes](#5-collaboration-modes)
6. [AI roles and model configuration](#6-ai-roles-and-model-configuration)
7. [Autonomous discussion and consensus](#7-autonomous-discussion-and-consensus)
8. [Pipeline](#8-pipeline)
9. [Working folders and file management](#9-working-folders-and-file-management)
10. [Session and task management](#10-session-and-task-management)
11. [Advanced features](#11-advanced-features)
12. [Practical use cases](#12-practical-use-cases)
13. [Troubleshooting](#13-troubleshooting)
14. [Privacy and security](#14-privacy-and-security)
15. [Known limitations](#15-known-limitations)
16. [Frequently asked questions](#frequently-asked-questions)
17. [Labels in other languages](#labels-in-other-languages)

---

## 1. Product overview

### What CoAgree is

CoAgree is a free desktop app for Windows. You describe what you want to get done. Two or three AI roles then discuss the request, divide the work, and review the result. Work that doesn't pass is fixed and checked again. If the AIs can't settle something, they stop and ask you.

CoAgree doesn't contain an AI of its own. It runs the official Claude Code and Codex programs on your PC and uses your own Claude or ChatGPT account. Claude Code and Codex are AI agents: unlike a chat website, they can read and change files on your PC. Both can also help with everyday documents, not only with code.

There is no CoAgree account. If you're already signed in to Claude Code or Codex on this PC, CoAgree uses that sign-in, and you don't sign in again.

### Problems it helps with

| Without CoAgree | With CoAgree |
|---|---|
| You paste an answer from one AI into another to check it, then paste the changes back | The AI roles work in one conversation with the same request and files |
| The work is finished when the AI says so | Required review items must pass before the task is complete |
| Asking again replaces what you had | Every run is kept as its own version. You can read, compare, or continue from any of them |
| You can't tell what changed in your files | Every change is listed and can be compared. Most can be restored |
| You keep asking for the next step | Work continues while there is progress, and stops when you're needed |

### How the parts fit together

- **AI discussion.** The AIs read the request, propose an approach, and respond to each other's points.
- **Consensus.** Both AIs must accept the same version. One AI can't declare agreement alone.
- **Division of work.** One role does the work and another checks it. In Pipeline, planning is a separate role too.
- **Review.** The reviewer checks the actual result against the request and the review items. If it doesn't pass, it goes back for fixes and is reviewed again.

### What it doesn't do

- It doesn't guarantee that a result is correct. Different AIs can make the same mistake or share a blind spot.
- It doesn't include a Claude or ChatGPT subscription, usage allowance, or API access.
- For a question that takes one sentence to answer, asking Claude or ChatGPT directly is faster.

---

## 2. System requirements

| Item | Requirement |
|---|---|
| Windows | Windows 11, 64-bit (x64). Other versions of Windows and ARM-based PCs haven't been tested. |
| macOS | macOS 13 or later, Apple silicon or Intel. Open Beta. It hasn't been tested on a real Mac. See [Install on a Mac](#install-on-a-mac). |
| Internet | Needed while the AIs are working, and to sign in to Claude Code or Codex if you haven't yet |
| Administrator rights | Not needed to install CoAgree. Windows may ask for permission when Claude Code or Codex is installed. |
| AI account | At least one: a Claude account that can use Claude Code, or a ChatGPT account that can use Codex |
| AI programs | Claude Code, Codex, or both. CoAgree can install them for you. |

**What it costs.** CoAgree is free. Anthropic and OpenAI have their own plans, prices, and usage limits, and may charge you. CoAgree doesn't switch you to a paid API on its own. If it detects that your sign-in may be billed per use, it asks before it starts, but it can't detect every charge.

**One account or two?** One is enough. You can use two models from the same company, or even the same model in two separate sessions. Two companies give you a more independent reviewer.

**Where the AI services are available** is decided by Anthropic and OpenAI. The language of CoAgree says nothing about whether Claude or ChatGPT works in your country or region.

---

## 3. Installation and first launch

### Download

Download CoAgree from its official page on GitHub: `github.com/neal0515/CoAgree`. You don't need a GitHub account. It's a ZIP file named `CoAgree-Windows-v0.2.0-beta.6.zip` with five files:

| File | What it is |
|---|---|
| `START-HERE.txt` | A short overview to read first, in English and Traditional Chinese |
| `CoAgree-Setup.exe` | The installer |
| `CoAgree-User-Guide-EN.pdf` | The user guide with pictures, in English |
| `CoAgree-User-Guide-ZH-TW.pdf` | The same guide in Traditional Chinese |
| `COAGREE_GUIDE.md` | This guide, made for AI assistants |

To share CoAgree, send the link to the official page instead of uploading the files somewhere else. Giving this guide to your own AI assistant is fine.

### Install

1. Right-click the ZIP file and select **Extract All**.
2. Open the extracted folder. `START-HERE.txt` tells you what each file is for. Then open `CoAgree-Setup.exe`.
3. Check the install folder. CoAgree is installed for your Windows account only.
4. Read the four tabs: **Good to know**, **Terms of use**, **Privacy**, and **License**.
5. If you agree, select the checkbox. You can't install without it. If you don't agree, select **Cancel**, and nothing is installed.
6. Select **Install** and wait until it's done.
7. Select **Finish**. CoAgree opens if **Open CoAgree** is selected.

### Install on a Mac

This guide describes the Windows version. The macOS version uses the same code and has the same features, but it hasn't been tested on a real Mac. It only passed automated tests on virtual Macs with simulated AIs. Start with a copy of your files.

1. Download the file for your Mac from the official page: `CoAgree-macOS-arm64.dmg` for Apple silicon (M1 or later), or `CoAgree-macOS-x64.dmg` for Intel. Apple menu › About This Mac shows which one you have.
2. Open the file and drag CoAgree to the Applications folder.
3. Open CoAgree from Applications.

macOS blocks the app the first time, because it isn't signed with an Apple Developer ID or notarized. Apple hasn't checked it for malicious software, and warns that opening such apps can be risky. If you downloaded it from the official page and decide to trust it, follow Apple's own instructions. The official CoAgree page links to them, and they're in the Mac User Guide under "Open a Mac app from an unknown developer". If you aren't sure, wait for a notarized version. Never turn off your Mac's security features.

What is different on a Mac:

| Item | On a Mac |
|---|---|
| Shortcuts | ⌘ instead of Ctrl |
| Installing Claude Code or Codex | Uses Homebrew instead of winget. Without Homebrew, the official install guide opens |
| Updates | CoAgree tells you about a new version and opens the download page when you select **Open download page**. Replace the old app with the new one |
| Settings and conversations without a folder | `~/Library/Application Support/CoAgree` |
| Remove | Move CoAgree from Applications to the Trash. Your data stays until you delete the folder above |
| Closing the window | CoAgree stays in the Dock. Quit with ⌘Q |
| License | There is no installer that shows it. It's on the official page and inside the app package |
| Command sandbox of Claude Code | macOS has one, but it's off by default. CoAgree doesn't turn it on |

### If Windows shows a warning

This beta isn't digitally signed, so you may see "Windows protected your PC".

1. First make sure that you downloaded the file from the official CoAgree page on GitHub.
2. If you're sure, select **More info**, then **Run anyway**.
3. If you aren't sure, don't install it. Download it again from the official page.

You never need to turn off Microsoft Defender or other antivirus software. To compare the file with the original, open PowerShell in the folder with the installer and run this command. Then compare the result with the SHA-256 value published for that version.

```powershell
Get-FileHash .\CoAgree-Setup.exe -Algorithm SHA256
```

### First launch

The **Welcome** page checks your PC for Claude Code and Codex. If you already use one of them on this PC and are signed in, it shows **Ready**. There's nothing to connect and no second sign-in.

Each one shows a status:

| Status | What it means | What to do |
|---|---|---|
| **Checking** | CoAgree is still looking | Wait a moment |
| **Ready** | It's installed and signed in | Nothing. You don't need to sign in again |
| **Not installed** | The program wasn't found | Select **Install** |
| **Not signed in** | The program is there, but it isn't signed in on this PC. Signing in to the Claude or ChatGPT website doesn't count | Select **Sign in** |
| **Incompatible version** | The program is too old or doesn't fit | Update it, then select **Check again** |
| **Limit reached** | You've used up the allowance for now | Wait for the reset, or use the other AI |
| **Offline** | The program is installed, but its service can't be reached | Check your connection. CoAgree checks again by itself and shows **Ready** once the service is back |
| **Could not check** | Something went wrong while checking | Wait a moment. CoAgree checks again by itself. To check right away, select **Check again** |

If one of them already shows **Ready**, go to step 3. Otherwise:

1. If an AI you want to use shows **Not installed**, select **Install**. CoAgree shows what will be installed and who publishes it. If you agree, select **Agree and install**. This uses Windows Package Manager (winget), which is part of Windows. If that isn't possible, select **View official install guide** and follow the steps there.
2. If it shows **Not signed in**, select **Sign in**. The official page of Claude or ChatGPT opens in your browser. Sign in there. This signs in Claude Code or Codex, not CoAgree, and CoAgree never sees your password.
3. When at least one AI shows **Ready**, select **Get started**.

You can also select **Set up later** and look around first. You'll find the same options in Settings › AI connections.

### Simulation mode

Simulation mode shows how CoAgree works without an account. Simulated A and Simulated B follow a fixed script on your PC. No AI is called and no allowance is used.

- **Turn it on:** on the Welcome page or in Settings › AI connections, open **Other options** and turn on **Try it with simulated AIs**.
- **Turn it off:** use the same switch.

The simulated answers are samples and don't really respond to your request. If you choose a mode that changes files, sample files may be written to the folder you chose.

### Update

CoAgree checks for a new version at startup and every 6 hours. It asks the official CoAgree page on GitHub. Nothing is downloaded until you choose to update.

1. When there is a new version, **New version available** appears next to **Settings** on the left.
2. Select **Settings**. It opens **Updates and about** and shows what's new.
3. Select **Update and restart**. CoAgree downloads the update, checks that the file is complete and unchanged, installs it, and opens again.

If an update inside the app doesn't work, download the new version from the official page, close CoAgree, and run the new installer over the old version.

Your conversations and settings are kept. If a conversation is running, CoAgree asks first, then pauses and saves it. You can continue it after the restart.

If **Check for updates** says **No updates have been published yet**, the official page has no published version that the app can read. Your current version keeps working.

To stop the automatic checks, turn off **Check for updates automatically** in Settings › Updates and about.

### Reinstall or remove

- **Reinstall:** run the installer again. Your data stays.
- **Remove:** in Windows, go to Settings › Apps › Installed apps, find CoAgree, and uninstall it. This removes the app and its shortcuts. Your conversations, settings, and result files stay on your PC. To delete them too, see [Delete your data](#delete-your-data).

---

## 4. Interface overview

CoAgree has a sidebar on the left and a main area on the right. There are three main pages: **Home**, **Projects**, and **Settings**.

### Sidebar

| Item | What it does | Shortcut |
|---|---|---|
| **New conversation** | Opens the home page to write a new request | Ctrl+N |
| **Search** | Finds conversations and actions | Ctrl+K |
| **Home** | Where you describe a task | Ctrl+1 |
| **Projects** | Your folders, with their conversations and memory | Ctrl+2 |
| **Settings** | AI connections, preferences, version | Ctrl+3 or Ctrl+comma |
| **In progress** | Conversations that are working, queued, or waiting for you | |
| **Recent** | Earlier conversations. You can filter them by project. | |
| **View archived and recently deleted** | The archive button next to Recent | |
| **Usage** | Your allowance with each AI company, at the bottom | |
| **Notifications** | Finished, paused, and blocked conversations, at the bottom | |

Ctrl+B hides or shows the sidebar. Ctrl+Enter continues to the next step or starts the task. Ctrl+/ shows every shortcut.

Some keys match the Claude Code and Codex apps:

| Key | What it does |
|---|---|
| @ | Lists files and folders in the working folder. Choose one with the arrow keys and Enter |
| Ctrl+Shift+M | Opens the permission menu |
| Up arrow, in an empty conversation box | Brings back your last message. If an instruction hasn't been applied yet, it's taken back so you can edit it |
| Esc, while the AIs work | Interrupts now. Changed files stay, and **Continue** repeats that step |
| Ctrl+Enter, on a request | Allows the action once. It doesn't work for high-risk actions |
| Esc, on a request | Leaves the request for later |

### Home page

From top to bottom:

1. The request box. Use **Add** to attach files or paste text. You can also drop files, paste a screenshot, or type @ to pick a file from the working folder. The permission menu is next to **Add**.
2. **Try an example**, with sample requests.
3. **Working folder**, where the AIs read and change files. **No folder** is fine when you only need text.
4. **How to collaborate**, with four modes. CoAgree may choose one from your request. It shows **Chosen from your request** and a short reason. You can always change it.
5. **Next**, which opens **Collaboration setup**.

What you typed is kept if you leave the page or close the app.

### Collaboration setup

This page appears before a task starts. You can leave everything as it is and select **Start collaborating**.

| Section | What you decide |
|---|---|
| **AI roles** | Which AI and model takes each role. **Swap roles** exchanges the two AIs. |
| **After they agree** | Only for Consensus. Who carries out the agreed plan: **Same two AIs**, or **Pipeline**. |
| **Review items** | What must be true before the task is complete. If you leave it empty, the AIs set the items from your request. |
| **What will happen** | A summary of what the AIs may read, change, run, and send |
| **Permissions** | When the AIs must ask you first. Not shown for Plan only. |
| **Model setup** | Fixed, Smart, or Custom |
| **Use my skills, MCP and plugins** | Whether your own extensions are loaded. Off by default. |
| **Advanced settings** | Depth, limits, and similar options |

### Conversation page

The top shows the title, the version (such as V1), the status, the working folder, and each AI with its role. Select the version to open **Run history**. See [Versions and run history](#versions-and-run-history). Depending on the state, you'll see **Pause**, **Stop**, or **Continue**. The menu with three dots has **Export handoff…** and **Export JSON record**.

| Tab | What you find there |
|---|---|
| **Discussion** | What each AI did and said, in order. A thin line connects the work, its review, and the fixes. |
| **Result** | The finished document or summary, and more records such as the plan and the review report |
| **File changes** | Every file that was added, modified, or deleted, with a before-and-after comparison and restore |
| **Review** | The review items with their results and evidence, and the issues the AIs raised |

At the bottom is a text box. While the AIs work, it adds an instruction. After they finish, it asks for a further change. You can attach files, drop them, paste a screenshot, type @, and change permissions here. **Interrupt now** stops the current step.

**Show overview** opens a panel with the request, working time, AI calls, and tokens.

### Projects page

Each folder you've used is a project. Select one to see its **Conversations** and **Memory**.

- **Add folder** adds a project.
- **New conversation here** starts a task in that folder.
- **Remove from list** only removes it from CoAgree. The folder and its files stay.

**Memory** holds facts, rules, and decisions that the AIs should know in every task in that folder. Only confirmed entries are given to the AIs. To add one, use **Add memory**, or select text in a result or discussion and select **Remember this**.

### Settings page

| Tab | Options |
|---|---|
| **AI connections** | Status, sign-in, and **Manage** for each AI. **Other options** has the simulation switch and **Choose program location**. |
| **Preferences** | **Theme**, **Language**, **Layout**, **Notifications**, **Closing the window during a conversation**, **Conversations at the same time**, **Where results are saved** |
| **Updates and about** | Version, updates, and product information |

### Usage

**Usage** shows how much of your allowance you've used and when it resets, for each AI company. The figures come from the official programs. If a company doesn't report a figure, CoAgree shows **Not available** or **Unknown** and doesn't guess. When you're offline, you see the last known figures and when they were updated.

### Notifications

**Notifications** lists conversations that finished, paused, or need you. If you're using another window, Windows also shows a notification. It never shows the content of your conversation. You can turn notifications and their sound on or off in Settings › Preferences.

---

## 5. Collaboration modes

You choose the mode on the home page under **How to collaborate**.

| Mode | Short description | Changes your files? | Do you approve the plan? |
|---|---|---|---|
| **Plan only** | Both AIs agree on a plan or text | No | No, but nothing is carried out |
| **Do it now** | One AI does the work, the other checks it | Yes, right away | There is no separate plan |
| **Consensus** | Both AIs agree on a plan first. Then they do the work and check it, or hand the plan to Pipeline. | Yes, after both agree | No. Work starts by itself once the AIs agree. |
| **Pipeline** | Separate roles plan, do, and review | Yes, after the plan is approved | Yes by default. You can turn this off. |

In every mode except Plan only, the AIs may still stop to ask before a risky action. See [Permissions](#permissions).

### Which mode should I choose?

- You need advice, a comparison, or a text: **Plan only**
- The task is small and clear: **Do it now**
- The task is large, or a wrong direction would cost a lot of time: **Consensus**
- You want to approve the plan yourself, or choose who does each stage: **Pipeline**
- You already have a finished plan: **Pipeline**. See [Use your own plan](#use-your-own-plan).
- The direction needs discussion and many steps follow: **Consensus**, with **Pipeline** under **After they agree**
- You aren't sure: start with **Plan only**. If you like the plan, select **Execute this plan** afterward.

#### How CoAgree suggests a mode

1. CoAgree first uses simple rules on your computer. This uses no AI. The rules understand Chinese and English.
2. If the rules can't tell, you can answer **What would you like to get?**, choose a mode yourself, or select **Next**. With **Next**, CoAgree asks a light model of an AI you're signed in to, once. Only the text of your request is sent, not your files. Select **Skip** if you don't want to wait.
3. The suggestion appears with its reason. To use another mode, choose it on the home page. If an AI made the suggestion, the reason is on the next page, and **Change** takes you back. After you choose, CoAgree doesn't change it.

If no light model is available, you're offline, or your allowance is low, CoAgree doesn't ask and keeps the mode shown. A suggestion can be wrong. Your choice always counts.

### Plan only

- **Purpose:** agree on a plan, an article, or advice without touching your files.
- **Problem it solves:** you don't know where to begin, or want a second opinion before anything happens.
- **What happens:** both AIs look at the request separately. The lead writes a version. The other AI reviews it. They revise it until both accept the same version.
- **Good for:** plans, outlines, comparisons, reviews of existing text, short posts.
- **Not good for:** tasks that must produce or change files in your folder.
- **Changes files:** no. The result is saved with the conversation.
- **Your approval:** not needed. You're only asked if the AIs can't settle something.
- **Example:**
  1. On the home page, type: "Plan a book club for 20 people, including the agenda, roles, timeline, and budget."
  2. Leave Working folder on **No folder**.
  3. Select **Plan only**, then **Next**.
  4. Select **Start collaborating**.
  5. When it's finished, open **Result**.
- **Difference:** it's the only mode that never changes files in your folder.

### Do it now

- **Purpose:** get a clear task done, with a second AI checking it.
- **Problem it solves:** you know what you want and don't need a separate plan.
- **What happens:** the lead does the work. CoAgree runs the agreed checks, if there are any. The reviewer checks the result. The lead fixes what didn't pass, until both accept the same version.
- **Good for:** correcting a document, a small fix in code, a clear conversion.
- **Not good for:** large or vague tasks, where the AI might start in the wrong direction.
- **Changes files:** yes, soon after you start.
- **Your approval:** not needed to start. Risky actions still ask.
- **Example:**
  1. Copy the file you want to change to a new folder.
  2. Choose that folder as the Working folder.
  3. Type: "Correct the spelling in welcome.md. Don't change the meaning or the headings."
  4. Select **Do it now**, then **Next**, then **Start collaborating**.
  5. When it's finished, open **File changes** and compare.
- **Difference:** there's no planning stage, so it's the most direct mode.

### Consensus

- **Purpose:** agree on the direction first, then do the work.
- **Problem it solves:** on a larger task, a wrong start means doing it all over again.
- **What happens:** both AIs plan as in Plan only. When both accept the plan, it's locked, and the work starts by itself. The result is then checked and fixed as in Do it now.
- **Who does the work:** under **After they agree**, keep **Same two AIs**, or choose **Pipeline**. See [Consensus, then Pipeline](#consensus-then-pipeline).
- **Good for:** reports from several sources, new tools, changes that affect many files.
- **Not good for:** tiny tasks. It takes more time and allowance.
- **Changes files:** yes, but only after both AIs accept the plan.
- **Your approval:** you aren't asked to approve the plan. If you want that, choose the Pipeline mode, or start with Plan only.
- **Example:**
  1. Choose the folder with your material.
  2. Type: "Use these files to write a three-page report. Start with the conclusions, then the evidence, and end with what's uncertain."
  3. Select **Consensus**, then **Next**.
  4. Under **Review items**, add: "Every conclusion can be traced to the material."
  5. Select **Start collaborating**.
- **Difference:** two agreements are needed, one on the plan and one on the result.

### Pipeline

- **Purpose:** give planning, doing, and reviewing to separate roles, with a plan you approve.
- **Problem it solves:** the task has clear stages, or you want control before any file changes.
- **What happens:** the Planner writes a plan, you approve it, the Executor does the work, and the Reviewer checks it. If it doesn't pass, it goes back for fixes and is reviewed again.
- **Good for:** sorting a folder, building something from a plan, choosing a different model for each stage.
- **Not good for:** quick questions, or when you want both AIs to agree. Pipeline has one reviewer.
- **Changes files:** yes, after the plan is approved. Only the Executor changes files.
- **Your approval:** on by default. Turn off **Confirm the plan before work starts** if you don't want it.
- **Example:** see [Pipeline, a complete example](#a-complete-example).
- **Difference:** it ends with **Review passed**, not with an agreement between two AIs.

### Consensus, then Pipeline

Two AIs agree on the plan, then a Planner, an Executor, and a Reviewer carry it out. It stays one conversation, and you don't copy anything.

There are two ways to start it:

- **From the beginning:** choose **Consensus**, select **Next**, and under **After they agree** choose **Pipeline**. Set the AI and model for each role.
- **After Plan only:** open the finished conversation and select **Execute this plan**. Under **How to carry it out**, choose **Pipeline**, then **Start collaborating**. Nothing starts until you select it.

What to expect:

- The agreed plan is kept word for word. The Planner only splits it into steps.
- You aren't asked to approve the plan again, because both AIs accepted it and you chose this way of working.
- If a role finds that the plan can't be carried out, it goes back to the two AIs, with the reason. After they agree again, the work continues.
- If you add an instruction during the work, the plan changes. You're then asked to approve the new version.
- It ends with **Review passed**.

---

## 6. AI roles and model configuration

### Roles

| Role | Used in | What it does |
|---|---|---|
| **Lead** | Plan only, Do it now, Consensus | Writes the plan or does the work, and fixes it |
| **Plan lead** and **Plan reviewer** | Consensus, then Pipeline | Agree on the plan. They don't change files. |
| **Reviewer** | All modes | Checks independently, raises issues, and suggests improvements |
| **Planner** | Pipeline | Understands the request and sets the plan and direction. With an agreed plan, it only splits the plan into steps. |
| **Executor** | Pipeline | Carries out the plan and makes the fixes |

In the discussion you may also see **Reviser**. It marks the step in which the Executor fixes what the review found.

### Choose the AI for each role

1. On the home page, describe the task and select **Next**.
2. Under **AI roles**, open the list on each card and choose **Claude Code** or **Codex**.
3. To exchange the two, select **Swap roles**. Pipeline doesn't have this button. Choose the AI on each card.

If the discussion gets stuck, the AIs may exchange roles themselves. To prevent this, open **Advanced settings**, set **Depth** to **Custom**, and turn off **Swap roles if the discussion stalls**.

### Choose a model

1. On a role's card, open **Model**.
2. Choose a model. The list comes from the official program and depends on your account.
3. If the model supports it, choose a **Reasoning effort**. Higher usually means more careful, slower work that uses more allowance.

If you aren't sure, keep **Official default**.

**Two models from one company:** choose the same AI on both cards and give each its own model. They share one allowance. If both roles use the same model, CoAgree tells you that it's a self-check.

### Fixed, Smart, and Custom

You find these under **Model setup**.

| Setup | How models are chosen | Choose it when |
|---|---|---|
| **Fixed** | Each role keeps its chosen model from start to finish. This is the default. | You want something simple and predictable |
| **Smart** | CoAgree picks from the models you allow, based on the stage, the difficulty, and your preference. It shows which model was used and why. | You want lighter models for simple work and stronger ones for planning, review, and hard work |
| **Custom** | You choose a model for each role and stage | You know which model you want where |

With **Smart**:

- Only the models you select under **Allowed models** are used.
- **Execution preference** can be **Thorough**, **Balanced**, or **Lightweight**. Review standards and safety stay the same.
- **Task difficulty** can be **Auto**, **Simple**, **Standard**, or **Complex**.
- After repeated failed reviews, a stronger model takes over, if you allowed one.
- The labels **Stronger**, **Standard**, and **Lighter** compare models within your list. Equal labels don't mean that models from different companies are equally capable. You can change the labels.

### Ability and cost

- Stronger models and higher effort usually use up your allowance faster.
- Make the reviewer at least as strong as the model that does the work. Otherwise it may miss problems. CoAgree shows advice when a setup looks risky.
- For simple work, a standard or lighter model is often enough.
- CoAgree doesn't show prices. Anthropic and OpenAI set them.

### Change a model during a task

1. On the conversation page, select the adjust button next to the AI. In Pipeline, select the step first, then **Adjust**.
2. Choose a model and select **Apply**.
3. The change takes effect in the next round. The new model reviews the current version again and doesn't take over earlier approvals.

---

## 7. Autonomous discussion and consensus

This chapter is about Plan only, Do it now, and Consensus. For Pipeline, see [chapter 8](#8-pipeline).

### How the AIs reach a result

1. The lead writes a plan or does the work.
2. The reviewer checks that exact version against your request and the review items.
3. If something is wrong, the reviewer names the problem. The lead fixes it or explains why it disagrees.
4. The reviewer checks the new version. The AI that raised an issue decides whether it's settled.
5. The lead confirms the final version. The task is complete when both accept the same version and all required review items pass.

You don't have to pass messages between them.

### Rounds

A round is one version and its review. You don't set the number of rounds. The AIs continue as long as they make progress.

- When they stop making progress, they try another approach. Examples are focusing on the open issues, exchanging roles, or comparing alternatives.
- If that doesn't help either, the task pauses, saves the result, and asks you.
- Limits only prevent endless work. By default, a task pauses after 180 minutes of working time or 60 AI calls. Reaching a limit never means that the task is complete.

### How a task can end

| Label | Meaning | What to do |
|---|---|---|
| **Both agents agree** | Both AIs accept the same version, and all required review items passed | Check the important parts yourself |
| **Agreed with reservations** | Both accept it, but minor comments remain that don't block completion | Read the comments. Ask for a change if one matters to you. |
| **Finished with your decision** | You made the key choice, so it doesn't count as an agreement between the AIs | Make sure that your choice still fits |
| **No agreement** | Major disagreements remain. The result and both views are saved. | Add information, or try another model |
| **Review passed** | Only in Pipeline. The reviewer accepted the version. | Check the important parts yourself |

If a review doesn't pass, the task isn't over. The work goes back for fixes and is reviewed again.

### When the AIs wait for you

| What you see | What it means | Your options |
|---|---|---|
| **Your decision is needed** | The AIs tried different approaches and still disagree on something major | Compare cost, time, risk, and impact. Choose an option, describe your own, select **Discuss again**, or end with the disagreement report. |
| **Your confirmation is needed** | The AIs can't check something themselves, such as conditions on site | Open **Review and confirm**. Mark each item as passed or failed. |
| **Only minor comments remain** | Nothing left has to be fixed | Select **Accept and finish** or **Keep discussing** |
| **Round limit reached without consensus** | You set a round limit, and it was reached | Continue, or finish with open items |
| **The AI needs information from you** | Something is missing that only you can provide. It asks once instead of guessing | Read the question, type **Your reply**, and select **Send and continue**. Or select **Continue without replying**. |
| An approval card with **Allow once** and **Deny** | An AI wants to do something that needs your permission | Read what it does. If you don't understand it, select **Deny**. |

### Review items

Review items are the conditions a result must meet. Good items are specific.

1. In the setup, find **Review items** and select **Customize**.
2. Type an item and select **Add**. Or use **Suggest items**, which asks an AI and uses a little of your allowance. Or choose one of the **Review templates**: More natural writing, Research and summaries, Plans and proposals, or Code quality.
3. For each item, choose **Required** or **Optional**, and say what counts as met.
4. Choose how to judge it: **Met or not met**, or **Score 1 to 5** with a passing score.

Only required items can block completion. To reuse your items, select **Save as template…**.

To have existing text checked instead of writing something new, attach it, set it to **Plan or content to revise**, and under **Where to start** choose **Review existing content**. If you chose a folder, you can also choose **Review what is in the folder**.

---

## 8. Pipeline

### The steps

```text
Planner → Approve plan (you) → Executor → Reviewer → Review passed
   ↑                               ↑          │
   └── new plan, if needed         └── fixes ─┘
```

| Step | Who | What happens |
|---|---|---|
| 1. Plan | **Planner** | Writes a plan with work items, risks, and review items. No files change. |
| 2. Approve | You | Approve, edit, or send back the plan |
| 3. Do | **Executor** | Carries out the plan. This is the only role that changes files. |
| 4. Check | CoAgree | Runs check commands such as tests, if there are any, and gives the real outcome to the reviewer |
| 5. Review | **Reviewer** | Checks the result. It doesn't change files. |
| 6. Fix | **Executor** | Fixes what didn't pass. Then steps 4 and 5 run again. |

If the reviewer says "passed" but a required check failed, the task isn't complete.

### Create and approve a plan

1. Choose **Pipeline** on the home page and select **Next**.
2. Choose a template: **Balanced**, **Thorough**, **Lightweight**, or **Two providers**. You can also set each role yourself. The template then shows **Custom**.
3. Keep **Confirm the plan before work starts** on if you want to approve the plan.
4. Select **Start collaborating**.
5. When you see **The plan is ready for your approval**, read the work items and risks. Open **Full plan** for the details.
6. Choose one:
   - **Approve and start** begins the work.
   - **Edit plan** lets you change the text. Your version is used as it is.
   - **Send back** returns it to the Planner with your reason.

### Use your own plan

You don't need a discussion first.

1. On the home page, paste the plan into the request box and select **Mark as content to revise**. You can also add a Markdown or text file and set it to **Plan or content to revise**.
2. In the request box, say what to do with it, such as "Carry out this plan".
3. Choose the Working folder, select **Pipeline**, then **Next** and **Start collaborating**.

If your plan can be carried out as it is, the Planner keeps your text and only splits it into steps. If something important is missing, it completes the plan and says why. Either way, you approve it before files change, unless you turned that off.

### When a review doesn't pass

You usually don't have to do anything. The Executor fixes the problems and the Reviewer checks again. There's no limit on the number of fixes by default.

If the fixes stop helping, CoAgree first focuses on the open issues, then has a new plan made. If you turned on **Upgrade the model when fixes do not help**, a stronger model that you chose can take over. After that, the task pauses with **Fixes are not making progress**. You can then:

- type details under **Add details (optional)**
- select **Keep fixing**, **Plan once more**, or **Try again**, depending on what is offered
- change the model
- select **Finish with open items**. The result is saved and marked **Review not passed**.

### Your own acceptance conditions

Use [review items](#review-items). They work the same way in every mode. For code, name the command that must succeed, such as "npm test passes".

### Add an instruction while it runs

Type in the box at the bottom and select **Send**. You don't have to pause. The instruction is applied between two steps. Until then it's listed above the box, where you can edit it or take it back. In Pipeline, a new instruction leads to an updated plan, and earlier approvals no longer count.

### See the progress

The bar at the top shows each role as **Waiting**, **In progress**, **Done**, **Needs attention**, or **Paused**. Select a role to see its current step, work items, changed files, checks, model, time, and token usage. Work items marked "Reported done" are what the Executor says. The review decides.

### A complete example

Goal: sort a folder of notes without losing anything.

1. Make a copy of the folder.
2. On the home page, choose the copy as the Working folder.
3. Type: "Sort these text files by year and topic, give them consistent names, and write a list of where each file went. Don't delete any files."
4. Select **Pipeline**, then **Next**.
5. Choose the template **Two providers** if you have both accounts. Otherwise choose **Balanced**.
6. Under **Review items**, select **Customize** and add: "The number of files is the same as before, not counting the list" and "The list includes every file".
7. Select **Start collaborating**.
8. Read the plan. If a folder name is wrong, select **Edit plan** or **Send back**. If it's fine, select **Approve and start**.
9. If an approval card appears, read it before you allow anything.
10. When you see **Review passed**, open **File changes** and check the list yourself.

---

## 9. Working folders and file management

### Choose a folder

On the home page, under **Working folder**, select **Choose a folder…**, **Create a folder…**, or a folder you've used before.

- Start with a copy of your files.
- Choose a small folder with only what the task needs. A whole drive can't be used. A folder can have up to 50,000 files.
- Don't choose your desktop or Documents folder. They contain many files that the task doesn't need.
- Network drives aren't recommended.

### With or without a folder

| | With a folder | **No folder** |
|---|---|---|
| What the AIs can read | Files in the folder, except excluded ones | Only the files you add |
| Where results go | In that folder | In `Documents\CoAgree`, with one folder per conversation |
| Where the conversation is stored | In a `.coagree` folder inside the folder | In CoAgree's own data folder |
| Good for | Working on files | Text, plans, and advice |

You can change the location for conversations without a folder in Settings › Preferences › **Where results are saved**.

### Add files to a request

- Select **Add**, then **Choose files…**. You can also drop files or paste a screenshot.
- Paste long prompts straight into the request box. If the text is a plan to keep word for word or an article to edit, select **Mark as content to revise** below the box. Otherwise leave it as it is.
- You can also write the full path of a file or folder in the request. The AIs can read it without asking, even outside the Working folder.
- The text of Word documents (`.docx`) that you attach or mention is given to both AIs. Pictures and comments aren't included.
- You can add up to 50 files. A folder can't be added as a file. Choose it as the Working folder instead.
- For Markdown, text, JSON, and YAML files, choose how to use each one: **For reference** or **Plan or content to revise**.

### Permissions

Choose before you start, under **Permissions**:

| Choice | What happens |
|---|---|
| **Auto** (default) | The AIs read files on your PC without asking. While work is carried out, the automatic permissions built into Claude Code and Codex decide what needs to stop. CoAgree explains this once before you first use it |
| **Ask when needed** | The AIs can read the Working folder and the places named in your request, change files in the folder, and run ordinary commands such as tests. They ask before reading other places and before actions such as deleting, publishing, or using the network |
| **Skip prompts** | Almost everything runs without asking, including changes outside the Working folder and network use. You confirm it every time, and it applies to one conversation only |
| **Custom** | You set each rule yourself |

Plan only never changes files, so it only offers **Auto** and **Ask when needed**. Places that may hold sign-in data still ask first while the AIs plan and review. If an AI can't use **Auto** at the moment, CoAgree says so and that AI asks you when needed.

When an approval card appears, it shows what the AI wants to run and what it may affect:

- **Allow once** allows only this action.
- **Allow for this conversation** also allows the same kind of request later in this conversation, such as reading other files outside the Working folder. It isn't offered for high-risk actions.
- **Deny** blocks it. The AI looks for another way or reports that it couldn't do it.

To set the rules yourself, choose **Custom** under **Permissions**:

- **Let the AIs read files outside the working folder:** off by default in Custom, unless Auto was selected before.
- **Allow ordinary commands:** turn it off to be asked before every command that runs while files may change.
- **Let commands use the network:** off by default.
- **Files the AIs may not read:** one file or folder per line. By default this covers `.env` files, common key and certificate files, and a folder named `secrets`.
- A permission mode for each AI. Some modes, such as **Bypass permissions** in Claude Code or **Full access** in Codex, remove important protection. CoAgree asks you to confirm them. Don't use them unless you fully understand the risk.

Planning and reviewing are always read-only.

**Important on Windows:** Claude Code has no command sandbox on native Windows. A command that you allow runs with the rights of your Windows account and can affect things outside the working folder. Don't use CoAgree on projects you don't trust.

### See what changed

1. Open **File changes** on the conversation page.
2. Select a file name to compare it before and after.

The content of sensitive files isn't shown. Very large or binary files can't be compared.

### Restore files

1. If the task is still running, select **Pause** first.
2. In **File changes**, select **Restore** for one file or **Restore all**.
3. Confirm. The files return to how they were before the AI first changed files in this version. Each follow-up request starts a new version with its own starting point. To go back further, use an earlier version in [Run history](#versions-and-run-history).

What you should know:

- **Your own edits can be lost.** Restoring may also undo files you changed or added while the AIs were working.
- Files the AI added are deleted directly. They don't go to the Recycle Bin.
- A renamed file counts as one deleted file and one added file. Restore both.
- After restoring, you can't go back to how the files were just before.
- A file that was changed after the conversation isn't overwritten. It shows **Changed since**.
- Some things can't be restored: files that were already over 100 MB, excluded sensitive files, tool folders such as `.git` and `node_modules`, build output, and anything outside the folder, such as installed programs or sent messages.

### Avoid unwanted changes

1. Keep a backup of important files somewhere else. Restore isn't a backup.
2. Work on a copy.
3. Choose **Plan only** if you just want advice.
4. Say in your request what must not change.
5. Use Pipeline if you want to approve the plan first.
6. Don't edit files in the folder while the AIs are working.

---

## 10. Session and task management

### Start and organize tasks

- **New task:** select **New conversation**.
- **Same settings again:** open the menu of a conversation in the sidebar and select **New with the same settings**.
- **Rename**, **Archive**, and **Delete** are in the same menu.
- Archived conversations are under **View archived and recently deleted**.

### Several tasks at the same time

You can run several conversations at once. The automatic limit is 2 to 6, depending on your PC's memory. You can set 1 to 8 in Settings › Preferences › **Conversations at the same time**. They share your allowance, so more tasks use it up faster.

A task shows **Queued** when it has to wait:

- the limit is reached
- another conversation is changing the same folder
- the AI is close to its usage limit

It starts by itself when it's its turn.

### Pause, stop, and continue

| Action | What happens |
|---|---|
| **Pause** | The current step finishes and is saved. Nothing new starts. To stop right away, select **Interrupt now**. That step is repeated when you continue. |
| **Keep going** | Takes back a pause that hasn't happened yet |
| **Stop** | Stops all AIs. The discussion and the changed files are kept. Changes aren't undone. |
| **Continue** | Goes on from the saved progress. This also works after you stopped a task or restarted CoAgree. |

There's no separate Cancel button for a running task. Use **Stop**. To undo file changes, use **Restore all** afterward.

### Add instructions

While the AIs work, type in the box at the bottom and select **Send**. The instruction applies at the next safe point. After the task is finished, use the same box to ask for a further change. The conversation continues with the same files and history, as a new version. The earlier one is kept.

After Plan only, select **Execute this plan** to have the plan carried out. Choose **Same two AIs** or **Pipeline**. CoAgree shows what will happen before it starts.

### Versions and run history

Each time you run a conversation, CoAgree keeps it as its own version: V1, V2, and so on. A finished version isn't changed or replaced by a later one. It keeps its own discussion, plan, reviews, results, and file changes.

| Starts a new version | Stays in the same version |
|---|---|
| A new request after the task is finished | **Pause** and **Continue**, or restarting CoAgree |
| **Execute this plan** | Trying again after a connection problem |
| **Run again**, with the same or different settings | Fixes after a review |
| **Continue from here** in an earlier version | An instruction you add before the task is finished |

To open **Run history**, select the version next to the title, such as V2. Choose a version on the left to read it. The menu with three dots has more:

- **Run again** uses the same request and settings. **Change settings and run again…** lets you change them first, such as the models. Both use your AI allowance.
- **Compare with another version** shows the differences in settings, documents, and files.
- **Restore files from this version…** puts the files that this version changed back to how they were when it finished. Files you changed yourself aren't overwritten.
- **Export Markdown…** saves the version as one file.

**Continue from here** is on earlier finished versions. It starts a new version from that plan and result. All other versions stay.

What you should know:

- Reading, comparing, and exporting happen on your PC. They work offline and don't use your AI allowance.
- While a conversation is running, you can read and compare versions. Pause it before you run again or restore.
- The versions share one working folder. The folder holds the files as the latest work left them. CoAgree keeps a copy of what each version changed, except files that are too large or excluded.
- Conversations from before 0.2.0-beta.6 appear as V1, marked **Record from before the update**. Details that weren't recorded then show as none or unknown.
- After you continue a conversation in this version, 0.2.0-beta.5 and earlier can't open it anymore.

### Close the window or restart

When you close the window while a task runs, CoAgree asks what to do. You can keep it running in the background, or pause and close. You can set a fixed answer in Settings › Preferences.

- Tasks only run while CoAgree is running and your PC is awake.
- If CoAgree or your PC closes unexpectedly, the task is paused when you open CoAgree again. Select **Continue**. Files are checked for changes first.

### Find earlier work

- Look under **Recent**, or filter by project.
- Press Ctrl+K and type a word from the conversation.
- For an earlier run of the same conversation, open **Run history**.
- History, results, and settings also work offline.

### Delete and recover

Deleted conversations stay in **Recently deleted** for 30 days, and you can restore them during that time. Files in your project folder aren't deleted. When you delete a conversation, you can choose to delete the matching Claude Code and Codex records too. Only the records that CoAgree created for that conversation are affected.

### Notifications for tasks

You get a notification when a task finishes, pauses, or needs you while you're using another window.

---

## 11. Advanced features

### What is built in, and what isn't

| Feature | In CoAgree? | Details |
|---|---|---|
| Your own skills, MCP servers, and plugins during a task | Yes, off by default | See below |
| Managing MCP servers and plugins | Yes | Settings › AI connections › **Manage** |
| Turning skills on or off | Only for Codex | For Claude Code, you can view the list of commands and skills |
| Creating or editing a skill | No | Use Claude Code, Codex, or a text editor |
| Usage display and limits | Yes | See below |
| Permission modes of Claude Code and Codex | Yes | Collaboration setup › **Permissions** |
| Goal feature of Claude Code or Codex | No | See [Long tasks and goals](#long-tasks-and-goals) |
| Slash commands typed into a request | No | They're treated as ordinary text |
| Cloud sessions, remote control, worktrees | No | Use the official programs |

### Skills, MCP, and plugins

CoAgree doesn't come with any skills, MCP servers, or plugins. It can use the ones you already set up in Claude Code or Codex.

1. In the setup, turn on **Use my skills, MCP and plugins**.
2. Only do this for folders you trust. It also loads the settings that belong to the project.
3. Choose the MCP servers you want for each AI that may change files. None are selected at first. The list shows where each one comes from and what it runs or connects to. Servers you leave unchecked don't load, including services connected to your Claude or ChatGPT account and servers that come with the project.
4. MCP servers don't start during planning or review.
5. Actions that your own settings already allow won't ask again.

Your choices apply only to that conversation. To review or revoke them, open that AI's settings in the conversation. Changes take effect from the next round. If a server's settings change later, CoAgree shows you the new command and asks again before loading it. Conversations from earlier versions load no MCP servers until you choose them.

MCP servers run with your computer account's permissions. The Claude Code and Codex sandboxes don't limit them, and CoAgree doesn't isolate them. They may access files outside the working folder, system resources, and the network. CoAgree tells you this before you choose and each time it asks. Codex may not ask before using a tool that describes itself as read-only.

The reviewer can't use MCP. Instead, CoAgree records what each MCP tool actually returned and gives it to the reviewer, so it can check the sources. That AI may be from another company. Secrets and personal data that CoAgree recognizes, such as email addresses and phone numbers, are hidden. Names and postal addresses can't be recognized. Long results are shortened. Even so, don't use servers whose results you wouldn't want to share with both AIs.

To manage them, go to Settings › AI connections, select **Manage** next to an AI, and look under **MCP servers** or **Plugins**. There you can add, authorize, or remove a server, and find, install, or remove a plugin. These changes affect the official program itself, so they also apply when you use it outside CoAgree. CoAgree tells you this before it makes a change.

CoAgree can't check what your extensions do with your data, so use only the ones you trust.

### Web search

By default, the AIs don't look things up online. To allow it, open **Model** on an AI's card in the setup and turn on **Allow web lookup** for Claude Code or **Allow web search** for Codex. Ask for sources, and check them.

### Usage and limits

- **Usage** at the bottom of the sidebar shows your allowance with each company.
- **See usage details** in the overview of a conversation shows calls and tokens by role, stage, and model. These are the figures the official programs reported.
- To limit a task, open **Advanced settings**, set **Depth** to **Custom**, and set a **Maximum working time (minutes)**, **Maximum AI calls**, **Token limit**, or **Subscription limit**. At a limit, the task pauses and is saved.
- **Summarize conversation** asks an AI to shorten its earlier conversation, so that later rounds use less. It's available when the task is paused or finished, and uses a small part of your allowance.

**Continue after the limit resets:** if an AI reaches its limit, the task pauses. With **Continue automatically after limits reset** turned on, CoAgree checks your sign-in and allowance after the reset and then continues. CoAgree must stay open and your PC must stay awake.

### Depth

**Depth** is in **Advanced settings** for Plan only, Do it now, and Consensus.

| Depth | Effect |
|---|---|
| **Quick** | Changes the approach or asks you sooner |
| **Standard** | The default. Finishes once the required items pass. |
| **Thorough** | Settles minor comments too, and tries longer when stuck. Uses more. |
| **Custom** | You set the limits yourself |

### Long tasks and goals

CoAgree doesn't have a feature called Goal, and it can't start the Goal feature of Claude Code or Codex. To keep the AIs working toward a goal, use what CoAgree offers:

1. Write the goal in the request.
2. Add required review items that describe when it's reached.
3. Choose Consensus or Pipeline.
4. Set **Depth** to **Thorough**, or raise the limits. For Pipeline, look under **Fixes, upgrades, and limits**.
5. Turn on **Continue automatically after limits reset** if it's offered.

The AIs then continue while there is progress. They still stop at a limit, when they're stuck, or when they need your permission.

---

## 12. Practical use cases

All examples are made up. Change them to fit your task.

### Case 1: Turn meeting notes into minutes

- **You need:** clear minutes from rough notes.
- **Mode:** Do it now
- **Roles:** any AI as Lead, the other as Reviewer
- **Steps:**
  1. Put the notes, for example `notes.txt`, in a new folder and choose it.
  2. Request: "Turn notes.txt into minutes.md with decisions, tasks, owners, and dates. If something isn't in the notes, write To be confirmed."
  3. Review item: "Every decision and date is in the notes or marked as To be confirmed."
  4. Start, then compare the minutes with your notes.
- **You get:** a `minutes.md` file you can copy into an email or document.
- **Watch out for:** names that sound alike, and personal details that shouldn't go to an AI service.

### Case 2: Write and improve marketing copy

- **You need:** three friendly posts for a neighborhood café.
- **Mode:** Plan only
- **Roles:** Lead writes, Reviewer checks tone and claims
- **Steps:**
  1. Choose **No folder**.
  2. Request: "We run a neighborhood café and want more guests on weekday afternoons. Write three friendly posts of up to 60 words each."
  3. Review items: "No offers or times that I didn't mention" and "Each post has a different focus".
  4. Start. If one post isn't right, type what to change at the bottom.
- **You get:** three posts you can copy from **Result**.
- **Watch out for:** claims you can't support. Rules for advertising differ by country.

### Case 3: Review a proposal

- **You need:** honest feedback before you send a proposal.
- **Mode:** Plan only
- **Roles:** a strong model as Reviewer
- **Steps:**
  1. Attach the proposal. If it's a Markdown or text file, set it to **Plan or content to revise**.
  2. Request: "Read this as a manager with a tight budget. Find what doesn't make sense, what lacks evidence, and what people will question. Suggest improvements."
  3. Review items: "Every problem names the section it's in" and "Facts and suggestions are kept apart".
  4. Start.
- **You get:** a list of problems and suggestions in order of importance. Your original file isn't changed.
- **Watch out for:** confidential content. Remove it first.

### Case 4: Research and summarize a topic

- **You need:** a summary with sources.
- **Mode:** Plan only
- **Roles:** two companies if possible, so that the reviewer is more independent
- **Steps:**
  1. In the setup, open **Model** on both cards and turn on web lookup or web search.
  2. Request: "Compare three common ways to insulate an old house. For each, give cost factors, benefits, and risks. Name your sources."
  3. Apply the review template "Research and summaries".
  4. Start. If an AI asks to use the network, check what it wants to open.
- **You get:** a comparison with sources and open questions.
- **Watch out for:** sources that don't exist or don't say what is claimed. Open the important ones yourself.

### Case 5: Plan and write a report

- **You need:** a report based on your own material.
- **Mode:** Consensus
- **Roles:** a strong Lead and an equally strong Reviewer
- **Steps:**
  1. Put copies of your material in one folder and choose it.
  2. Request: "Use these files to write report.md, about three pages. Start with the conclusions, then the evidence, and end with what's uncertain."
  3. Review items: "Every conclusion names the file it's based on" and "Uncertain points are marked".
  4. Start. The AIs agree on an outline first, then write.
- **You get:** a report in Markdown that you can copy into Word or another tool.
- **Watch out for:** scanned documents and complex spreadsheets. The AIs may not read them completely. Text files work best.

### Case 6: Create and review code

- **You need:** a small tool, or a fix with a second opinion.
- **Mode:** Consensus for something new, Do it now for a small fix
- **Roles:** a coding model you trust as Lead, the other company as Reviewer
- **Steps:**
  1. Choose the project folder. Commit or back up your work first.
  2. Request: "The app crashes when someone enters an empty name. Find the cause, fix it, and add a test. Don't change anything else."
  3. Review items: "All tests pass" and "Only files related to the problem are changed".
  4. Start. Read the approval cards.
  5. Look through **File changes** before you use the code.
- **You get:** the fixed code and a list of every change.
- **Watch out for:** commands with side effects. Don't use projects from people you don't trust.

### Case 7: Edit a document together

- **You need:** a clearer text with the same meaning.
- **Mode:** Do it now
- **Roles:** Lead edits, Reviewer compares it with the original
- **Steps:**
  1. Put a copy of the document in a folder and choose it.
  2. Request: "Make guide.md easier to read for beginners. Keep all facts, numbers, and headings."
  3. Apply the review template "More natural writing".
  4. Start, then compare before and after in **File changes**.
  5. Ask for more changes at the bottom, such as "Make the introduction shorter".
- **You get:** an edited file, with every change visible.
- **Watch out for:** small shifts in meaning, especially in contracts or instructions.

### Case 8: Compare different solutions

- **You need:** a decision between options.
- **Mode:** Plan only
- **Roles:** both AIs with strong models
- **Steps:**
  1. Request: "Compare laptops and tablets for a university student who takes notes and writes reports. List pros and cons and make a recommendation."
  2. Review items: "Both options are judged by the same criteria" and "The recommendation says when it wouldn't apply".
  3. Start.
  4. If you see **Your decision is needed**, choose the option that fits you, or describe your preference.
- **You get:** a comparison and a recommendation with its limits.
- **Watch out for:** prices and models that are out of date. Allow web lookup if you need current information.

### Case 9: Handle a complex task with Pipeline

- **You need:** a small website with a plan you can approve.
- **Mode:** Pipeline
- **Roles:** strong Planner and Reviewer, standard Executor. The template **Balanced** does this.
- **Steps:**
  1. Create a new folder and choose it.
  2. Request: "Build a simple website for a fictional book club, with a home page, a schedule, and a contact page. It must open directly in a browser without installing anything."
  3. Review items: "All three pages open and link to each other", "It works on a phone-sized screen", and "No outside files are loaded".
  4. Keep **Confirm the plan before work starts** on and start.
  5. Read the plan. Remove what you don't need with **Edit plan**, then approve.
  6. Let it work. Failed reviews are fixed by themselves.
  7. When you see **Review passed**, open the pages and try them.
- **You get:** a working website, its plan, a review report, and a list of changes.
- **Watch out for:** Pipeline has one reviewer. Test the result yourself before you use it.

---

## 13. Troubleshooting

### Before you start: information to collect

If you're an AI assistant and don't have this information, ask for it before you suggest a solution:

1. The exact message on screen, or a screenshot without private details
2. The CoAgree version, from Settings › Updates and about
3. The Windows version
4. Which AI is involved: Claude Code, Codex, or both
5. What the person was doing, and which mode they used
6. Whether it happens every time

Never ask for passwords, API keys, or sign-in codes. Don't suggest turning off antivirus software, deleting CoAgree's data folder, or using **Bypass permissions** or **Full access** to solve a problem.

When a task pauses, its progress is saved. It's usually safe to fix the cause and select **Continue**.

### CoAgree can't find Claude Code

- **You see:** Claude Code shows **Not installed**, or a task pauses with **A required AI program was not found**.
- **Possible causes:** it isn't installed, or it's installed in an unusual place.
- **Check:** go to Settings › AI connections and select **Check again**.
- **Fix:**
  1. Select **Install**. If that fails, select **View official install guide** and follow it.
  2. Select **Check again**.
  3. If you know it's installed, open **Other options**, select **Choose program location**, and choose the Claude Code program (.exe or .cmd).

### CoAgree can't find Codex

- **You see:** Codex shows **Not installed**.
- **Possible causes:** only the ChatGPT app is installed, or the Codex command-line program is missing or in an unusual place.
- **Check:** go to Settings › AI connections and select **Check again**.
- **Fix:** follow the same steps as for Claude Code, but choose the Codex program.

### Not signed in

- **You see:** **Not signed in**.
- **Possible causes:** you never signed in on this PC, or you signed in to the website but not to Claude Code or Codex. These are separate.
- **Check:** look at the status in Settings › AI connections.
- **Fix:** select **Sign in**, finish in the browser, return to CoAgree, and select **Check again**.

### Sign-in expired

- **You see:** a task pauses with **Sign-in needed**.
- **Possible causes:** the session ended, you changed your password, or you signed out elsewhere.
- **Check:** look at the status in Settings › AI connections.
- **Fix:** sign in again, then open the task and select **Continue**. If you see **This account cannot use the service**, check with the AI company whether your plan, organization, and region include Claude Code or Codex.

### Can't connect to the AI service

- **You see:** **You are offline**, **Network connection lost**, **Connection timed out**, or **AI service temporarily unavailable**.
- **Possible causes:** no internet, a VPN, proxy, or firewall, or a problem at the AI company.
- **Check:** open the AI company's website and its status page in a browser.
- **Fix:**
  1. Restore your connection. With **Continue automatically once back online** turned on, CoAgree checks again several times and continues by itself.
  2. If an AI was changing files when the connection dropped, CoAgree doesn't continue by itself. Look at **File changes** first, then select **Continue**.
  3. If your network works but CoAgree still says it's offline, select **Skip the check and continue**. This can help behind a proxy or VPN.
  4. If the service itself is down, wait and try later.

### Usage limit reached

- **You see:** **Usage limit reached** or **Waiting for limit**.
- **Possible causes:** you've used up your allowance with that company. Two AIs from the same company share one allowance. Use outside CoAgree counts too.
- **Check:** open **Usage** and look at the reset time.
- **Fix:** wait for the reset and select **Continue**, or turn on automatic continuation. For a new task, use the other AI or a lighter model. CoAgree never buys extra usage.

If you see **Your token limit was reached**, **AI call limit reached**, **Working time limit reached**, or **Subscription usage reached your limit**, it's a limit in the task's settings, not at the AI company. Select **Continue** to go on.

### Model not found

- **You see:** **The chosen model is unavailable**, or **The list of available models could not be loaded**.
- **Possible causes:** your plan doesn't include the model, the company renamed or removed it, or the program is outdated.
- **Check:** open **Model** on the AI's card and select **Check again**.
- **Fix:** choose another model or **Official default**. If the list is empty, check the sign-in and update the AI program under Settings › AI connections › **Manage** › **Update**.

### Folder can't be opened

- **You see:** **Folder not found**, or a message that the folder couldn't be found or opened.
- **Possible causes:** it was moved, renamed, or deleted, a USB or network drive isn't connected, or you chose a whole drive.
- **Check:** open the folder in File Explorer.
- **Fix:** put the folder back where it was, or reconnect the drive, then select **Continue**. If you have moved it for good, add it on the Projects page as a new project. If the folder has too many files, choose a smaller one.

### Permission denied

- **You see:** a message that a file is in use or that you need access, or an action marked **Blocked** or **You denied**.
- **Possible causes:** another program has the file open, the file is read-only, your Windows account has no access, or CoAgree's permissions block it.
- **Check:** try to open and save the file yourself.
- **Fix:** close the other program, or work on a copy in a folder you own. If CoAgree blocked something you want to allow, look at **Permissions** in the setup of a new task. Allow only what the task needs.

### No response for a long time

- **You see:** **Working** for many minutes with no new message.
- **Possible causes:** the AI is doing a long step, the service is slow, it's waiting for your approval, or the task is queued.
- **Check:** look for an approval card, the status **Queued**, or a message about reconnecting. **Show overview** shows the last activity.
- **Fix:**
  1. Answer the approval if there is one.
  2. Give a large task more time. Strong models with high effort can take several minutes for one step.
  3. If nothing happens, select **Pause**, then **Interrupt now**, then **Continue**.
  4. If you see **Codex is taking too long to start**, the project contains a `.agents/skills` folder. It makes Codex start very slowly on Windows. Move it out of the project, then continue.

### Review doesn't pass

- **You see:** many fixes, **Fixes are not making progress**, **No agreement**, or **Review not passed**.
- **Possible causes:** the request is unclear, two review items contradict each other, information is missing, or the model isn't strong enough.
- **Check:** open **Review** and read which item failed and why.
- **Fix:** add the missing information, make the item more specific, choose a stronger model, or split the task into smaller ones. Don't remove a requirement just to make it pass.

### Task stopped or paused by itself

- **You see:** **Paused**, **Paused safely**, **Needs your decision**, or **Not finished**.
- **Possible causes:** a limit was reached, the AIs need you, CoAgree was closed, the PC went to sleep, or files were changed outside the conversation.
- **Check:** read the message at the top or bottom of the conversation. It names the reason.
- **Fix:** do what the message says, then select **Continue**. If you see **Files were changed outside the conversation**, check **File changes** first, so that your own edits aren't overwritten.

### Installation failed

- **You see:** **CoAgree was not installed**, or Windows blocks the file.
- **Possible causes:** CoAgree is still open, there isn't enough disk space, the ZIP wasn't extracted, or the file is damaged.
- **Check:** compare the SHA-256 as described in [chapter 3](#3-installation-and-first-launch).
- **Fix:** extract the ZIP, close CoAgree, free up disk space, and run the installer again. If the SHA-256 is different, delete the file and get it again from the original place. Your conversations aren't affected.

### Update failed

- **You see:** **No updates have been published yet**, or **Could not get the update. Your current version is unaffected**.
- **Possible causes:** the official page has no published version, GitHub can't be reached, or the downloaded file was incomplete or changed. CoAgree doesn't install such a file.
- **Check:** look at your version in Settings › Updates and about, and check your internet connection.
- **Fix:** select **Check for updates** and try again. You can also get the new installer, close CoAgree, and install it over the old version. You don't need to uninstall first. Your data is kept.

### Wrong language

- **You see:** CoAgree uses a language you didn't expect.
- **Possible causes:** by default, it follows the Windows display language. If Windows uses a language that CoAgree doesn't have, it uses English.
- **Check:** go to Settings › Preferences. You can also press Ctrl+3 to open Settings. Preferences is the second tab.
- **Fix:** under **Language**, choose English, Traditional Chinese, Simplified Chinese, Japanese, Korean, or Spanish. This changes the interface. The AIs usually answer in the language of your request. If they don't, name the language in the request.

### Some files weren't restored

- **Possible causes:** a program is using them, they changed after the conversation, or they can't be restored, such as files over 100 MB.
- **Check:** look at the note next to the file in **File changes**.
- **Fix:** close the program that uses the file and restore again. For the others, use your backup.

### Get help

Open an issue at `github.com/neal0515/CoAgree/issues`. You need a free GitHub account, and issues are public. Write what you did, what happened, and which version you use. Cover private details in screenshots. If the message shows a **Diagnostic ID**, include it.

---

## 14. Privacy and security

### Where your data goes

| Data | Where it goes |
|---|---|
| Your instructions, attachments, and related data the AI needs | They may be sent to the AI's provider, Anthropic or OpenAI, while a task runs. If CoAgree asks an AI to suggest a mode, the text of your request is sent before the task starts. The provider's policies and your account settings decide how long data is kept and whether it's used to improve models. |
| Conversations with a folder | Stored on your PC, in `.coagree` inside that folder |
| Conversations without a folder | Stored on your PC, in `%APPDATA%\CoAgree`. Results are in `Documents\CoAgree`. |
| Settings, notifications, and logs | Stored on your PC, in `%APPDATA%\CoAgree` |
| Connection checks | CoAgree contacts the AI company's address to see whether it can be reached. The company can see your IP address. Your request and files aren't sent. |
| Update checks | CoAgree asks the official CoAgree page on GitHub for new versions. GitHub can see your IP address. Your requests, files, and conversations aren't sent. You can turn this off. |

CoAgree has no servers, accounts, or telemetry of its own, and doesn't automatically upload diagnostic data or error reports. Claude Code and Codex may send their own usage statistics. Their settings control that. "Stored on your PC" doesn't mean that the work is done offline. The AIs run at Anthropic and OpenAI.

### Sign-in

CoAgree has no account of its own. It uses the sign-in that Claude Code and Codex already have on your PC. If you still need to sign in, you do it on the official pages, and Claude Code and Codex keep the sign-in. CoAgree doesn't read, store, or send your passwords, cookies, or tokens.

### File safety

- The AIs work in the folder you choose. That folder isn't a security sandbox at the operating system level. Sensitive files such as `.env` are excluded by name. CoAgree can't recognize every secret.
- A command you allow can affect more than the folder. On native Windows, Claude Code has no command sandbox.
- A `.coagree` folder contains your requests, conversations, and file copies. Remove it before you share a project folder or publish it.

### What needs the internet

| Works offline | Needs a connection |
|---|---|
| History, search, results, file comparison, restore, settings, simulation mode | Tasks with real AI, sign-in, model lists, current usage, installing an AI program |

If you start a task while offline, it's saved and can run once you're back online.

### Simulation mode and privacy

Simulation mode runs on your PC. It sends nothing to an AI service. In modes that change files, it may write sample files to the folder you chose.

### What not to share

Don't put these in a request, in a screenshot, or in a chat with an AI assistant that has this guide:

- passwords, API keys, tokens, or sign-in codes
- customer data, health data, or other personal details
- confidential documents that you aren't allowed to share

An AI assistant doesn't need them to explain CoAgree.

### Report a security problem

Report it privately. On `github.com/neal0515/CoAgree/security`, select **Report a vulnerability**. Don't post it in public. Include your version, the steps, and what someone could do with it.

### Delete your data

1. In CoAgree, delete your conversations. If you want, choose to delete the Claude Code and Codex records too. Then open **Recently deleted** and select **Delete permanently**.
2. Remove CoAgree in Windows Settings › Apps.
3. Copy any results you want to keep. Then delete `%APPDATA%\CoAgree`, `%LOCALAPPDATA%\coagree-updater`, `Documents\CoAgree`, and the `.coagree` folder in each working folder. Files can't be restored after that.

Data that was already sent to Anthropic or OpenAI is handled under their policies. CoAgree can't delete it there.

---

## 15. Known limitations

### Works now

- Four modes: Plan only, Do it now, Consensus, and Pipeline
- Claude Code and Codex, together or two models from one company
- Review items, templates, file comparison, and restore
- Run history: every run is kept, and you can compare, restore, export, or continue from any version
- Several tasks at the same time, with a queue
- Usage display, limits, and optional continuation after a reset
- Six interface languages, light and dark themes, and simulation mode

### Known limits

- The installer isn't digitally signed, so Windows may show a warning.
- Updating inside the app has been tested with a public release on only one Windows 11 PC.
- Claude Code has no command sandbox on native Windows.
- Only one AI changes files at a time. The versions of a conversation share one working folder.
- Conversations that you continue in 0.2.0-beta.6 or later can't be opened in 0.2.0-beta.5 or earlier.
- Restore isn't a backup. Some changes can't be restored, and restoring may also undo your own changes.
- Neither Claude Code nor Codex can pause in the middle of a reply. **Pause** waits for the current step.
- Choosing a mode automatically only understands Chinese and English.
- Codex starts slowly on Windows if the project contains a `.agents/skills` folder.
- An update of Claude Code or Codex can stop some features from working for a while.

### Not tested

- The macOS version on a real Mac, including real AI tasks
- Installing on a clean Windows 11 PC without any developer tools
- Windows 10 and other Windows versions, and ARM-based PCs
- Windows high contrast themes and screen readers
- Real tasks with **Bypass permissions** or **Full access**
- Native speakers haven't reviewed the Simplified Chinese, Japanese, Korean, and Spanish texts.

### Planned

These aren't in the app. Plans can change, and there are no dates.

| Item | Status |
|---|---|
| Tests on real Macs, signing, and notarization for macOS | Planned. The macOS Open Beta is available without them. |
| Gemini CLI as another AI provider | Planned. It can't be selected in this version. |
| More AI providers | Planned |

CoAgree is closed source. Its source code is proprietary and is not publicly available.

---

## Frequently asked questions

**Is CoAgree free?**
Yes. All features are free. The AI companies may charge for their own services.

**Do I need both Claude and ChatGPT?**
No. One account that can use Claude Code or Codex is enough.

**Do I have to sign in again, or create a CoAgree account?**
No. If Claude Code or Codex is already signed in on this PC, CoAgree uses it as it is. There is no CoAgree account. You only sign in if the Welcome page shows **Not signed in**.

**Can I use a free ChatGPT or Claude account?**
That depends on whether the account can use Codex or Claude Code. The AI company decides this and may change it. Check its website.

**Can I use my API key?**
CoAgree has no field for API keys and never asks for one. It uses the sign-in of Claude Code and Codex. If it detects that this sign-in may be billed per use, it warns you. It can't detect every charge, such as extra usage turned on in your account.

**Does agreement mean that the result is correct?**
No. It means that both AIs accepted the same version and the required items passed. Check important content yourself, especially for legal, medical, financial, or safety matters.

**Which mode should I choose?**
See [Which mode should I choose?](#which-mode-should-i-choose) If in doubt, start with Plan only.

**Why is it slower than asking one AI?**
Two roles read, work, and review, and fixes are checked again. This takes more time and allowance.

**If I run a task again, do I lose the first result?**
No. Each run is its own version. Open **Run history** to read, compare, or restore the earlier one. The files in your folder do change as the AIs work.

**Can I close the window?**
Yes, if you keep it running in the background. CoAgree must keep running, and your PC must stay awake.

**Can I use it without a terminal?**
Yes. Installation, sign-in, approvals, and results are all in the app.

**Can the AIs open Word or Excel files?**
Word, yes: CoAgree gives both AIs the text of `.docx` files that you attach or mention, without pictures or comments. Excel and PowerPoint have no special support, so export the parts you need as text or CSV.

**Can I share a conversation with a colleague?**
CoAgree has no sharing or team accounts. You can copy a result, or use **Export handoff…** to save a summary. Check it for private content first.

**Does CoAgree work on a phone?**
No. It's an app for Windows and macOS.

**Is CoAgree made by Anthropic or OpenAI?**
No. It's an independent project by Neal Wang and isn't affiliated with or endorsed by either company.

---

## Labels in other languages

CoAgree has the same features in every language. This table helps you find a label if your app isn't in English.

| English | Traditional Chinese (繁體中文) | Simplified Chinese (简体中文) | Japanese (日本語) | Korean (한국어) | Spanish (Español) |
|---|---|---|---|---|---|
| New conversation | 新增對話 | 新建对话 | 新しい会話 | 새 대화 | Nueva conversación |
| Search | 搜尋 | 搜索 | 検索 | 검색 | Buscar |
| Home | 首頁 | 首页 | ホーム | 홈 | Inicio |
| Projects | 專案 | 项目 | プロジェクト | 프로젝트 | Proyectos |
| Settings | 設定 | 设置 | 設定 | 설정 | Ajustes |
| Usage | 用量 | 用量 | 使用量 | 사용량 | Uso |
| Notifications | 通知 | 通知 | 通知 | 알림 | Notificaciones |
| Working folder | 工作資料夾 | 工作文件夹 | 作業フォルダー | 작업 폴더 | Carpeta de trabajo |
| No folder | 不指定資料夾 | 不指定文件夹 | フォルダーを指定しない | 폴더 지정 안 함 | Sin carpeta |
| How to collaborate | 協作方式 | 协作方式 | 進め方 | 협업 방식 | Forma de colaborar |
| Plan only | 只規劃 | 仅规划 | 計画のみ | 계획만 | Solo planificar |
| Do it now | 直接執行 | 直接执行 | すぐに実行 | 바로 실행 | Hacerlo ya |
| Consensus | 先共識再執行 | 先共识再执行 | 合意してから実行 | 합의 후 실행 | Acordar y ejecutar |
| Pipeline | 分工執行 | 分工执行 | 役割を分けて実行 | 역할 분담 실행 | Por roles |
| Collaboration setup | 協作設定 | 协作设置 | 共同作業の設定 | 협업 설정 | Ajustes de la colaboración |
| AI roles | AI 分工 | AI 分工 | AI の役割分担 | AI 역할 | Roles de las IA |
| Swap roles | 交換角色 | 交换角色 | 役割を入れ替え | 역할 바꾸기 | Intercambiar roles |
| Lead | 主筆 | 主笔 | 主担当 | 주 담당 | Responsable |
| Reviewer | 審查者 | 审查者 | レビュー担当 | 검토자 | Revisor |
| Planner | 規劃者 | 规划者 | 計画担当 | 계획자 | Planificador |
| Executor | 執行者 | 执行者 | 実行担当 | 실행자 | Ejecutor |
| Review items | 審查項目 | 审查项 | レビュー項目 | 검토 항목 | Elementos de revisión |
| Permissions | 權限 | 权限 | 権限 | 권한 | Permisos |
| Model setup | 模型配置 | 模型配置 | モデルの構成 | 모델 구성 | Configuración de modelos |
| Fixed | 固定配置 | 固定配置 | 固定 | 고정 | Fija |
| Smart | 智慧配置 | 智能配置 | スマート | 스마트 | Inteligente |
| Custom | 自訂配置 | 自定义配置 | カスタム | 사용자 지정 | Personalizada |
| Use my skills, MCP and plugins | 使用我的 Skills、MCP 與外掛 | 使用我的 Skills、MCP 和插件 | 自分のスキル、MCP、プラグインを使う | 내 스킬, MCP, 플러그인 사용 | Usar mis skills, MCP y complementos |
| Advanced settings | 進階設定 | 高级设置 | 詳細設定 | 고급 설정 | Ajustes avanzados |
| Depth | 處理深度 | 处理深度 | 取り組みの深さ | 처리 수준 | Profundidad |
| Start collaborating | 開始協作 | 开始协作 | 共同作業を開始 | 협업 시작 | Empezar a colaborar |
| Discussion | 討論 | 讨论 | 話し合い | 논의 | Conversación |
| Result | 成果 | 成果 | 成果 | 결과 | Resultado |
| File changes | 檔案變更 | 文件更改 | ファイルの変更 | 파일 변경 | Archivos |
| Review | 審查 | 审查 | レビュー | 검토 | Revisión |
| Pause | 暫停 | 暂停 | 一時停止 | 일시 정지 | Pausar |
| Stop | 停止 | 停止 | 停止 | 중지 | Detener |
| Continue | 繼續 | 继续 | 続ける | 계속 | Continuar |
| Interrupt now | 立即中斷 | 立即中断 | 今すぐ中断 | 지금 중단 | Interrumpir ahora |
| Allow once | 允許這次 | 允许这次 | 今回だけ許可 | 이번만 허용 | Permitir esta vez |
| Allow for this conversation | 這個對話都允許 | 在此对话中始终允许 | この会話では常に許可 | 이 대화에서 계속 허용 | Permitir en esta conversación |
| Deny | 拒絕 | 拒绝 | 拒否 | 거부 | Denegar |
| Approve and start | 批准並執行 | 批准并执行 | 承認して実行 | 승인하고 실행 | Aprobar y ejecutar |
| Edit plan | 修改計畫 | 修改计划 | 計画を編集 | 계획 편집 | Editar plan |
| Send back | 退回 | 退回 | 差し戻す | 돌려보내기 | Devolver |
| Restore all | 全部還原 | 全部还原 | すべて元に戻す | 모두 되돌리기 | Restaurar todo |
| Run history | 執行歷史 | 执行历史 | 実行履歴 | 실행 기록 | Historial de ejecuciones |
| Both agents agree | 雙方已達成共識 | 双方已达成共识 | 両者が合意しました | 두 AI가 합의했습니다 | Las dos IA están de acuerdo |
| Agreed with reservations | 已達成有條件共識 | 已达成有条件的共识 | 条件付きで合意しました | 조건부로 합의했습니다 | Acuerdo con reservas |
| Review passed | 審查通過 | 审查通过 | レビュー合格 | 검토 통과 | Revisión superada |
| No agreement | 未達成共識 | 未达成共识 | 合意に至りませんでした | 합의하지 못했습니다 | Sin acuerdo |
| AI connections | AI 連線 | AI 连接 | AI の接続 | AI 연결 | Conexiones de IA |
| Preferences | 偏好 | 偏好 | 環境設定 | 환경설정 | Preferencias |
| Updates and about | 更新與關於 | 更新与关于 | 更新と情報 | 업데이트 및 정보 | Actualizaciones e información |
| Check again | 重新偵測 | 重新检测 | 再検出 | 다시 확인 | Volver a comprobar |
| Other options | 其他選項 | 其他选项 | その他のオプション | 기타 옵션 | Otras opciones |
| Try it with simulated AIs | 使用模擬 AI 體驗流程 | 使用模拟 AI 体验流程 | シミュレーション AI で試す | 시뮬레이션 AI로 체험하기 | Probar con IA simuladas |

---

Created by Neal Wang. Copyright © 2026 Neal Wang. All rights reserved.

CoAgree is an independent project. It is not an official product of Anthropic, OpenAI, or Microsoft. Claude and Claude Code are trademarks of Anthropic. ChatGPT, Codex, and OpenAI are trademarks of OpenAI. Windows is a trademark of Microsoft.
