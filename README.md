# 🤖 Gemma4-Powered Xkaliber Agent v29

> **Primary Model:** Gemma4 (Optimized & Recommended)\
> **Alternative Models:** Gwen 3.5, Gwen 3.6\
> **Backend:** Ollama / LM Studio

---

**Author:** Sneha Yadav\
**GitHub:** [sneha-yadav1111](https://github.com/sneha-yadav1111)\
**License:** MIT License

---

## 🚀 Overview

**Xkaliber Agent** is a high-performance, dark-themed Electron application that
transforms local AI models into powerful System Agents with full system access,
long-term memory, and real-time web connectivity. Built for power users who want
complete control over their AI assistant without cloud dependencies or API key
requirements.

### Why Gemma4?

**Gemma4 is the recommended and optimized model** for Xkaliber Agent because:

- 🚀 **Superior Performance** - Exceptional reasoning and task completion
  capabilities
- 🧠 **Enhanced Memory Integration** - Works seamlessly with the neuro-core
  memory system
- ⚡ **Fast Response Times** - Optimized for real-time agentic operations
- 🔧 **Tool Calling Excellence** - Best-in-class bash execution, file
  operations, and API interactions
- 🌐 **Web Integration** - Excellent DuckDuckGo search result processing and
  context injection

### Core Philosophy

- 🔒 **Privacy First** - All processing happens locally, no data leaves your
  machine
- 💾 **Persistent Intelligence** - Memory system learns from every interaction
- 🎯 **True Autonomy** - Autonomous agent mode with full system control
- 🌐 **Offline Capable** - Core features work without internet connection

---

## ⚡ Features

### 🧠 Neuro-Core Memory System

The intelligent long-term memory system ensures your AI agent learns and
remembers important information across sessions:

| Feature                 | Description                                                                                    |
| ----------------------- | ---------------------------------------------------------------------------------------------- |
| **Smart VRAM Recovery** | Automatically manages GPU memory by unloading idle models when memory is full                  |
| **Selective Learning**  | The agent intelligently decides which facts and preferences are worth saving                   |
| **Local Persistence**   | All memory data stored in `~/.config/xkaliber-agent/` - bypasses browser sandbox limitations   |
| **Live UI Feedback**    | Real-time `[X MEMS]` counter shows active memories; `[SAVING...]` indicator pulses when saving |
| **Full Wipe**           | One-click button to instantly clear all session data and the vector database                   |

### 🛡️ System Control & Security

#### Bash Execution

Execute shell commands directly on your host machine through the agent. Perfect
for:

- Running scripts and automation tasks
- System administration operations
- Package management and updates
- Real-time output streaming
- Error handling and status reporting

#### Secure Sudo

Handle root privileges safely through a private UI field:

- Uses `sudo -S` for password piping (reads from stdin)
- **Never saves passwords** to logs or neural memory
- Secure handling prevents credential leakage

### 🛠️ The Agentic Toolbelt

#### 🌐 Netrunner (Web Search)

Real-time web search powered by DuckDuckGo:

- **No API keys required** - completely free
- Inject live search results into the neural stream
- Perfect for up-to-date information queries
- Dynamic information retrieval

#### 📱 WhatsApp Integration

Link your WhatsApp account via QR code authentication:

- Send autonomous notifications to your phone
- Perfect for alerts, system updates, and task completion notices
- Works with WhatsApp Web protocol

#### 🎙️ Piper TTS

High-quality Text-to-Speech synthesis:

- **100% offline** - no internet connection required
- Fast and responsive voice generation
- Perfect for accessibility features or audio feedback

#### 📁 File Manager

Complete file system operations:

- **Read** - View file contents with syntax highlighting
- **Write** - Create and modify files
- **List** - Navigate directory structures
- **Delete** - Remove files and folders
- Full path traversal and management

#### 👁️ Multimodal Vision

Advanced image analysis capabilities:

- Drag-and-drop images for instant analysis
- Works with vision-capable models (Llava, Bakllava, etc.)
- Extract data, describe scenes, analyze charts and diagrams
- Context injection for image-based queries

### ⚡ Autonomous Agent Mode (System Harness)

Toggle the **Sys-Access harness** to enable "True Agency" mode:

#### Shell Autonomy

- Execute bash commands and scripts directly
- Continuous execution with real-time output
- Error handling and status reporting

#### File Operations

- Read, write, delete, and navigate local file systems
- Batch operations support
- Directory tree traversal

#### API Interaction

- Make raw HTTP requests to external REST APIs
- Local service integration
- JSON/XML parsing and handling

#### Netrunner Mode

- Perform live web searches
- Inject real-time data into conversation context
- Dynamic information retrieval

### 📱 Remote Web Interface (Mobile Optimized)

Transform your host into a localized AI server:

- **Enable Localhost Toggle**: One-click server activation
- **Smart Networking**: Automatic local IP detection with port conflict
  resolution (default: 18789)
- **Mobile-Optimized UI**:
  - Dynamic viewports (100dvh)
  - Anti-zoom scaling
  - Touch-friendly components
  - Responsive design for all screen sizes

### 🗣️ CLI Interface

After installation, spawn the agent directly in your terminal:

```bash
xagent
```

Perfect for power users who prefer command-line workflows.

---

## 💻 Common Use Cases

Xkaliber Agent excels at:

- 🔧 **Engineering** - Code generation, debugging, system design
- 🐛 **Troubleshooting** - Error analysis, log investigation, fix
  recommendations
- 🌐 **Live Search** - Real-time web research, fact-checking, news gathering
- 📊 **System Status Review** - Monitor processes, check resources, system
  health
- 📱 **Application Control** - Open, close, and manage applications
- 🔍 **Debugging** - Code review, error trace analysis, testing
- 🖥️ **Remote Control** - Execute commands on host machine, file management
- 💻 **Coding** - Write, review, refactor code across languages
- 📂 **Asset Location** - Find files, search directories, locate resources

---

## 🛠️ Complete Setup Guide

### Prerequisites

#### 1. Install Ollama

Ollama is the backend that runs Gemma4 and other local models.

**Windows:**

- Download from [https://ollama.com/download](https://ollama.com/download)
- Run the Windows installer (.exe)
- Follow the setup wizard
- Ollama starts automatically in system tray

**macOS:**

```bash
# Using Homebrew (Recommended)
brew install ollama

# Manual: Download from ollama.com and drag to Applications
```

**Linux:**

```bash
# Using official script (Recommended)
curl -fsSL https://ollama.com/install.sh | sh

# Manual installation
curl -LO https://ollama.com/download/ollama-linux-amd64
chmod +x ollama-linux-amd64
sudo mv ollama-linux-amd64 /usr/local/bin/ollama
ollama serve
```

#### 2. Pull Required Models

**For Gemma4 (Recommended):**

```bash
# Primary model - Gemma4 (optimized for Xkaliber Agent)
ollama pull gemma4

# Alternative models (if Gemma4 unavailable)
ollama pull gwen3.5
ollama pull gwen3.6
```

**Required - Memory Embeddings:**

```bash
# Required for memory functionality - DO NOT SKIP
ollama pull all-minilm
```

> ⚠️ **Important:** `all-minilm` is essential for the Neuro-Core memory system.
> Without it, memory features will not function.

**Optional - Vision Capabilities:**

```bash
# For image analysis features
ollama pull llava        # Standard vision model
ollama pull bakllava     # Advanced vision model
```

#### 3. Install Node.js

**Windows:**

- Download LTS from [https://nodejs.org/](https://nodejs.org/)
- Run installer (v18+ recommended)
- Verify: `node --version` and `npm --version`

**macOS:**

```bash
brew install node
# Verify
node --version
npm --version
```

**Linux (Ubuntu/Debian):**

```bash
curl -fsSL https://deb.nodesource.com/setup_18.x | sudo -E bash -
sudo apt-get install -y nodejs
# Verify
node --version
npm --version
```

**Linux (Arch):**

```bash
sudo pacman -S nodejs npm
```

**Linux (Fedora/RHEL):**

```bash
sudo dnf install nodejs npm
```

---

## 🪟 Windows Installation

### Step 1: Install Ollama

1. Visit [https://ollama.com/download](https://ollama.com/download)
2. Download Windows installer
3. Run installer and follow wizard
4. Ollama runs automatically in system tray

### Step 2: Pull Models

```powershell
# Open Command Prompt or PowerShell

# Required - Memory embeddings
ollama pull all-minilm

# Recommended - Primary model (Gemma4)
ollama pull gemma4

# Optional - Vision
ollama pull llava
```

### Step 3: Clone Repository

```powershell
git clone https://github.com/sneha-yadav1111/xkaliber-agent.git
cd xkaliber-agent
```

### Step 4: Install Dependencies

```powershell
npm install
```

### Step 5: Launch Application

```powershell
npm start
```

### Step 6: Build Executable (Optional)

```powershell
npm run dist
```

Output: `dist/xkaliber-agent.exe`

---

## 🍎 macOS Installation

### Step 1: Install Ollama

```bash
# Option A: Homebrew (Recommended)
brew install ollama

# Option B: Manual
# Download from ollama.com → drag to Applications
```

### Step 2: Pull Models

```bash
# Required
ollama pull all-minilm

# Recommended
ollama pull gemma4

# Optional
ollama pull llava
```

### Step 3: Install Node.js

```bash
brew install node
# Verify
node --version
npm --version
```

### Step 4: Clone Repository

```bash
git clone https://github.com/sneha-yadav1111/xkaliber-agent.git
cd xkaliber-agent
```

### Step 5: Install Dependencies

```bash
npm install
```

### Step 6: Launch Application

```bash
npm start
```

### Step 7: Build App (Optional)

```bash
npm run dist
```

Output: `dist/Xkaliber Agent.app`

---

## 🐧 Linux Installation

### Step 1: Install Ollama

```bash
# Using official script (Recommended)
curl -fsSL https://ollama.com/install.sh | sh

# OR Manual installation
curl -LO https://ollama.com/download/ollama-linux-amd64
chmod +x ollama-linux-amd64
sudo mv ollama-linux-amd64 /usr/local/bin/ollama
ollama serve
```

### Step 2: Pull Models

```bash
# Required
ollama pull all-minilm

# Recommended
ollama pull gemma4

# Optional
ollama pull llava
```

### Step 3: Install Node.js

**Ubuntu/Debian:**

```bash
curl -fsSL https://deb.nodesource.com/setup_18.x | sudo -E bash -
sudo apt-get install -y nodejs
```

**Arch Linux:**

```bash
sudo pacman -S nodejs npm
```

**Fedora/RHEL:**

```bash
sudo dnf install nodejs npm
```

### Step 4: Clone Repository

```bash
git clone https://github.com/sneha-yadav1111/xkaliber-agent.git
cd xkaliber-agent
```

### Step 5: Install Dependencies

```bash
npm install
```

### Step 6: Launch Application

```bash
npm start
```

### Step 7: CLI Access (Optional)

```bash
# After setup, use in terminal
xagent
```

### Step 8: Build Package (Optional)

```bash
npm run dist
```

Outputs:

- `.AppImage` - Portable Linux application
- `.deb` - Debian/Ubuntu package

---

## 📋 Quick Start Checklist

- [ ] Install Ollama for your platform
- [ ] Pull `all-minilm` (required for memory)
- [ ] Pull `gemma4` (recommended primary model)
- [ ] Install Node.js v18+
- [ ] Clone repository:
      `git clone https://github.com/sneha-yadav1111/xkaliber-agent.git`
- [ ] Navigate: `cd xkaliber-agent`
- [ ] Install deps: `npm install`
- [ ] Launch: `npm start`

---

## 🔧 Configuration

### Model Configuration

In application settings, configure:

```javascript
// Recommended settings for optimal performance
{
  "model": "gemma4",              // Primary model
  "embeddingModel": "all-minilm", // Memory embeddings (REQUIRED)
  "visionModel": "llava"          // Optional - for image analysis
}
```

### Model Switching

Xkaliber Agent supports multiple models. To switch:

1. Open Settings panel in the application
2. Navigate to Model Configuration
3. Select desired model from dropdown:
   - **gemma4** - Primary (Recommended)
   - **gwen3.5** - Alternative
   - **gwen3.6** - Alternative
   - **llava** - Vision tasks
4. Save settings - model loads automatically

### Memory Storage Locations

| OS          | Path                        |
| ----------- | --------------------------- |
| **Linux**   | `~/.config/xkaliber-agent/` |
| **macOS**   | `~/.config/xkaliber-agent/` |
| **Windows** | `%APPDATA%/xkaliber-agent/` |

### Port Configuration

Default localhost port: **18789**

To change:

```bash
export PORT=3000  # Linux/macOS
set PORT=3000     # Windows
npm start
```

Or modify in application settings.

---

## 📖 Usage Guide

### Starting the Agent

**Desktop Mode:**

```bash
npm start
```

**CLI Mode:**

```bash
xagent
```

### Memory Commands

The agent automatically manages memory, but you can control it:

- **View Memories:** Ask "Show me my memories" or "How many memories do I have?"
- **Clear All:** Click the "Full Wipe" button or ask "Clear all memories"
- **Selective Delete:** Ask "Forget about [topic]"

### System Commands

Execute commands naturally:

- "Run `ls -la` in the current directory"
- "Execute `sudo apt update`"
- "Show running processes"
- "Check system memory usage"

### File Operations

Natural file management:

- "Read the contents of config.json"
- "Create a new file called test.py"
- "Delete the temp folder"
- "List all files in /home"

### Web Search

Real-time information:

- "Search for the latest Python tutorials"
- "What's the weather today?"
- "Find information about neural networks"
- "Look up [any topic]"

### Vision Analysis

Drag-and-drop images or ask:

- "Analyze this image"
- "What's in this screenshot?"
- "Read the text from this image"
- "Describe this chart"

---

## 🏗️ Architecture

```
┌─────────────────────────────────────────────────────┐
│              🎨 Electron UI Layer                   │
│   (Dark-themed Desktop App + Mobile Web Interface)  │
└─────────────────────────────────────────────────────┘
                         │
         ┌───────────────┼───────────────┐
         ▼               ▼               ▼
   ┌──────────┐    ┌──────────┐    ┌──────────┐
   │ Renderer │    │  Memory  │    │  Tools   │
   │ Process  │    │  System  │    │  Engine  │
   │ (React)  │    │(VectorDB)│    │ (Bash,   │
   │          │    │          │    │  File,   │
   │          │    │          │    │  HTTP)   │
   └──────────┘    └──────────┘    └──────────┘
         │               │               │
         └───────────────┼───────────────┘
                         ▼
         ┌───────────────────────────────┐
         │      🦙 Ollama Backend         │
         │    (Gemma4 + all-minilm)      │
         │    (Local LLM Inference)      │
         └───────────────────────────────┘
                         │
         ┌───────────────┼───────────────┐
         ▼               ▼               ▼
    ┌─────────┐    ┌───────────┐   ┌──────────┐
    │🌐 Internet│   │💾 Filesystem│  │📱 WhatsApp│
    │(Search) │    │ (Read/Write)│  │(Notify)  │
    └─────────┘    └───────────┘   └──────────┘
```

### Component Breakdown

| Layer        | Component         | Function                                   |
| ------------ | ----------------- | ------------------------------------------ |
| **UI**       | Electron Renderer | Desktop UI + Mobile Web Interface          |
| **Core**     | Memory System     | Vector database with all-minilm embeddings |
| **Core**     | Tool Engine       | Bash, File, HTTP execution                 |
| **Backend**  | Ollama            | LLM inference with Gemma4                  |
| **External** | Services          | Internet, Filesystem, WhatsApp API         |

---

## 🛡️ Security Features

| Feature                 | Protection                            |
| ----------------------- | ------------------------------------- |
| **Local Processing**    | No data sent externally               |
| **Credential Security** | Sudo passwords never stored or logged |
| **Memory Isolation**    | All data in user config directory     |
| **HTTPS Only**          | Encrypted external communications     |
| **Sandbox Bypass**      | Direct filesystem access for tools    |

### Best Practices

1. **Never share sudo credentials** in chat - use secure input field
2. **Review permissions** before granting system access
3. **Regular memory cleanup** - use Full Wipe when needed
4. **Firewall localhost** if exposing remote interface publicly

---

## 🧪 Testing & Development

### Running Tests

```bash
npm test
```

### Development Mode

```bash
npm run dev
```

### SSH Functionality

SSH is currently in **testing phase**. All other features are fully operational.

---

## 📚 Technical Stack

| Component               | Technology              |
| ----------------------- | ----------------------- |
| **Framework**           | Electron 28+            |
| **UI**                  | React + CSS             |
| **LLM Backend**         | Ollama / LM Studio      |
| **Embedding Model**     | all-minilm (via Ollama) |
| **Primary Model**       | Gemma4 (via Ollama)     |
| **TTS Engine**          | Piper TTS               |
| **Web Search**          | DuckDuckGo              |
| **Messaging**           | WhatsApp Web.js         |
| **Markdown**            | Marked.js               |
| **Syntax Highlighting** | Highlight.js            |
| **Runtime**             | Node.js 18+             |

---

## ❓ Troubleshooting

### "Model not found" error

**Solution:**

```bash
# Verify model is downloaded
ollama list

# Pull if missing
ollama pull gemma4
ollama pull all-minilm

# Restart Ollama
ollama serve
```

### Memory not working

**Solution:**

1. Verify `all-minilm` is installed: `ollama list`
2. Check memory storage path exists
3. Clear memory and retry
4. Restart application

### Port already in use

**Solution:**

```bash
# Find process using port 18789
# Linux/macOS
lsof -i :18789

# Windows
netstat -ano | findstr :18789

# Kill process or use different port
```

### Slow response times

**Solutions:**

1. Use Gemma4 (optimized model)
2. Reduce context window size
3. Clear old memories
4. Check system resources (RAM/CPU)
5. Use GPU acceleration if available

### Build fails

**Solution:**

```bash
# Clear cache
rm -rf node_modules
npm cache clean --force

# Reinstall
npm install

# Retry build
npm run dist
```

---

## 🤝 Contributing

We welcome contributions! To contribute:

1. **Fork** the repository
2. **Create** a feature branch: `git checkout -b feature/amazing-feature`
3. **Commit** your changes: `git commit -m 'Add amazing feature'`
4. **Push** to branch: `git push origin feature/amazing-feature`
5. **Open** a Pull Request

### Coding Standards

- Use consistent formatting
- Add comments for complex logic
- Include error handling
- Update documentation for new features

---

## 📄 License

MIT License - See [LICENSE](LICENSE) file for details.

---

## 🔗 Links & Resources

| Resource               | Link                                                                                                     |
| ---------------------- | -------------------------------------------------------------------------------------------------------- |
| **GitHub Repository**  | [github.com/sneha-yadav1111/xkaliber-agent](https://github.com/sneha-yadav1111/xkaliber-agent)           |
| **Ollama Downloads**   | [ollama.com/download](https://ollama.com/download)                                                       |
| **Documentation Wiki** | [github.com/sneha-yadav1111/xkaliber-agent/wiki](https://github.com/sneha-yadav1111/xkaliber-agent/wiki) |
| **Model Library**      | [ollama.com/library](https://ollama.com/library)                                                         |
| **Node.js Downloads**  | [nodejs.org](https://nodejs.org/)                                                                        |

---

## 🆘 Support

- **Issues:**
  [Open an issue on GitHub](https://github.com/sneha-yadav1111/xkaliber-agent/issues)
- **Discussions:**
  [Join GitHub Discussions](https://github.com/sneha-yadav1111/xkaliber-agent/discussions)
- **Wiki:**
  [Check the Wiki](https://github.com/sneha-yadav1111/xkaliber-agent/wiki)

---

## ✅ Important Notes

- **This application only supports Ollama and LM Studio**
- **No API keys required** for web access and surfing
- **Works out of the box** - just download your favorite LLM from Ollama
- **Recommended Models:** Gemma4, Gwen 3.5, or Gwen 3.6
- **SSH functionality** is currently in testing phase
- All other features are fully operational

---

<div align="center">

## ⚔️ Xkaliber Agent

**Local AI. True Autonomy. Zero Restrictions.**

_Built with ❤️ using Gemma4 as the preferred model_

**Version 29** | **MIT License**

Built by [Sneha Yadav](https://github.com/sneha-yadav1111)

</div>
