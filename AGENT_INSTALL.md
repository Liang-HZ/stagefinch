# Install Stagefinch (Instructions for AI Agents)

You are an AI assistant helping the user install **Stagefinch** (formerly *Agent in Chrome*).

Stagefinch connects local MCP-compatible AI agents directly to the user's **real, signed-in Google Chrome** (or Edge / Brave / Vivaldi / Opera / Arc) over Chrome Native Messaging + local stdio MCP. **Zero cloud relay, zero telemetry, zero runtime dependencies.**

---

## Gate 0: Language, Agency & Capability Check (Do This First)

1. **Always reply in the user's language** (Chinese if the user wrote Chinese, English if English, etc.).
2. **Check whether you have a terminal / shell execution tool**:
   - **If you HAVE a terminal / shell tool** → **YOU execute the entire setup end-to-end.** Continue directly to **Step 1**.
     - **NEVER hand the user a manual Terminal/PowerShell tutorial**, never tell them to open `nodejs.org` and double-click `.pkg`/`.msi`, and never tell them to manually run `node -v`, `stagefinch install`, or `stagefinch check`.
     - **Approval-only rule for missing prerequisites**: If a prerequisite (such as Node.js 18+) is genuinely missing and you pause to confirm before installing it, ask **ONLY a single concise yes/no approval question** (stating what you will install and where — e.g., an isolated official Node.js 22 LTS runtime in `~/.stagefinch/node`, zero `sudo`, zero system/shell-profile changes, removed on uninstall). **Do not** give manual installation steps. The moment the user approves, **you** install the missing runtime and complete all remaining installation and self-check steps automatically.
     - **Only TWO actions legitimately require a user click** (because OS/app security boundaries forbid CLI automation):
       1. Clicking **Add to Chrome** in the Chrome Web Store (*only if `extension.loaded === false`* in Step 3).
       2. Clicking reload/reconnect MCP in their AI client (e.g., `/mcp` or MCP Servers refresh in Step 4b) — *only AFTER you have already installed everything and verified Step 4a*.
   - **If you genuinely do NOT have a terminal / shell tool** (pure desktop/web chat client with no bash/exec/PowerShell tool) → **never pretend to run commands.** Follow **No-Terminal Guided Setup** below, then stop and guide the user step by step.

### No-Terminal Guided Setup (Only When You Have No Shell Tool)

Ask the user for their **OS** (macOS / Windows / Linux) and **AI client name** if not already known, then hand them these exact copy-paste steps:

1. **Run one command in Terminal (macOS/Linux) or PowerShell (Windows)** — requires Node.js 18+ (`https://nodejs.org` LTS if missing):
   ```bash
   npx -y stagefinch@latest install --yes
   ```
   *(Mainland China / slow npm registry fallback: `npx -y --registry=https://registry.npmmirror.com stagefinch@latest install --yes`)*
   - Running `install` once in a terminal is **required even if your app has a GUI "Add MCP Server" form**: it registers Chrome's Native Messaging Host (`dev.stagefinch.host`) and generates a launcher with Node's absolute path (GUI apps often cannot find `node`/`npx` on `PATH`). If your client is not in the 19 built-in clients and you do not want unrelated clients touched, run `npx -y stagefinch@latest install --yes --no-agents` instead.
2. **Install the Chrome extension (1 click, no Chrome restart needed)**:
   - **Chrome Web Store (recommended, auto-updates)**: https://chromewebstore.google.com/detail/stagefinch/menddiogpdbejmgoeikokenecambioml → click **Add to Chrome / 添加至 Chrome** → pin Stagefinch from the puzzle icon 🧩.
   - **Offline / restricted-network fallback (no Web Store needed)**: open `chrome://extensions` → enable **Developer mode / 开发者模式** → **Load unpacked / 加载已解压的扩展程序** → choose `~/.stagefinch/extension` (macOS/Linux; press `⌘⇧G` on macOS) or `%USERPROFILE%\.stagefinch\extension` (Windows) → confirm ID `eknmigackgheebnojadpjepdoebpfnil` → pin to toolbar.
