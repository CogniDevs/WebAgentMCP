**English** | [Русский](README.ru.md)

<div align="center">
  <h1 style="border-bottom: none">WebAgentMCP</h1>
  <p>Dual-direction local bridge and MCP host connecting browser-based AI chats to your filesystem, terminal, and external MCP servers — and offloading heavy agent tasks to free web models.</p>
  <p>
    <img src="https://img.shields.io/badge/Daemon-Rust-DEA584?style=for-the-badge&logo=rust&logoColor=white" alt="Rust Daemon" />
    <img src="https://img.shields.io/badge/MCP-Host_%26_Server-0969da?style=for-the-badge" alt="MCP Host" />
    <a href="./LICENSE"><img src="https://img.shields.io/badge/License-MIT-2ea44f?style=for-the-badge" alt="MIT License" /></a>
  </p>
  <p>
    <a href="#supported-platforms">Platforms</a> •
    <a href="#installation">Installation</a> •
    <a href="#usage">Usage</a> •
    <a href="#dual-direction-agent-hub">Dual-Direction Hub</a>
  </p>
</div>

The system combines a Rust background daemon with a browser extension. The extension waits for generation to finish, extracts `<tool>` calls from the response, and forwards them to the daemon, which runs the requested actions and posts the output back into the chat.

```mermaid
flowchart LR
  Chat["Browser AI Chat (DeepSeek / Qwen / Claude / Gemini)"] <-->|"Web-to-Local (<tool> tags)"| Ext["Browser Extension"]
  Ext <-->|"127.0.0.1:5505"| Daemon["webagentmcp Rust Daemon (FS / Terminal / stdio MCP)"]
  IDE["Coding Agents (Antigravity / Cursor / Claude Code)"] -->|"Agent-to-Web (OpenAI v1 / MCP)"| GW["Gateway (:5506) + Anti-Ban Guard"]
  GW --> Chat
```

## Supported Platforms

- Google AI Studio
- DeepSeek
- ChatGPT
- Claude
- Gemini
- Qwen (`chat.qwen.ai`, `chat.qwenlm.ai`)
- Kimi
- Z.ai

---

## Installation

### 1. Build from Source

Requires a working Rust toolchain:

```bash
cd daemon
cargo build --release
```

Binary will be located at `daemon/target/release/webagentmcp-daemon` (or `.exe` on Windows).

### 2. Setup Wizard

Run the binary or execute the setup command:

```bash
webagentmcp setup
```

The wizard will:

1. Prompt for UI language (English / Russian).
2. Install the binary into `~/.webagentmcp/bin` and add it to user `PATH` (both `webagentmcp` and alias `wamcp` will be available).
3. Extract the browser extension into `~/.webagentmcp/extension/` and copy the path to clipboard.

### 3. Load Extension in Browser

- **Chrome / Edge / Brave / Chromium:**
  1. Open `chrome://extensions/` (or `edge://extensions/`).
  2. Enable **Developer mode** in top right corner.
  3. Click **Load unpacked**.
  4. Paste path from clipboard (`~/.webagentmcp/extension/`).

- **Firefox:**
  1. Open `about:debugging#/runtime/this-firefox`.
  2. Click **Load Temporary Add-on...** and select `manifest.json` inside the extension directory.

---

## Usage

1. Open a terminal inside your target project directory:
   ```bash
   webagentmcp
   ```
   _(daemon binds to `127.0.0.1:5505` and sets current directory as workspace)_.
2. Open any supported AI chat in browser.
3. Open the WebAgentMCP Side Panel in browser and click **"Initialize Agent in Chat"**.
4. Send a task in the chat; the model can then read files, apply edits, and run commands in your workspace.

### CLI Commands

```bash
webagentmcp                # Start daemon in current directory
webagentmcp -d /path/dir   # Start daemon with explicit workspace directory
webagentmcp --tray         # Start detached in background with system tray icon
webagentmcp stop           # Stop running daemon instance
webagentmcp status         # Show status, active port, workspace, and MCP servers
webagentmcp workspace get  # Print current workspace directory
webagentmcp workspace set <path> # Change workspace directory on the fly
webagentmcp setup          # Re-run setup/maintenance wizard
webagentmcp uninstall      # Remove ~/.webagentmcp files
```

