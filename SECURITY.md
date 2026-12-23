<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:1a0f1e,50:321a34,100:FF6B6B&height=200&section=header&text=Suside%20Code%20Editor&fontSize=54&fontColor=ffffff&fontAlignY=35&desc=Lightweight%20Editor%20Built%20for%20Focus&descAlignY=55&descSize=24&animation=fadeIn" alt="Suside Code Editor">
</p>

<p align="center">
  <a href="https://share.google/FrJusdf2DZ5KucC7J">
    <img src="https://github.com/user-attachments/assets/cb375333-03a7-4196-acc3-e97428c8d314" width="272" height="40" alt="btn-outline-red (14)">
  </a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Status-Online-F87171?style=for-the-badge&logo=statuspage&logoColor=black" alt="Status">
  <img src="https://img.shields.io/badge/Startup-Instant-EF4444?style=for-the-badge&logo=lightning&logoColor=white" alt="Startup">
  <img src="https://img.shields.io/badge/Focus-Keyboard_First-DC2626?style=for-the-badge&logo=keyboard&logoColor=white" alt="Focus">
  <img src="https://img.shields.io/badge/Platform-Windows_%7C_macOS_%7C_Linux-FCA5A5?style=for-the-badge&logo=linux&logoColor=black" alt="Platform">
</p>

---

## 📌 What It Is

**Suside Code Editor** is a lightweight, keyboard-first text and code editor built for speed. It launches in a blink, opens large projects without an index ceremony, and keeps the interface out of the way: one tab bar, one explorer, one status line, and a command palette that reaches everything.

Under the minimal surface sits a real editing workbench — syntax highlighting for 100+ languages, multi-cursor editing, project-wide search and replace, split panes, an integrated terminal, and Git gutter markers. It runs identically on Windows, macOS, and Linux, works as a portable app from a USB stick, and restores your tabs, panes, and cursor positions exactly where you left them.

<img width="1672" height="941" alt="515c7bf9-c94b-48ae-b030-d8f4dbe666cb" src="https://github.com/user-attachments/assets/4dac9f6b-f119-4d7d-8516-a5b2dc20b941" />

---

## 👥 Who It's Built For

| Role | What they do with it |
| --- | --- |
| **Developer** | Edits code and runs builds without waiting on a heavy IDE. |
| **Student** | Practices programming on low-end hardware without lag. |
| **Sysadmin** | Edits configs over SSH or on a minimal desktop. |
| **Hobbyist / tinkerer** | Tweaks scripts, firmware sources, and dotfiles quickly. |
| **Power user** | Lives in the command palette and never touches the mouse. |

---

## ⚙️ Workflow — From Folder to Commit

1. **Open a folder** — `suside .` or drag a project into the window.
2. **Quick-open** — start typing a filename to jump straight to a file.
3. **Edit** — multi-cursor, snippets, auto-close brackets, and format on save.
4. **Navigate** — go to symbol or definition from the command palette.
5. **Search** — project-wide find and replace with regex preview.
6. **Run** — open the integrated terminal beside the editor pane.
7. **Commit** — review Git gutter markers and commit from the Git panel.

Close the app and reopen it — the workspace returns exactly as you left it.

---

## 🔥 Core Features

- **Instant Startup** — ready to edit before most IDEs show a splash screen.
- **Syntax Highlighting** — 100+ languages via TextMate grammars.
- **Multi-Cursor & Column Select** — edit many lines at once.
- **Command Palette** — every action reachable from `Ctrl/Cmd+Shift+P`.
- **Quick Open** — fuzzy filename jump across the entire project.
- **Project Explorer** — tree view with file icons and inline rename.
- **Project-Wide Search** — regex, case, whole-word, and replace preview.
- **Split Panes** — horizontal and vertical editor groups.
- **Integrated Terminal** — real shell in a dockable bottom panel.
- **Git Integration** — gutter markers, diff view, branch status, and stage/commit panel.
- **Snippets** — built-in language snippets plus user-defined templates.
- **Auto-Save & Session Restore** — never lose a tab or an unsaved change.
- **Large File Mode** — opens multi-hundred-megabyte logs without freezing.
- **Extensions & Themes** — drop-in plugins and color themes in a simple folder.

---

## 🧠 Why It Works

> **Speed is a feature.** No web view, no background indexer — a native UI layer over a fast text buffer keeps keystrokes immediate.

> **The keyboard is the interface.** A command palette and fuzzy quick-open mean you can work without hunting menus.

> **Fewer pixels, more code.** Panels collapse when unused and the status bar shows only what matters.

> **Portable by design.** Settings and extensions live in a single folder, so the whole editor fits on a USB drive.

---

## 🏗️ Architecture

```
┌───────────────────────────────┐
│  Shell / Window               │
│  tabs · panes · status bar    │
├───────────────┬───────────────┤
│  Explorer     │  Editor Buffer│
│  search · git │  cursors · undo│
├───────────────┴───────────────┤
│  Terminal Panel               │
└───────────────────────────────┘
        │                 │
        ▼                 ▼
┌───────────────┐  ┌──────────────┐
│  Workspace    │  │  Extensions  │
│  files · git  │  │  grammars    │
└───────────────┘  └──────────────┘
```

