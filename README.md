<div align="center">

# 🤖 Claude Computer Use Browser Automation

### *Watch AI Control Your Browser in Real-Time*

[![Claude](https://img.shields.io/badge/Claude-Computer%20Use-FF6B35?style=for-the-badge&logo=anthropic&logoColor=white)](https://docs.anthropic.com)
[![License](https://img.shields.io/badge/License-MIT-2ECC71?style=for-the-badge)](LICENSE)
[![Windows](https://img.shields.io/badge/Windows-WSL2-0078D6?style=for-the-badge&logo=windows&logoColor=white)](https://docs.microsoft.com/en-us/windows/wsl/)
[![Docker](https://img.shields.io/badge/Docker-Ready-2496ED?style=for-the-badge&logo=docker&logoColor=white)](https://www.docker.com/)

<br>

**A complete guide to setting up Claude Code with Computer Use for browser automation on Windows**

[📖 Documentation](#-installation-methods) • [🎬 Watch Demo](#-demo) • [🚀 Quick Start](#-quick-start) • [🐛 Troubleshooting](#-troubleshooting)

---

</div>

## 🎬 Demo

<div align="center">

[![Watch the Demo](https://img.youtube.com/vi/gwFyF23d81M/maxresdefault.jpg)](https://youtu.be/gwFyF23d81M)

**👆 Click to watch Claude automate browser tasks in real-time!**

</div>

---

## ✨ Key Features

<table>
<tr>
<td align="center" width="25%">

### 🖥️
**Screen Vision**

Claude sees your screen and understands visual context

</td>
<td align="center" width="25%">

### 🖱️
**Mouse Control**

Click, scroll, drag — full mouse automation

</td>
<td align="center" width="25%">

### ⌨️
**Keyboard Input**

Type text, fill forms, navigate with hotkeys

</td>
<td align="center" width="25%">

### 🔧
**Self-Healing**

Automatically debugs and fixes its own issues

</td>
</tr>
</table>

---

## 🚀 Quick Start

Get up and running in **2 minutes** with Docker:

```powershell
# 1. Set your API key
$env:ANTHROPIC_API_KEY="your-api-key-here"

# 2. Run the container
docker run -e ANTHROPIC_API_KEY=$env:ANTHROPIC_API_KEY -p 8501:8501 -p 6080:6080 -p 8080:8080 -it ghcr.io/anthropics/anthropic-quickstarts:computer-use-demo-latest

# 3. Open http://localhost:8080 in your browser
```

> 💡 **Get your API key:** [console.anthropic.com](https://console.anthropic.com)

---

## 📋 Prerequisites

| Requirement | Details |
|-------------|---------|
| **OS** | Windows 10/11 (Windows 11 recommended) |
| **WSL2** | `wsl --install` in PowerShell as Admin |
| **Docker Desktop** | [Download here](https://www.docker.com/products/docker-desktop/) |
| **Node.js** | v18+ (for Method 2) |
| **API Key** | [Anthropic Console](https://console.anthropic.com) |

---

## 📖 Installation Methods

<details>
<summary><h3>🐳 Method 1: Docker Computer Use (Recommended)</h3></summary>

This gives you a virtual Linux desktop that Claude can fully control.

#### Step 1: Install & Start Docker Desktop

Download from [docker.com](https://www.docker.com/products/docker-desktop/) and wait for it to fully start.

#### Step 2: Run Computer Use Demo

```powershell
# Set your API key
$env:ANTHROPIC_API_KEY="your-api-key-here"

# Run the container
docker run -e ANTHROPIC_API_KEY=$env:ANTHROPIC_API_KEY -p 8501:8501 -p 6080:6080 -p 8080:8080 -it ghcr.io/anthropics/anthropic-quickstarts:computer-use-demo-latest
```

#### Step 3: Open the Interface

Navigate to `http://localhost:8080`

- **Left side:** Chat with Claude
- **Right side:** Virtual desktop Claude controls

#### Step 4: Test It!

```
Open Firefox and go to google.com
```

Watch Claude control the virtual desktop! 🎉

</details>

<details>
<summary><h3>💻 Method 2: Claude Code with Local Control MCP</h3></summary>

This method lets Claude Code control your local machine through WSL2.

#### Step 1: Install Claude Code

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
mkdir -p ~/Personal && cd ~/Personal
git clone https://github.com/Chelu97/claude-local-control.git
cd claude-local-control
./install.sh
```

#### Step 5: Add MCP to Claude Code

```bash
claude mcp add local-control -- bash /home/YOUR_USERNAME/Personal/claude-local-control/start-mcp.sh
```

#### Step 6: Verify & Start

```bash
claude mcp list  # Should show: local-control: ✓ Connected
claude           # Start Claude Code
/local           # Activate local control
```

</details>

---

## 🧠 The Self-Fixing Bug Story

> **This is what agentic AI looks like — it doesn't just fail, it debugs and fixes itself.**

During setup, the screenshot tool was timing out. Here's what Claude did **autonomously**:

```
1. 🔍 Detected the issue — gnome-screenshot hangs in WSL2/Xwayland
2. 🧪 Tested alternatives — ran scrot and confirmed it works
3. 📖 Read its own source code — opened tools/computer.py
4. ✍️ Wrote a fix — modified code to prioritize scrot
5. ✅ Applied the patch — all in real-time
```

<details>
<summary><b>See the actual code fix</b></summary>

**Before:**
```python
if shutil.which("gnome-screenshot"):
    screenshot_cmd = f"{self._display_prefix}gnome-screenshot -f {path} -p"
else:
    screenshot_cmd = f"{self._display_prefix}scrot -p {path}"
```

**After (Claude's fix):**
```python
# Use scrot for screenshots (more reliable in WSL2/Wayland)
if shutil.which("scrot"):
    screenshot_cmd = f"{self._display_prefix}scrot -p {path}"
elif shutil.which("gnome-screenshot"):
    screenshot_cmd = f"{self._display_prefix}gnome-screenshot -f {path} -p"
else:
    raise ToolError("No screenshot tool available")
```

</details>

---

## 💡 Usage Examples

<details>
<summary><b>🌐 Browser Automation</b></summary>

```
Open Firefox, go to linkedin.com, scroll through the feed,
find a post about "AI", and repost it.
```
</details>

<details>
<summary><b>✈️ Google Flights Search</b></summary>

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
</details>

<details>
<summary><b>📝 Form Filling</b></summary>

```
Go to [website], fill out the contact form with:
- Name: John Doe
- Email: john@example.com
- Message: Hello, this is a test message
Then click Submit.
```
</details>

<details>
<summary><b>📁 File Operations</b></summary>

```
Open the file manager, create a new folder called "Projects",
then create a text file inside it called "notes.txt" with
the content "Hello World".
```
</details>

---

## 🐛 Troubleshooting

| Issue | Solution |
|-------|----------|
| **Docker: "failed to connect to docker API"** | Start Docker Desktop first, wait for it to fully load |
| **WSL2: Screenshot shows black screen** | WSL2 can only see Linux GUI apps. Use Docker method instead |
| **gnome-screenshot timeout** | Code was patched to use `scrot` instead (see Self-Fixing Bug Story) |
| **Claude Code: "spawn npm ENOENT"** | Install Node.js properly or use WSL2 |
| **MCP not connecting** | Run `claude mcp list` to verify, then restart Claude Code |

---

## 🛠️ Tech Stack

| Tool | Purpose |
|------|---------|
| **Claude Code** | Anthropic's AI coding CLI |
| **claude-local-control** | MCP server for local PC control |
| **Docker** | Isolated Computer Use environment |
| **WSL2** | Linux environment on Windows |
| **scrot** | Screenshot tool for Linux |
| **xdotool** | Mouse/keyboard automation |

---

## 📚 Resources

- [Anthropic Computer Use Docs](https://docs.anthropic.com/en/docs/agents-and-tools/computer-use)
- [Claude Code Documentation](https://docs.anthropic.com/en/docs/claude-code)
- [claude-local-control GitHub](https://github.com/Chelu97/claude-local-control)

---

## ⚠️ Security Notes

> **Never share your API keys publicly**

> **Be cautious with passwords in automation scripts**

> **The virtual desktop is isolated but still be careful with sensitive data**

---

## 🤝 Contributing

Contributions are welcome! Feel free to open issues or PRs if you find better solutions or have improvements.

---

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

---

<div align="center">

### Built by [Akhil Reddy](https://github.com/DandaAkhilReddy)

**AI/ML Engineer • Shipping LLMs in 2026 🚀**

---

*This guide was created while setting up Claude Computer Use, including watching Claude Code fix its own bugs in real-time!*

⭐ **Star this repo if it helped you!** ⭐

</div>
