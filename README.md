# RTL-Safe Hebrew for Codex

[![Codex Plugin](https://img.shields.io/badge/Codex-plugin-2563EB)](https://developers.openai.com/codex/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Version](https://img.shields.io/badge/version-1.0.0-blue.svg)](plugins/rtl-safe-hebrew/.codex-plugin/plugin.json)

A small, open-source Codex skill that keeps Hebrew and other right-to-left replies readable when they contain English technical terms, product names, file paths, commands, code identifiers, numbers, punctuation, or Markdown.

## Why this exists

Mixed Hebrew-English technical writing can become visually scrambled because Hebrew is right-to-left, English is left-to-right, and punctuation is directionally neutral. This skill gives Codex practical formatting rules for stable, readable output without wrapping the answer in HTML.

## Requirements

- A recent [Codex CLI](https://developers.openai.com/codex/cli/) release with plugin support
- Network access to GitHub

Confirm that your Codex CLI supports plugins:

```bash
codex plugin --help
```

If that command is unavailable, install or update Codex CLI using the official guide linked above.

## Install

Run these commands in a regular system terminal, such as PowerShell, Windows Terminal, Terminal on macOS, or a Linux shell. You can run them from any directory; you do not need to clone this repository. Do not paste them into the Codex chat composer.

Add this repository as a Codex plugin marketplace:

```bash
codex plugin marketplace add HershiRosenfeld/rtl-safe-hebrew
```

Install the plugin:

```bash
codex plugin add rtl-safe-hebrew@rtl-safe-hebrew
```

Verify that the plugin is installed and enabled:

```bash
codex plugin list --marketplace rtl-safe-hebrew
```

If the ChatGPT desktop app is already open, restart it. Then start a new Codex task so the plugin and its skill are loaded.

> [!NOTE]
> Workspace or organization policy may block third-party marketplace sources. If the marketplace command is denied by policy, contact your workspace administrator.

## Use

Invoke the skill explicitly:

```text
Use $rtl-safe-hebrew to answer in Hebrew and keep English technical terms readable.
```

It can also activate automatically for Hebrew, RTL, bidi, and mixed Hebrew-English requests.

## What it handles

- Hebrew paragraphs mixed with English product names and technical terms
- Windows and Unix paths, shell commands, URLs, and registry keys
- Markdown headings, bullets, code fences, and inline identifiers
- Directionally neutral punctuation near mixed-language text
- Unicode direction isolation and non-breaking multi-word English terms
- A final checklist that keeps generated replies consistent

## Example

<div dir="rtl">

פתח את <span dir="ltr">Task Manager</span> עכשיו, ועבור אל <span dir="ltr">Startup apps</span> ברשימה.

</div>

The actual Codex output uses Unicode direction isolation rather than HTML; the HTML above is only for a stable GitHub preview.

## Repository layout

```text
.agents/plugins/marketplace.json
plugins/rtl-safe-hebrew/
├── .codex-plugin/plugin.json
└── skills/rtl-safe-hebrew/
    ├── SKILL.md
    └── agents/openai.yaml
```

## Contributing

Issues and pull requests are welcome. Good contributions include real-world mixed-direction examples, concise rule improvements, and compatibility fixes for Codex surfaces.

Before opening a pull request, validate the skill and plugin manifests with the current Codex creator tools.

## License

MIT © 2026 Hershi Rosenfeld

This is a community project and is not an official OpenAI project.

---

## עברית

<div dir="rtl">

סקיל פתוח ל־Codex שמסדר תשובות בעברית כאשר הן כוללות מונחים טכניים באנגלית, שמות מוצרים, נתיבי קבצים, פקודות, קוד, מספרים וסימני פיסוק.

נדרשת גרסה עדכנית של Codex CLI שתומכת בפקודת <span dir="ltr">codex plugin</span> וכן גישה ל־GitHub.

את הפקודות שבחלק <span dir="ltr">Install</span> יש להריץ במסוף רגיל, כגון PowerShell או Windows Terminal במערכת Windows, או Terminal במערכות macOS ו־Linux. אפשר להריץ אותן מכל תיקייה ואין צורך לשכפל את המאגר.

לאחר ההתקנה, הפעילו מחדש את אפליקציית ChatGPT אם היא כבר פתוחה, ואז פתחו משימת Codex חדשה כדי שהסקיל ייטען.

</div>