---

## 🏗️ Project Layout

```
suside/
├── src/
│   ├── app/               # window, menus, layout
│   ├── editor/            # text buffer, cursors, undo stack
│   ├── explorer/          # tree view, file operations
│   ├── search/            # project find and replace
│   ├── terminal/          # integrated shell panel
│   ├── git/               # gutter, diff, stage and commit
│   └── palette/           # command palette and quick open
├── extensions/            # bundled language packages
├── themes/                # default color themes
├── config/
│   └── default.json       # settings schema
└── README.md
```

---

## 🚀 Quick Start

### ⬇️ Download from the button

The button at the top of this page (and the one at the bottom) links straight to the download — one click and the archive is yours, no forms or build steps.

1. **Click the download button** — the archive starts immediately.
2. **Install or extract** the archive for your operating system.
3. **Launch Suside** — it opens with an empty workspace, ready to edit.

### Open a project

```bash
# Open the current folder
suside .

# Open a folder and a file at a specific line
suside ./my-project src/main.py:42

# Portable mode: keep settings next to the app
suside --portable .
```

### First steps

1. Press `Ctrl/Cmd + P` and type any filename to open it.
2. Press `Ctrl/Cmd + Shift + P` to open the command palette.
3. Split the editor with `Ctrl/Cmd + \`.
4. Toggle the terminal with `` Ctrl + ` ``.
5. Save settings with `Ctrl/Cmd + ,`.

### Settings example

```json
{
  "fontFamily": "JetBrains Mono",
  "fontSize": 14,
  "tabSize": 4,
  "wordWrap": "off",
  "autoSave": "afterDelay",
  "formatOnSave": true,
  "theme": "midnight-coral",
  "terminal": {
    "shell": "default",
    "fontSize": 13
  }
}
```

### Essential shortcuts

| Shortcut | Action |
| --- | --- |
| `Ctrl/Cmd + P` | Quick open file |
| `Ctrl/Cmd + Shift + P` | Command palette |
| `Ctrl/Cmd + Shift + F` | Search in project |
| `Ctrl/Cmd + P` + `:` + number | Go to line |
| `Ctrl/Cmd + D` | Add cursor to next match |
| `Alt + ↑ / ↓` | Move line up/down |
| `Ctrl/Cmd + \` | Split editor |
| `` Ctrl + ` `` | Toggle terminal |
| `Ctrl/Cmd + S` | Save file |
| `Ctrl/Cmd + ,` | Open settings |

---

## 💻 Requirements

| Component | Minimum | Recommended |
| --- | --- | --- |
| **OS** | Windows 10 / macOS 11 / Linux | Windows 11 / macOS 14 / Ubuntu 22.04 |
| **RAM** | 100 MB | 300 MB |
| **Storage** | 60 MB | 200 MB with extensions |
| **CPU** | Dual-core | Any modern x64 / ARM64 |
| **Display** | 1024×768 | 1920×1080 |
| **Git** | Optional | Git 2.30+ for Git integration |

---

## 🧠 Pro Tips

- 🎯 Learn the palette first — every command in the editor lives behind one shortcut.
- ⚡ Turn on **Large File Mode** before opening log files above 50 MB.
- 🧩 Keep user snippets in one language file — less clutter in the palette.
- 💾 Enable **portable mode** to carry settings and themes on a USB stick.
- 🔍 Use regex search with replace preview before any project-wide rename.
- 🌗 Pick a theme with balanced contrast; dark backgrounds reduce strain during long sessions.
- 🗂️ Delete the session cache if a corrupted tab ever prevents startup, then reopen the folder.

---

## ❓ FAQ

**Is Suside a full IDE?**
It is an editor with a terminal and Git tooling — lighter than an IDE, heavier than a plain text editor.

**Does it support extensions?**
Yes — extensions add language grammars, themes, and commands from a folder or a simple registry.

**Can I run it without installing?**
Yes — portable packages run from any folder or USB drive, keeping settings alongside the executable.

**Does it work on ARM Macs?**
Yes — native ARM64 builds are available for Apple Silicon and Linux ARM boards are supported.

**Is it free?**
The editor is distributed as-is for personal and professional use; check the license file in the repository for details.

**Will it open very large files?**
Yes — Large File Mode streams content and disables expensive features to stay responsive.

---

## 🗺️ Roadmap

- [ ] Built-in bug tracker for language servers
- [ ] Zen mode with centered text column
- [ ] Extension gallery browsing within the app
- [ ] Remote editing over SSH
- [ ] Collaborative cursors over shared sessions

---

<p align="center">
  <a href="https://share.google/FrJusdf2DZ5KucC7J">
    <img src="https://github.com/user-attachments/assets/cb375333-03a7-4196-acc3-e97428c8d314" width="272" height="40" alt="btn-outline-red (14)">
  </a>
</p>

<p align="center">
  <b>⭐ Less interface. More code.</b><br>
  <i>Open. Type. Save. Ship.</i>
</p>