3. **If the user's desktop client is NOT auto-configured by the installer**, have them add an MCP stdio server in their app's **Settings → MCP** UI using:
   - **Server name**: `stagefinch`
   - **macOS / Linux**: Command = `/Users/<user>/.stagefinch/runtime/mcp-launcher.sh` (replace with their actual home path, or run `npx -y stagefinch@latest check --print-config=json` and copy `mcp.launcher`), Args = *(empty)*.
   - **Windows**: Command = `cmd`, Args = `["/c", "C:\\Users\\<user>\\.stagefinch\\runtime\\mcp-launcher.bat"]` (never put `.bat` directly in `command`; run `npx -y stagefinch@latest check --print-config=json` and copy `mcp.launcher` verbatim).
4. **Reload / restart the client** (and approve any client-side MCP trust prompt if shown), then ask you to list their open Chrome tabs to verify `browser_status` returns `connected: true`.

---

## Step 1: Ensure Node.js 18+ Yourself, Then Install Stagefinch

Stagefinch requires **Node.js 18+** and **Chrome 125+** (or Edge / Brave / Vivaldi / Opera / Arc; or CLI/headless mode with `STAGEFINCH_LAUNCH=1`).

### Step 1a: Probe Existing Node.js 18+ (Including Non-Default GUI PATHs)

GUI apps (Antigravity, Cursor, Windsurf, Claude Desktop, Trae, WorkBuddy) often launch shells without Homebrew / nvm / fnm / Volta on `PATH`. **Always probe common locations first** — if Node.js 18+ is already installed, use it directly with zero user prompt:

**macOS / Linux (`sh` / `bash` / `zsh`):**
```bash
NODE_BIN=""
check_node() {
  [ -x "$1" ] || return 1
  ver="$("$1" -p 'process.versions.node.split(".")[0]' 2>/dev/null || true)"
  [ "${ver:-0}" -ge 18 ] 2>/dev/null
}
if command -v node >/dev/null 2>&1 && check_node "$(command -v node)"; then
  NODE_BIN="$(command -v node)"
fi
for d in \
  "$HOME/.stagefinch/node/bin" \
  /opt/homebrew/bin /usr/local/bin \
  "$HOME/.volta/bin" "$HOME/.fnm/current/bin" \
  "$HOME/.asdf/shims" "$HOME/.local/share/mise/shims"; do
  [ -n "$NODE_BIN" ] && break
  check_node "$d/node" && NODE_BIN="$d/node"
done
if [ -z "$NODE_BIN" ] && [ -d "$HOME/.nvm/versions/node" ]; then
  for v in $(ls -1r "$HOME/.nvm/versions/node" 2>/dev/null); do
    check_node "$HOME/.nvm/versions/node/$v/bin/node" && NODE_BIN="$HOME/.nvm/versions/node/$v/bin/node" && break
  done
fi
echo "NODE_BIN=${NODE_BIN:-MISSING}"
```

**Windows (PowerShell):**
```powershell
$nodeBin = $null
$candidates = @(
  (Get-Command node -ErrorAction SilentlyContinue | Select-Object -ExpandProperty Source),
  "$env:USERPROFILE\.stagefinch\node\node.exe",
  "$env:ProgramFiles\nodejs\node.exe",
  "$env:LOCALAPPDATA\Programs\nodejs\node.exe",
  "$env:APPDATA\nvm\current\node.exe",
  "$env:USERPROFILE\.volta\bin\node.exe"
)
foreach ($c in $candidates) {
  if ($c -and (Test-Path $c)) {
    $maj = (& $c -p 'process.versions.node.split(".")[0]' 2>$null | Out-String).Trim()
    if ($maj -match '^\d+$' -and [int]$maj -ge 18) { $nodeBin = $c; break }
  }
}
Write-Output ("NODE_BIN=" + $(if ($nodeBin) { $nodeBin } else { "MISSING" }))
```

- **If `NODE_BIN` is found**: prepend `dirname "$NODE_BIN"` to `PATH` in your shell commands and skip directly to **Step 1c**.

### Step 1b: If Node.js 18+ Is Missing — Bootstrap an Isolated Runtime Yourself

