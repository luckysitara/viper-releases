# Viper — Official Releases & Documentation

**Rust-native multi-domain offensive security, intercepting HTTP/S proxy, whitebox SAST/triage, Web3 protocol auditing, Attack Planner, and AI/MCP security testing platform — single-binary desktop app + CLI with zero JVM dependency.**

> This repository hosts **official hardened & signed releases**, checksums, and usage documentation for Viper.
> Latest release: [**Viper v0.2.2**](https://github.com/luckysitara/viper-releases/releases/latest)

---

## Table of Contents

1. [System Requirements](#system-requirements)
2. [Download & Install (Linux — Ubuntu / Kali / Parrot)](#download--install-linux--ubuntu--kali--parrot)
3. [Optional: Verify Cryptographic Signatures (GPG + SHA-256)](#optional-verify-cryptographic-signatures-gpg--sha-256)
4. [Install the DOM Invader Browser Extension](#install-the-dom-invader-browser-extension)
5. [Getting Started & Using Viper](#getting-started--using-viper)
6. [Using the CLI & MCP Server (`viper mcp`)](#using-the-cli--mcp-server-viper-mcp)
7. [Full Capabilities (10 Workspaces · 91 Tabs)](#full-capabilities-10-workspaces--91-tabs)
8. [Upgrading & Uninstalling](#upgrading--uninstalling)
9. [Troubleshooting](#troubleshooting)
10. [Documentation & Legal](#documentation--legal)

---

## System Requirements

- **OS:** Ubuntu 24.04+, Kali Linux Rolling (2024.3+), Parrot OS 6.3+ / Debian 13+ (`glibc >= 2.39`)
- **Architecture:** `x86_64` (`amd64`)
- **Runtime libraries** (installed automatically by `apt`): `libwebkit2gtk-4.1-0`, `libgtk-3-0`, `libssl3`

---

## Download & Install (Linux — Ubuntu / Kali / Parrot)

### Option A: Desktop App + CLI (`.deb` Package — Recommended)
Includes both the desktop GUI (`viper-app`), the CLI + 34-tool MCP server (`viper`), desktop launcher icon, and automatic dependency resolution.

```bash
# 1. Download the latest .deb installer
wget https://github.com/luckysitara/viper-releases/releases/download/v0.2.2/viper_0.2.2_amd64.deb

# 2. Install (apt automatically installs WebKit2GTK / GTK3 / OpenSSL dependencies)
sudo apt update
sudo apt install ./viper_0.2.2_amd64.deb
```

Launch Viper from your Applications menu or terminal:
```bash
viper-app       # Launch Desktop GUI
viper --help    # CLI commands
viper mcp       # Start 34-tool MCP server (stdio)
```

### Option B: Standalone CLI Binary Only (Headless / Servers / CI)
```bash
wget https://github.com/luckysitara/viper-releases/releases/download/v0.2.2/viper
chmod +x viper
sudo mv viper /usr/local/bin/viper
viper --version
```

### Option C: Standalone Desktop Binary (No `.deb` Install)
```bash
wget https://github.com/luckysitara/viper-releases/releases/download/v0.2.2/viper-app
chmod +x viper-app
./viper-app
```

---

## Optional: Verify Cryptographic Signatures (GPG + SHA-256)

Every release artifact is signed with Viper's official **Ed25519 GPG key** (`CBC8630D4192872878B962D8B1F966215FD272B4`):

```bash
# 1. Download the signing key, checksums, signature, and installer
wget https://github.com/luckysitara/viper-releases/releases/download/v0.2.2/{VIPER-RELEASE-SIGNING-KEY.asc,SHA256SUMS.txt,SHA256SUMS.txt.asc,viper_0.2.2_amd64.deb}

# 2. Import the public key (only needed once)
gpg --import VIPER-RELEASE-SIGNING-KEY.asc

# 3. Verify the GPG signature on SHA256SUMS.txt
gpg --verify SHA256SUMS.txt.asc SHA256SUMS.txt

# 4. Verify the SHA-256 hash of the downloaded installer
sha256sum -c SHA256SUMS.txt --ignore-missing
```

---

## Install the DOM Invader Browser Extension

Viper ships a standalone **Manifest V3** Chromium extension for live client-side DOM XSS, prototype pollution, `postMessage`, and CSP analysis:

```bash
wget https://github.com/luckysitara/viper-releases/releases/download/v0.2.2/dom-invader-extension-hardened.zip
unzip dom-invader-extension-hardened.zip -d ~/viper-dom-invader
```

1. Open `chrome://extensions` in Chromium, Chrome, or Brave.
2. Toggle **Developer mode** ON (top right).
3. Click **Load unpacked** and select `~/viper-dom-invader`.

---

## Getting Started & Using Viper

### 1. First-Time Proxy & HTTPS Setup
1. Launch **`viper-app`** and click **Start** in the top bar (proxy listens on `127.0.0.1:8090` by default).
2. **Option A (Easiest):** Click **Browser** in the top bar (or run `viper browser`) to launch a pre-configured Chromium window that automatically proxies through Viper and trusts its CA certificate.
3. **Option B (Your Own Browser):** Export Viper's auto-generated CA certificate and trust it:
   ```bash
   viper ca --out ~/viper-ca.pem

   # Trust system-wide on Ubuntu / Kali / Parrot:
   sudo cp ~/viper-ca.pem /usr/local/share/ca-certificates/viper-ca.crt
   sudo update-ca-certificates
   ```
   *(For Firefox, also import `~/viper-ca.pem` under **Settings → Privacy & Security → Certificates → View Certificates → Authorities → Import**.)*
4. Set your browser proxy to `127.0.0.1:8090`, open the **Scope** popover in the top bar to add your target (e.g., `*.example.com`), and start browsing — captured traffic appears live in **Proxy → History**.

### 2. Core Workflows in the Desktop App
- **Intercept & Modify Traffic:** Toggle **Intercept ON** (`Ctrl+Shift+I`) to hold live requests in the clickable **Proxy → Intercept** queue; right-click rows in **Proxy → History** to add color highlights, inline notes, or send to **Repeater / Intruder**.
- **Navigate Fast:** Press **`Ctrl+K`** for the Command Palette (jump to any of the 10 workspaces or 91 tabs) and **`Ctrl+Shift+F`** for Global Search across traffic, findings, and assets. Switch `.viper` projects from the bottom Status Bar.
- **Run Scans & Whitebox Reviews:**
  - **Scanner → Active / Passive / Nuclei / OOB** for automated web & API vulnerability testing.
  - **Scanner → SAST Engine** to scan source code across 9 languages (100+ OWASP patterns) and click **Save Findings to Project**.
  - **Scanner → Finding Triage** and **Coverage Tracker** to score exploitability, deduplicate, map compliance, and measure coverage.
- **Multi-Domain & Web3 Auditing (`Domains` Workspace):**
  - Audit OpenAPI specs (**API Audit**), APK/IPA binaries & Frida scripts (**Mobile**), ELF/PE/Mach-O & firmware (**Software & Binary**), ports/banners (**Servers & Infra**), wire protocols (**Databases**), and smart contracts / DeFi / Halmos-Certora-Kontrol formal verification / Module H resilience (**Web3 & DLT** + **Protocol Security**).
- **Attack Planner & Command Executor (`Workbench → Attack Planner`):**
  - Pick from 6 categories / 42 modules (AD, Network, Cloud, Post-Exploit, Social Eng, Evasion), generate a plan, click **Check Tools** to verify local CLI binaries, select steps, and execute with built-in destructive-command safety guards.
- **Autonomous AI & Live Agents (`Automation` Workspace):**
  - Configure BYOK, Vertex AI (`gcloud`), Ollama, `llama.cpp`, or signed-in CLI providers (`agy`, `claude`, `codex`, `gemini`) in **AI Brain** / **Platform Ops**.
  - Launch the **49-tool Autonomous AI Agent** (`Automation → AI Agent`) or stream sessions via **Live Agent (ACP)**.
- **Generate Client Reports (`Reports → Report Generator`):**
  - Click **Load Project Findings** and export printable dark-theme **HTML**, **Markdown**, or **CSV** pentest reports with executive summaries, compliance mapping, and remediation plans.

---

## Using the CLI & MCP Server (`viper mcp`)

### Common CLI Commands
```bash
# Run the intercepting proxy headless & save traffic to a project
viper proxy --listen 127.0.0.1:8090 --project ./engagement.viper

# Inspect captured traffic & replay requests
viper history --project ./engagement.viper
viper show 1 --project ./engagement.viper
viper repeat --id 1 --project ./engagement.viper

# Active scan, crawl, or CI/CD headless scan (exit 2 = critical, 1 = high, 0 = clean)
viper scan --id 1 --project ./engagement.viper
viper crawl --target https://example.com --project ./engagement.viper
viper headless --target https://example.com --project ./engagement.viper

# Export HTML/Markdown/JSON report
viper report --project ./engagement.viper --format html --output report.html

# Encode/decode chains & AI analysis
viper decode base64-decode url-decode -i 'JTNDYQ=='
viper ai analyze --id 1 --project ./engagement.viper
```

### Connect Viper's 34-Tool MCP Server to Your AI Coding Agent
Add this to your MCP config for **Claude Code, Cursor, Codex CLI, Gemini CLI, or Google Antigravity**:

```json
{
  "mcpServers": {
    "viper": {
      "command": "viper",
      "args": ["mcp"]
    }
  }
}
```

Exposes 34 tools over JSON-RPC 2.0 stdio — including SAST scanning, finding triage, coverage & pentest report generation, passive/JWT/GraphQL/infra/DB/compliance analyzers, Web3 formal verification, and project DB write-back (`viper_save_finding`, `viper_save_asset`, `viper_store_evidence`).

---

## Full Capabilities (10 Workspaces · 91 Tabs)

| Workspace | Key Capabilities |
| :--- | :--- |
| **Dashboard** | Overview KPIs, Executive Risk gauge, Compliance posture, Activity feed |
| **Proxy** | HTTP/S MITM History (color highlights & notes), clickable Intercept Queue, WebSockets, Match & Replace, Logger |
| **Target** | Site Map, Targets, Auth Crawler, Content Discovery, Browser & Perf |
| **Scanner** | Issues, Orchestrator, Active, Passive (1,300+ checks), OOB/Collaborator, Nuclei, Coverage, Exploit Engine (SQLi/XSS/SSTI), Protocol Fuzzer, Deserialization, SAST Engine (9 languages), Finding Triage, Coverage Tracker |
| **Workbench** | Repeater, Intruder, Turbo Intruder, Comparer, Decoder, Sequencer, Hex Editor, Payload Gen, JWT Attack, Cloud Scanner, Post-Exploit, AD Attacks, Network, Evasion, Social Eng, Audit & Triage, **Attack Planner & Command Executor** |
| **Protocols** | GraphQL, HTTP/2, JWT Editor, gRPC Inspector, Param Miner, Autorize, HTTP Smuggling, CORS Scanner, DOM Invader |
| **Domains** | Assets Inventory, OWASP API Audit, Mobile (APK/IPA/AXML/ADB/Frida), Servers & Infra, Databases, Software & Binary (ELF/PE/Mach-O/ROP/Firmware), Web3 & DLT, Enterprise Protocol Security Suite (6 pillars + Halmos/Certora/Kontrol + Module H) |
| **Automation** | Live Agent (ACP), **49-Tool AI Agent**, AI Brain, Platform Ops (LLM failover, SHA-256 Evidence Vault, redacted alerts, guard rules, retests, outbound MCP, ASM sync), BCheck, Bambdas, Macros, Strike, CI/CD, Extensions, API Import, IP Scan |
| **Reports** | Report Studio, Report Generator (HTML/Markdown/CSV), Compliance & Gaps, Remediation, Audit Trail, Notes, Organizer, PoC Gen, CVSS, Issue KB |
| **Settings** | General & Theme, Proxy & TLS, Scope Profiles, Credentials, Resource Pools, Project |

---

## Upgrading & Uninstalling

```bash
# Upgrade to a newer .deb release (preserves your ~/.viper data and project files)
sudo apt install ./viper_<version>_amd64.deb

# Uninstall Viper
sudo apt remove viper
```

---

## Troubleshooting

- **Blank / white window inside VirtualBox, VMware, or headless GPU setups:**
  ```bash
  WEBKIT_DISABLE_DMABUF_RENDERER=1 viper-app
  ```
- **HTTPS sites show certificate warnings in your browser:**
  Run `viper browser` (pre-configured) or import `viper ca --out ~/viper-ca.pem` into your browser/OS trust store.
- **Checking project data & CA location:**
  Stored in `~/.viper/` by default (override with `viper --data-dir /path`).

---

## Documentation & Legal

- [**Complete Usage Guide (`USAGE.md`)**](USAGE.md) — Detailed reference for every workspace, tab, CLI command, and recipe
- [**Changelog (`CHANGELOG.md`)**](CHANGELOG.md) — Version history
- [**Security & Verification (`SECURITY.md`)**](SECURITY.md) — Signing key fingerprint and responsible-use policy

**Authorized Use Only:** Viper is built strictly for authorized security testing, penetration testing, auditing, and research. Never test systems, applications, or smart contracts without explicit permission from the owner.
