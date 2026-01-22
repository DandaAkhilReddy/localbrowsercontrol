# 🤖 Claude Computer Use Setup Guide

> A complete guide to setting up Claude Code with Computer Use for browser automation on Windows with WSL2

[![Claude](https://img.shields.io/badge/Claude-Computer%20Use-orange)](https://docs.anthropic.com)
[![License](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

## 📋 Table of Contents

- [Overview](#overview)
- [What We Built](#what-we-built)
- [Prerequisites](#prerequisites)
- [Installation Methods](#installation-methods)
  - [Method 1: Docker Computer Use (Recommended)](#method-1-docker-computer-use-recommended)
  - [Method 2: Claude Code with Local Control MCP](#method-2-claude-code-with-local-control-mcp)
- [The Self-Fixing Bug Story](#the-self-fixing-bug-story)
- [Usage Examples](#usage-examples)
- [Troubleshooting](#troubleshooting)
- [Tech Stack](#tech-stack)
- [Lessons Learned](#lessons-learned)

---

## Overview

This project documents my journey setting up **Claude Computer Use** — an AI agent that can see your screen, control mouse/keyboard, and automate browser tasks.

**Goal:** Automate daily browser tasks like:
- Scrolling through LinkedIn
- Searching Google Flights
- Filling forms
- Interacting with remote desktops

---

## What We Built

| Component | Purpose |
|-----------|---------|
| Claude Code | CLI-based AI coding assistant |
| claude-local-control MCP | Gives Claude access to local PC (mouse, keyboard, screenshots) |
| Docker Computer Use | Virtual Linux desktop Claude can fully control |
| Clawdbot | Personal AI assistant (bonus setup) |

---

## Prerequisites

### For Windows Users

- **Windows 10/11** (Windows 11 recommended for WSLg)
- **WSL2** installed (`wsl --install` in PowerShell as Admin)
- **Docker Desktop** (for Method 1)
- **Git Bash** (comes with Git for Windows)
- **Node.js** (v18+)
- **Anthropic API Key** from [console.anthropic.com](https://console.anthropic.com)

### Check WSL2 Installation

```powershell
# In PowerShell as Admin
wsl --install
```

If already installed:
```powershell
wsl --update
```

---

## Installation Methods

### Method 1: Docker Computer Use (Recommended)

This gives you a virtual Linux desktop that Claude can fully control.

#### Step 1: Install Docker Desktop

Download from: https://www.docker.com/products/docker-desktop/

#### Step 2: Start Docker Desktop

Open Docker Desktop and wait for it to fully start.

#### Step 3: Run Computer Use Demo

Open **PowerShell** and run:

```powershell
# Set your API key (replace with your actual key)
$env:ANTHROPIC_API_KEY="your-api-key-here"

# Run the Computer Use demo
docker run -e ANTHROPIC_API_KEY=$env:ANTHROPIC_API_KEY -p 8501:8501 -p 6080:6080 -p 8080:8080 -it ghcr.io/anthropics/anthropic-quickstarts:computer-use-demo-latest
```

#### Step 4: Open the Interface

Go to: `http://localhost:8080`

You'll see:
- **Left side:** Chat with Claude
- **Right side:** Virtual desktop Claude controls

#### Step 5: Test It

Type in the chat:
```
Open Firefox and go to google.com
```

Watch Claude control the virtual desktop!

---

### Method 2: Claude Code with Local Control MCP

This method lets Claude Code control your local machine through WSL2.

#### Step 1: Install Claude Code

In **PowerShell** (not CMD):

```powershell
npm install -g @anthropic-ai/claude-code
```

#### Step 2: Open Ubuntu (WSL2)

Press `Windows key`, type `Ubuntu`, open it.

#### Step 3: Install Dependencies

```bash
sudo apt update
sudo apt install -y xdotool scrot gnome-screenshot python3 python3-pip python3-venv nodejs npm
```

#### Step 4: Clone claude-local-control

```bash
# Create directory
mkdir -p ~/Personal

# Go to directory
cd ~/Personal

# Clone the repo
git clone https://github.com/Chelu97/claude-local-control.git

# Enter the folder
cd claude-local-control

# Run installer
./install.sh
```

#### Step 5: Add MCP to Claude Code

```bash
claude mcp add local-control -- bash /home/YOUR_USERNAME/Personal/claude-local-control/start-mcp.sh
```

#### Step 6: Verify Installation

```bash
claude mcp list
# Should show: local-control: ✓ Connected
```

#### Step 7: Start Claude Code

```bash
claude
```

#### Step 8: Activate Local Control

Type in Claude Code:
```
/local
```

---

## The Self-Fixing Bug Story

### What Happened

During setup, the screenshot tool (`gnome-screenshot`) was timing out in WSL2/Wayland environment.

### What Claude Code Did (Autonomously!)

1. **Detected the issue** — `gnome-screenshot` hangs in WSL2/Xwayland
2. **Tested alternatives** — ran `scrot` and confirmed it works
3. **Read its own source code** — opened `tools/computer.py`
4. **Wrote a fix** — modified code to prioritize `scrot` over `gnome-screenshot`
5. **Applied the patch** — all in real-time

### The Fix

Original code in `tools/computer.py`:
```python
# Try gnome-screenshot first
if shutil.which("gnome-screenshot"):
    screenshot_cmd = f"{self._display_prefix}gnome-screenshot -f {path} -p"
else:
    screenshot_cmd = f"{self._display_prefix}scrot -p {path}"
```

Fixed code:
```python
# Use scrot for screenshots (more reliable in WSL2/Wayland environments)
if shutil.which("scrot"):
    screenshot_cmd = f"{self._display_prefix}scrot -p {path}"
elif shutil.which("gnome-screenshot"):
    screenshot_cmd = f"{self._display_prefix}gnome-screenshot -f {path} -p"
else:
    raise ToolError("No screenshot tool available")
```

**This is what agentic AI looks like — it doesn't just fail, it debugs and fixes itself.**

---

## Usage Examples

### Browser Automation

```
Open Firefox, go to linkedin.com, scroll through the feed, 
find a post about "AI", and repost it.
```

### Google Flights Search

```
1. Open Firefox browser
2. Go to google.com
3. Search for "Google Flights"
4. Click on the Google Flights result
5. Search for flights from "Corpus Christi" to "San Antonio"
6. Set departure date to January 31, 2025
7. Find the cheapest flight
8. Take a screenshot of the results
```

### Form Filling

```
Go to [website], fill out the contact form with:
- Name: John Doe
- Email: john@example.com
- Message: Hello, this is a test message
Then click Submit.
```

### File Operations

```
Open the file manager, create a new folder called "Projects",
then create a text file inside it called "notes.txt" with 
the content "Hello World".
```

---

## Troubleshooting

### Docker: "failed to connect to docker API"

**Solution:** Start Docker Desktop first, wait for it to fully load.

### WSL2: Screenshot shows black screen

**Cause:** WSL2 can only see Linux GUI apps, not Windows desktop.

**Solutions:**
1. Use Docker method instead (recommended)
2. Run Linux GUI apps inside WSL that Claude can control

### gnome-screenshot timeout

**Cause:** gnome-screenshot doesn't work well in WSL2/Wayland.

**Solution:** The claude-local-control code was patched to use `scrot` instead.

### Claude Code: "spawn npm ENOENT"

**Cause:** npm not in PATH.

**Solution:** Install Node.js properly or use WSL2.

### MCP not connecting

**Solution:** 
```bash
# Restart Claude Code after adding MCP
claude mcp list  # Verify it's listed
claude           # Restart Claude Code
```

---

## Tech Stack

| Tool | Purpose |
|------|---------|
| **Claude Code** | Anthropic's AI coding CLI |
| **claude-local-control** | MCP server for local PC control |
| **Docker** | Runs isolated Computer Use environment |
| **WSL2** | Linux environment on Windows |
| **scrot** | Screenshot tool for Linux |
| **xdotool** | Mouse/keyboard automation |
| **Clawdbot** | Personal AI assistant (WhatsApp, Telegram) |

---

## Lessons Learned

1. **WSL2 ≠ Windows Desktop Access** — WSL2 can only control Linux GUI apps, not your Windows screen.

2. **Docker is the easiest path** — For browser automation, Docker Computer Use just works.

3. **Claude Code can self-fix** — When something breaks, it can debug and patch its own code.

4. **Environment matters** — gnome-screenshot vs scrot, Wayland vs X11 — these details matter.

5. **Start simple** — Test with basic commands before complex automations.

---

## Commands Cheat Sheet

### Bash/Terminal Symbols

| Symbol | Meaning | Example |
|--------|---------|---------|
| `~` | Home directory | `~/Personal` = `/home/username/Personal` |
| `-p` | Create parent directories | `mkdir -p ~/a/b/c` |
| `./` | Current directory | `./install.sh` = run script here |
| `$` | Variable or prompt | `$HOME`, `$PATH` |
| `\|` | Pipe output | `ls \| grep test` |

### Useful Commands

```bash
# Check if command exists
which scrot

# List MCP servers
claude mcp list

# Add MCP server
claude mcp add NAME -- COMMAND

# Set Claude Code language
claude config set --global preferredLanguage en

# Run Claude Code with auto-approve
claude --dangerously-skip-permissions
```

---

## Security Notes

⚠️ **Never share your API keys publicly**

⚠️ **Be cautious with passwords in automation scripts**

⚠️ **The virtual desktop is isolated but still be careful with sensitive data**

---

## Resources

- [Anthropic Computer Use Docs](https://docs.anthropic.com/en/docs/agents-and-tools/computer-use)
- [Claude Code Documentation](https://docs.anthropic.com/en/docs/claude-code)
- [claude-local-control GitHub](https://github.com/Chelu97/claude-local-control)
- [Clawdbot](https://clawd.bot)

---

## Contributing

Feel free to open issues or PRs if you find better solutions or have improvements!

---

## License

MIT License - Feel free to use and modify.

---

## Author

**Reddy** - AI/ML Engineer
- Building AI-powered automation tools
- Shipping LLMs in 2026 🚀

---

*This guide was created while setting up Claude Computer Use, including watching Claude Code fix its own bugs in real-time!*