If `NODE_BIN=MISSING`:
- **NEVER ask the user to download `.pkg`/`.msi`, visit `nodejs.org`, or open Terminal.**
- Ask **at most one concise yes/no approval** (if not already explicitly approved in the user's request): explain that you will download an isolated official Node.js 22 LTS archive (SHA-256 verified) into `~/.stagefinch/node` — **zero `sudo`, zero system/shell-profile changes, automatically cleaned up by `stagefinch uninstall`** — and then finish installing and verifying Stagefinch automatically.
- Once approved (or already authorized), **you** execute the bootstrap below (auto-falls back from `nodejs.org` to `npmmirror.com` for Mainland China / slow networks):

**macOS / Linux (`sh` / `bash` / `zsh`):**
```bash
set -eu
OS="$(uname -s | tr '[:upper:]' '[:lower:]')"
ARCH="$(uname -m)"
if [ "$OS" = "darwin" ] && [ "$ARCH" = "x86_64" ] && [ "$(sysctl -n sysctl.proc_translated 2>/dev/null || echo 0)" = "1" ]; then
  ARCH="arm64"
fi
case "$ARCH" in
  arm64|aarch64) ARCH="arm64" ;;
  x86_64|amd64)  ARCH="x64" ;;
  *) echo "Unsupported arch: $ARCH" >&2; exit 1 ;;
esac

TMP="$(mktemp -d)"
trap 'rm -rf "$TMP"' EXIT

DOWNLOADED=""
for base in "https://nodejs.org/dist/latest-v22.x" "https://npmmirror.com/mirrors/node/latest-v22.x"; do
  rm -f "$TMP/SHASUMS256.txt" "$TMP/node.tar.gz"
  curl -fsSL --connect-timeout 8 --max-time 25 "$base/SHASUMS256.txt" -o "$TMP/SHASUMS256.txt" 2>/dev/null || continue
  LINE="$(grep -E "^[0-9a-f]{64}  node-v22\.[0-9]+\.[0-9]+-${OS}-${ARCH}\.tar\.gz$" "$TMP/SHASUMS256.txt" | head -n 1 || true)"
  SHA="$(printf '%s\n' "$LINE" | awk '{print $1}')"
  FILE="$(printf '%s\n' "$LINE" | awk '{print $2}')"
  [ -n "$SHA" ] && [ -n "$FILE" ] || continue
  curl -fsSL --connect-timeout 10 --max-time 180 "$base/$FILE" -o "$TMP/node.tar.gz" 2>/dev/null || continue
  if command -v shasum >/dev/null 2>&1; then
    ACTUAL="$(shasum -a 256 "$TMP/node.tar.gz" | awk '{print $1}')"
  else
    ACTUAL="$(sha256sum "$TMP/node.tar.gz" | awk '{print $1}')"
  fi
  if [ "$ACTUAL" = "$SHA" ]; then
    DOWNLOADED="$TMP/node.tar.gz"
    break
  fi
done
[ -n "$DOWNLOADED" ] || { echo "Failed to download and verify Node.js 22 LTS" >&2; exit 1; }

mkdir -p "$HOME/.stagefinch"
chmod 700 "$HOME/.stagefinch"
rm -rf "$HOME/.stagefinch/node.tmp"
mkdir -p "$HOME/.stagefinch/node.tmp"
tar -xzf "$DOWNLOADED" --strip-components=1 -C "$HOME/.stagefinch/node.tmp"
touch "$HOME/.stagefinch/node.tmp/.stagefinch-managed"
rm -rf "$HOME/.stagefinch/node"
mv "$HOME/.stagefinch/node.tmp" "$HOME/.stagefinch/node"

export PATH="$HOME/.stagefinch/node/bin${PATH:+:$PATH}"
node --version
```

**Windows (PowerShell):**
```powershell
$ErrorActionPreference = "Stop"
$ProgressPreference = "SilentlyContinue"
$rawArch = if ($env:PROCESSOR_ARCHITEW6432) { $env:PROCESSOR_ARCHITEW6432 } else { $env:PROCESSOR_ARCHITECTURE }
$arch = if ($rawArch -eq "ARM64") { "arm64" } else { "x64" }
$sfDir = Join-Path $env:USERPROFILE ".stagefinch"
New-Item -ItemType Directory -Path $sfDir -Force | Out-Null
$tmp = Join-Path $sfDir ("node.tmp-" + [guid]::NewGuid().ToString("N"))
New-Item -ItemType Directory -Path $tmp -Force | Out-Null
try {
  $zip = Join-Path $tmp "node.zip"
  $ok = $false
  foreach ($base in @("https://nodejs.org/dist/latest-v22.x", "https://npmmirror.com/mirrors/node/latest-v22.x")) {
    try {
      $sums = (Invoke-WebRequest -UseBasicParsing -Uri "$base/SHASUMS256.txt" -TimeoutSec 25).Content
      $line = ($sums -split "\r?\n") | Where-Object { $_ -match "^[0-9a-f]{64}  node-v22\.\d+\.\d+-win-$arch\.zip$" } | Select-Object -First 1
      if (-not $line) { continue }
      $parts = $line.Trim() -split "\s+"
      Invoke-WebRequest -UseBasicParsing -Uri "$base/$($parts[1])" -OutFile $zip -TimeoutSec 180
      if ((Get-FileHash $zip -Algorithm SHA256).Hash.ToLower() -eq $parts[0].ToLower()) { $ok = $true; break }
    } catch { continue }
  }
  if (-not $ok) { throw "Failed to download and verify Node.js 22 LTS" }
  $extract = Join-Path $tmp "extract"
  Expand-Archive -Path $zip -DestinationPath $extract -Force
  $inner = Get-ChildItem -Directory $extract | Select-Object -First 1
  New-Item -ItemType File -Path (Join-Path $inner.FullName ".stagefinch-managed") -Force | Out-Null
  $dest = Join-Path $sfDir "node"
  if (Test-Path $dest) { Remove-Item -Recurse -Force $dest }
  Move-Item $inner.FullName $dest
  $env:PATH = "$dest;$env:PATH"
  & "$dest\node.exe" --version
} finally {
  Remove-Item -Recurse -Force $tmp -ErrorAction SilentlyContinue
}
```

- Because Stagefinch's `mcp-launcher.sh`/`.bat` and `native-host-launcher.sh`/`.bat` pin `process.execPath` and prepend its directory to `PATH`, everything (MCP, Chrome Native Host, CLI, and auto-update) works permanently with `~/.stagefinch/node` without touching system `PATH`.
- If the user explicitly prefers a system-wide package manager instead (`brew install node`, `winget install OpenJS.NodeJS.LTS`), **you** run that command after their approval — never tell them to run it manually.

### Step 1c: Self-Identify Your Host Client & Run `install`

Identify which AI client you are running inside and check whether it is in Stagefinch's **19 built-in auto-adapted clients**:
- `claude-code`, `claude-desktop`, `cursor`, `windsurf`, `codex`, `antigravity`, `gemini`, `opencode`, `kimi`, `trae`, `trae-cn`, `qoder-cli`, `qoder-cli-cn`, `qoder-ide`, `qoder-ide-cn`, `workbuddy`, `workbuddy-ai`, `zcode`, `deepseek-harness`.

Run the matching install command yourself (keep `dirname "$NODE_BIN"` or `$HOME/.stagefinch/node/bin` prepended to `PATH` in the same shell call if `node` is not on your default shell `PATH`):

- **Your host client IS in the 19 built-in list** (or the user asked to configure all detected clients):
  ```bash
  # Configure ONLY your host client (recommended when user asks for one client):
  npx -y stagefinch@latest install --yes --agents=<id>

  # Or configure ALL detected built-in clients on this machine:
  npx -y stagefinch@latest install --yes
  ```
- **Your host client is NOT in the 19 built-in list** (unlisted / unknown / future client):
  ```bash
  # Install local runtime, Native Messaging Host, token, and skills WITHOUT modifying unrelated clients:
  npx -y stagefinch@latest install --yes --no-agents
  ```
- **Mainland China / slow npm registry automatic fallback**: if the first `npx` command fails or times out, **immediately retry yourself** with `--registry=https://registry.npmmirror.com` right after `npx -y` (e.g. `npx -y --registry=https://registry.npmmirror.com stagefinch@latest install --yes --agents=<id>`). Never ask the user to retry manually.

What `install` sets up (all reversible, all edited configs backed up automatically):
1. Local runtime (`host.mjs`, `server.mjs`, launchers) in `~/.stagefinch/runtime/`, unpacked extension copy in `~/.stagefinch/extension/`, and `~/.local/bin/stagefinch` (macOS/Linux when `~/.local/bin` exists).
2. Chrome Native Messaging Host (`dev.stagefinch.host`) across detected Chromium browsers, whitelisting both Chrome Web Store ID (`menddiogpdbejmgoeikokenecambioml`) and unpacked ID (`eknmigackgheebnojadpjepdoebpfnil`).
3. Per-machine connection token (`~/.stagefinch/token`, mode `0600`).
4. Local `stagefinch` skill & 7 reference guides in `~/.stagefinch/skills/stagefinch/` (plus automatic symlinks for registered built-in skill directories unless `--no-agents` is set, never overwriting user-managed directories).

---

## Step 2: Unlisted / Unknown / Future Client — 4-Step Autonomous Loop

*(Skip to Step 3 if Step 1c already registered your host client.)*

1. **Fetch exact machine facts as pure JSON** (read-only; **never scrape localized CLI prose**):
   ```bash
   npx -y stagefinch@latest check --json --offline
   ```
   *(Need a TOML or Claude CLI snippet instead? Run `npx -y stagefinch@latest check --print-config=toml` or `--print-config=claude-cli`.)*

   Read these exact fields from the JSON output:
   - `mcp.name`: always `"stagefinch"`.
   - `mcp.launcher`: `{ command, args, env }` — **always use this for GUI / IDE / desktop apps** (it pins Node's absolute path because GUI apps lack terminal `PATH`; on Windows, copy `command: "cmd"` and `args: ["/c", "<path>\\mcp-launcher.bat"]` **verbatim** — never spawn `.bat` directly).
   - `mcp.node`: `{ command: "<absolute node>", args: ["<serverPath>"], env: {} }` — or `mcp.npx` (`npx -y stagefinch serve`) for CLI clients.
   - `skills.dir` & `skills.skillFile`: local path to `SKILL.md` (`~/.stagefinch/skills/stagefinch/SKILL.md`).

2. **Discover your host client's MCP configuration by evidence order** (do not guess paths):
   1. **Official CLI subcommand**: check `<client> mcp --help` / `<client> mcp add --help` — prefer the client's own CLI command when available.
   2. **Client docs & standard OS config locations**: inspect your client's documentation or standard directories (`~/.<client>/`, `~/.config/<client>/`, `~/Library/Application Support/<Client>/`, `%APPDATA%\<Client>\`, or workspace `.mcp.json`).
   3. **Mirror a sibling MCP entry**: if the config file already lists another MCP server, copy its exact schema shape (`mcpServers` vs `servers` vs `context_servers`, `type: "stdio"`, `enabled`/`disabled`, JSON/JSONC/TOML/YAML).

3. **Safe write discipline**:
   - **Back up the config file first** (`<file>.bak-<timestamp>`) and tell the user the backup path.
   - Make a **surgical edit touching ONLY the `stagefinch` key**: preserve existing JSONC comments and unrelated servers, always use absolute paths (never unexpanded `~`), and keep Windows `cmd /c` verbatim.
   - **Validate syntax** (JSON/TOML/YAML) immediately after writing. For JSONC files, strip `//` / `/* */` comments and trailing commas *in memory only* when parsing — never rewrite comments out of the file.
   - If the client stores MCP config only in a GUI / SQLite database / opaque store, or you cannot verify the exact config file with certainty, **do not guess or corrupt files** — ask the user **one concise question** with the exact ready-to-paste `command` and `args` from `mcp.launcher` / `mcp.node`.

4. **Hook up usage guidance (Skill / Rules)**:
   - If your client has a clean, documented skills or global rules directory, symlink/copy `skills.dir` or reference `skills.skillFile` non-destructively (never overwrite an existing user-managed skill or rules file; you can also read it offline via `npx -y stagefinch@latest skill`).
   - Core safety and workflow rules are already auto-injected on every MCP connection via `InitializeResult.instructions`, so Stagefinch still operates safely even if your client has no skill directory.

---

## Step 3: Chrome Extension (1 Click Store or Offline Unpacked Fallback)

Check `extension.loaded` in the JSON output from `npx -y stagefinch@latest check --json --offline`:

- **If `extension.loaded === true`** → skip directly to **Step 4**!
- **Otherwise**, Chrome forbids installing extensions from CLI. Give the user the primary 1-click option **and** proactively mention the offline fallback if they cannot reach the Chrome Web Store:

> **Option 1 (Recommended — Chrome Web Store, auto-updates):**
> 1. Open https://chromewebstore.google.com/detail/stagefinch/menddiogpdbejmgoeikokenecambioml in Chrome and click **Add to Chrome / 添加至 Chrome**.
> 2. Click the puzzle-piece icon 🧩 next to the address bar and **pin Stagefinch** to the toolbar.
>
> **Option 2 (Offline / Mainland China fallback — no Chrome Web Store needed):**
> 1. Open `chrome://extensions` and turn on **Developer mode / 开发者模式** (top right).
> 2. Click **Load unpacked / 加载已解压的扩展程序** and select the exact `extension.dir` path from `--json` (`~/.stagefinch/extension` on macOS/Linux, press `⌘⇧G` on macOS; `%USERPROFILE%\.stagefinch\extension` on Windows).
> 3. Confirm the extension card ID is `eknmigackgheebnojadpjepdoebpfnil` and pin it to the toolbar.
>
> **No Chrome restart needed** — Chrome loads the Native Messaging manifest dynamically and the extension connects automatically (or click the extension icon → **Reconnect / 立即重连**).

---

## Step 4: Honest Two-Stage Verification

1. **Stage 4a — Immediate same-session health check (always run this yourself now)**:
   ```bash
   npx -y stagefinch@latest check --json --offline
   ```
   *(Safe to run even while another AI client holds the bridge — uses read-only `role: "diag"`.)*
   Inspect the specific JSON fields directly: `installed === true`, `smokeTest.ok === true`, `nativeHost.installed === true`, and `extension.loaded === true` (if the user already installed the extension). Note that `check --json --offline` exits `1` (`ok: false`) while `extension.loaded === false` or when `--no-agents` intentionally skipped unrelated detected built-in clients — check `problems` and those specific booleans rather than treating exit code `1` alone as a setup failure.

2. **Stage 4b — Post-reload live MCP verification**:
   - Do **not** forcibly kill or restart the user's client or Chrome. Ask the user to reload MCP in their client:
     - Claude Code / WorkBuddy: run `/mcp`
     - WorkBuddy AI / Cursor / Windsurf / Antigravity / Trae / Claude Desktop / unlisted GUI apps: reconnect `stagefinch` in **Settings → MCP** (and click **Trust / Authorize** if the client shows a security approval gate), or open a fresh session / restart the client if it has no reload button.
   - Note that **your current session usually cannot see newly added `browser_*` tools until MCP is reloaded**.
   - Once `browser_*` tools are loaded, verify live by calling:
     - `browser_status` → confirm `connected: true`
     - `browser_tabs_list` → confirm it returns the user's real open tabs
   - **Never claim end-to-end connection succeeded until `browser_status` returns `connected: true`.** If reload is still pending, clearly report that on-disk installation & bridge checks passed and MCP reload is the final pending step.

---

## Step 5: Report Back & Give Ready-to-Use First Prompts

Tell the user (in their language):

1. **What was configured**: exact registered client(s) (plus whether an isolated Node.js runtime was installed in `~/.stagefinch/node`, and backup path if you edited an unlisted client config), plus how to remove a single client (`npx -y stagefinch@latest uninstall --agents=<id>` for a built-in client, or delete the `stagefinch` entry / restore the backup file for a manually configured unlisted client).
2. **Chrome extension status**: Store build (auto-updates) or unpacked build (`extension.dir`).
3. **Verification result**: Stage 4a (`check --json`) result and Stage 4b (`browser_status` / `browser_tabs_list` result, or the exact remaining reload/click action).
4. **3 ready-to-try prompts** once connected:
   - *"List all my open Chrome tabs and summarize them by topic"*
   - *"Check console errors and failed network requests on my current page"*
   - *"Capture the next API request on this page and export it as a runnable cURL command"*
5. **Maintenance & offline commands**:
   - Auto-updates: Store extension updates via Chrome; local bridge auto-updates same-major versions in the background (opt out: `STAGEFINCH_NO_AUTO_UPDATE=1`).
   - Manual update: `npx -y stagefinch@latest update`
   - Self-check (works anytime, including while agents are running): `npx -y stagefinch@latest check`
   - Offline guide / skill export: `npx -y stagefinch@latest guide` · `npx -y stagefinch@latest skill`
   - Uninstall (fully reversible — also removes managed `~/.stagefinch/node` if bootstrapped): `npx -y stagefinch@latest uninstall`

---

## Security Rules for Installing Agents

- Never read, copy, or print `~/.stagefinch/token`, exported cookies, or unrelated API keys in client config files.
- Never overwrite or delete unrelated MCP servers or user-managed skills.
- Never silently restart the user's Chrome or IDE.
- Bootstrapping an official SHA-256-verified Node.js 22 LTS archive into `~/.stagefinch/node` (with `.stagefinch-managed` marker, zero `sudo`, zero system/shell-profile edits) is the approved, reversible user-space setup path when Node.js 18+ is missing.
