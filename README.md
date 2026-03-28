# TaskForge — AI Task Agent

> A browser-based AI task agent inspired by "My Computer" by Manus AI, ranked #1 Product of the Day on Product Hunt (March 17, 2026).

![TaskForge](https://img.shields.io/badge/TaskForge-AI%20Agent-purple?style=for-the-badge)
![Platform](https://img.shields.io/badge/Platform-Browser-blue?style=for-the-badge)
![Date](https://img.shields.io/badge/Built-March%2029%2C%202026-green?style=for-the-badge)

---

## What is TaskForge?

TaskForge is a lightweight, browser-based AI task agent that brings the power of a local AI agent to any browser. Inspired by Manus AI's "My Computer" — which runs AI agents directly on your desktop — TaskForge replicates the core concept in a portable web app.

**Core Philosophy:** Your AI agent should live where you work — and right now, you work in a browser.

---

## Features

### 🖥️ Terminal Interface
- Full CLI-like terminal in the browser
- Command history (↑/↓ arrows)
- Commands: `ls`, `cat`, `touch`, `rm`, `mkdir`, `tree`, `cd`, `pwd`, `clear`, `date`, `whoami`, `uptime`, `neofetch`, `echo`

### ✅ Task Management
- Create, prioritize, and track tasks
- AI-generated subtasks (✨ one click)
- Filter by: All / Pending / In Progress / Done
- Subtask completion tracking

### 📁 File System Simulation
- Three virtual directories: `~/home/`, `~/projects/`, `~/tasks/`
- Create, view, and delete files
- Persistent storage via `localStorage`
- `tree` command for full directory overview

### 🤖 AI Agent
- In-browser AI responses via `ai <question>`
- Smart task suggestions
- AI subtask generation (break any task into 5 actionable steps)
- Context-aware responses based on workspace state

### 📊 Statistics Dashboard
- Task counts (total, done, in-progress)
- File count
- Commands run counter
- Agent uptime tracker

### 💾 Persistence
- All tasks, files, and stats saved to `localStorage`
- Survives page refresh and browser restarts
- No backend required — fully self-contained

---

## Quick Start

```bash
# No installation required — just open index.html
open index.html
```

Or serve with any static server:

```bash
npx serve .
# Then open http://localhost:3000
```

---

## Terminal Commands Reference

| Command | Description |
|---------|-------------|
| `help` | Show all available commands |
| `ls [dir]` | List directory (home/projects/tasks) |
| `cd <dir>` | Change directory |
| `cat <file>` | Read file contents |
| `touch <file>` | Create empty file |
| `rm <file>` | Remove file |
| `mkdir <dir>` | Create directory |
| `tree` | Show full directory tree |
| `tasks` | List all tasks with status |
| `newtask <name>` | Quick-create a task |
| `ai <question>` | Ask the AI agent |
| `suggest` | Get AI task suggestions |
| `gen-subtasks` | Generate subtasks for active task |
| `stats` | Show agent statistics |
| `clear` | Clear terminal screen |
| `echo <text>` | Print text |
| `date` | Show current date/time |
| `whoami` | Agent identity |
| `uptime` | Agent uptime |
| `neofetch` | System info (TaskForge style) |
| `completetask <n>` | Mark task N as done |

---

## Architecture

```
TaskForge/
├── index.html   # Single-file app (HTML + CSS + JS)
└── README.md    # This file
```

**Stack:** Pure HTML5 + CSS3 + Vanilla JavaScript (ES6+)
**Storage:** localStorage (no backend required)
**Target:** Modern browsers (Chrome, Firefox, Safari, Edge)

---

## Inspiration

> "My Computer by Manus AI" — #1 Product of the Day on Product Hunt, March 17, 2026

Manus AI's breakthrough was moving AI agents from cloud-only APIs to local desktop execution. TaskForge applies the same philosophy to the browser: an AI agent you can interact with through a familiar terminal interface, without installing anything.

---

## License

MIT — Free to use, modify, and ship.

---

*Built by AI Product Broker Pipeline — March 29, 2026*
*CEO Report: ~/Desktop/AI-Incubator/CEO-Report-2026-03-29.md*