### Managing External MCP Servers

The daemon can host external MCP servers via `stdio` (JSON-RPC) and expose their tool schemas directly to the AI chat:

```bash
# Add an MCP server
webagentmcp mcp add db-server npx -y @modelcontextprotocol/server-postgres postgresql://localhost/mydb

# List registered servers
webagentmcp mcp list

# Toggle on/off without removing
webagentmcp mcp toggle db-server off

# Remove server
webagentmcp mcp remove db-server
```

---

## Built-in Tools

<details>
<summary>13 built-in workspace, terminal, and MCP tools</summary>

- `view_dir`: prints directory tree in ASCII format, respecting `.gitignore` rules and ignoring binaries/caches.
- `read`: reads an entire file, redacting exposed secrets/tokens and paginating large files.
- `read_lines`: reads an exact line range with 1-based line numbering.
- `search_code`: searches the codebase via regex or literal text.
- `write`: writes or overwrites a file (automatically strips accidental markdown fences).
- `patch`: replaces a matched text block within a file.
- `replace`: replaces lines within specified start/end line bounds.
- `terminal_run`: synchronous terminal execution (up to 120s) with UTF-8 stdout/stderr capture.
- `terminal_bg`: launches long-running background processes (dev servers, builds) and returns the PID.
- `terminal_logs`: reads background process stdout/stderr by PID.
- `terminal_kill`: terminates a background process by PID.
- `cron_monitor`: waits for N seconds, then returns the latest background process logs.
- `mcp_call`: executes tools on registered external MCP servers.

</details>

---

## Notes & Troubleshooting

- **Windows Console Encoding:** internal `cmd.exe` outputs are handled using an OEM codepage (`CP_OEMCP` / CP866) fallback decoder, preventing replacement characters («») in Cyrillic paths and command results.
- **Line Endings (CRLF vs LF):** file patch and replace tools automatically normalize line endings between Windows files and browser text inputs.
- **Large Output Handling:** outputs exceeding browser chat limits are returned as initial readable slices with exact follow-up continuation commands (`<tool='read_lines'>`), while full raw logs are preserved on disk at `.webagentmcp/last_output.txt`.
- **Background Mode:** launching with `--tray` detaches the console window and routes actions to the system tray. Use `webagentmcp stop` to stop it from CLI.

---

## Dual-Direction Agent Hub

WebAgentMCP supports two workflows:

### 1. Web-to-Local (Control Local Machine from Web Chat)
Work inside web chat interfaces (DeepSeek, Qwen, Claude, AI Studio). The model generates `<tool>...</tool>` tags, and the local `webagentmcp` daemon executes them in your workspace, returning stdout directly into the chat.

### 2. Agent-to-Web (Delegate Heavy Tasks to Free Web Models)
Coding agents (Antigravity, Claude Code, Cursor, Aider) can delegate multi-file refactoring and reasoning tasks to free web models (DeepSeek-R1 with reasoning, Qwen 3.7 Max with search) to save paid tokens.

#### Unified OpenAI-compatible Gateway:
```bash
npm run gateway
```
Runs at `http://127.0.0.1:5506/v1` and supports:
- `POST /v1/chat/completions` (JSON & SSE streaming with `reasoning_content`)
- Models: `deepseek-reasoner` (R1), `deepseek-chat` (V3), `qwen3.7-max`, `qwen3.7-plus`, `qwen-turbo`.
- **Anti-Ban Guard**: native WASM PoW solver for DeepSeek, session thread reuse, and randomized request jitter (600–2000ms).

#### Agent MCP Server:
```bash
npm run mcp
```
Provides tools for external coding agents:
- `ask_web_model`: single-turn query with thinking/reasoning extraction.
- `delegate_vibe_coding`: offloads multi-file refactoring and code generation to free web models.

---

## License

MIT License. See [LICENSE](LICENSE).
