# Brain Life

Your life, answerable by any AI app.

Brain Life is a Mac menu-bar app. It reads what is already on your Mac (messages, calls, calendar,
notes, mail, photos, browsing and more) into one private store, and gives your AI apps five
read-only tools over MCP to ask it. It runs on your Mac.

Works with Claude Desktop, Claude Code, Codex, Cursor, VS Code, Windsurf, Gemini CLI, Antigravity,
Hermes, OpenClaw and ChatGPT.

## Install

Download the latest `BrainLife-<version>.dmg` from [Releases](https://github.com/dakshbhatia/brain-life/releases),
open it, and drag Brain Life to Applications. Needs macOS 14 or later.

Or with Homebrew:

```sh
brew trust --cask dakshbhatia/brain/brain-life
brew install --cask dakshbhatia/brain/brain-life
```

## First run

1. Open Brain Life from Applications and choose what it can read. Skip any source and return later in **Settings → Permissions…**.
2. On macOS 26 or later, choose **Open Life** from the menu bar to see the graph. Press **⌘K**, type a name and use the arrow keys to preview matches. Press Return to open one. Press **⌘Y** to explore a year, a month and a week.
3. In the Brain Life menu, choose **Ask Life…** and try “Calendar tomorrow”. Day lookups show event times and the time zone. Select an event to read it, then choose **Back to answer** to return to your place. Other questions use Apple's on-device model on compatible Macs with macOS 26 or later and Apple Intelligence enabled.

## Privacy

The local database, graph, search and calendar day lookups work without a model or an account on the hosted Brain API. Connecting an AI app is optional. By default a connected app can read full messages and other data. It may send results to its provider. Review recent reads in **Settings → What your apps read…** and disconnect an app under **Connect an AI app**.

**Offline only** pauses remote access, iPhone transfers, network lookups and updates. It also blocks connected apps unless you explicitly mark them local. Brain Life cannot verify what a third-party app does with the data it reads.

## Updates

Brain Life checks for signed updates and asks before installing. To check manually, turn off **Offline only** and choose **Settings → Check for Updates…**.

This repository hosts Brain Life's releases and its update feed.
