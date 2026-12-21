# Viper — Official Releases & Documentation

**Rust-native multi-domain offensive security, intercepting HTTP/S proxy, whitebox SAST/triage, Web3 protocol auditing, Attack Planner, and AI/MCP security testing platform — single-binary desktop app + CLI with zero JVM dependency.**

> This repository hosts **official pre-built releases**, checksums, and usage documentation for Viper.
> Download the latest binaries from the [**Releases**](https://github.com/luckysitara/viper-releases/releases) page.

---

## Quick Install (Linux — Ubuntu 24.04+, Kali Linux, Parrot OS)

### 1. Desktop App + CLI (`.deb` Package — Recommended)
Download `viper_0.2.1_amd64.deb` and `SHA256SUMS.txt` from the [latest release](https://github.com/luckysitara/viper-releases/releases/latest):

```bash
# Verify SHA-256 integrity
sha256sum -c SHA256SUMS.txt --ignore-missing

# Install Desktop App + CLI together (auto-resolves dependencies)
sudo apt update
sudo apt install ./viper_0.2.1_amd64.deb
```

Launch Viper:
```bash
# Desktop GUI (or open "Viper" from your applications menu)
viper-app

# CLI & 34-tool MCP Server
viper --help
viper mcp
```

> **VM / VirtualBox / VMware Note (Kali / Parrot):** If WebKit2GTK renders blank under a virtual GPU, launch with:
> ```bash
> WEBKIT_DISABLE_DMABUF_RENDERER=1 viper-app
> ```

### 2. Standalone CLI Binary
```bash
chmod +x viper
sudo mv viper /usr/local/bin/viper
viper --help
```

### 3. Viper DOM Invader Browser Extension (Chromium / Chrome / Brave)
1. Download and unzip `dom-invader-extension-hardened.zip` from the [latest release](https://github.com/luckysitara/viper-releases/releases/latest).
2. Open `chrome://extensions` and enable **Developer mode**.
3. Click **Load unpacked** and select the extracted folder.

---

## System Requirements (Linux)
- **Architecture:** `x86_64` (`amd64`)
- **Distros:** Ubuntu 24.04+, Kali Linux Rolling (2024.3+), Parrot OS 6.3+ / Debian 13+ (`glibc >= 2.39`)
- **Runtime libraries** (auto-installed by `apt install ./viper_*.deb`): `libwebkit2gtk-4.1-0`, `libgtk-3-0`, `libssl3`

---

## Full Capabilities (10 Workspaces · 91 Tabs)

### Proxy & Interception (`Proxy`)
- HTTP/S MITM intercepting proxy with auto-generated CA (`viper ca`), clickable **Intercept Queue** with bulk actions & live badge counters, WebSockets, Match & Replace, Logger, HAR export, and right-click History **row color highlights** & **inline notes**.

### Workbench & Attack Planner (`Workbench`)
- **Core Testing:** Repeater, Intruder (Sniper, Battering Ram, Pitchfork, Cluster Bomb), Turbo Intruder (race conditions / single-packet / last-byte sync), Comparer, Decoder, Sequencer, Hex Editor.
- **Attack Planner & Command Execution Engine:** Unified 6-category / **42-module** Attack Catalog (Active Directory, Network, Cloud, Post-Exploitation, Social Engineering, Evasion) with local CLI tool checks, selective step-by-step execution, execution history, timeouts, and destructive-command safety guards.
- **Tier 1–3 Offensive Modules:** Payload Generator, JWT Attack Suite, Cloud Scanner (AWS/GCP/Azure/K8s), Post-Exploitation, AD Attacks, Network Toolkit, Evasion Engine (AMSI/EDR/AV/WAF & LOLBins), Social Engineering Toolkit.
- **Audit & Triage Workflow:** Structured 5-phase audit pipeline (`recon → routing → scenario → review → triage`).

### Scanning, Whitebox SAST & Finding Triage (`Scanner`)
- Passive scanner (1,300+ checks), Active scanner, Orchestrator, OOB / Collaborator, Nuclei runner, Coverage graphs.
- SQLi/XSS/SSTI **Exploit Engine**, **Protocol Fuzzer** (HTTP/WS/GraphQL/gRPC), **Deserialization** Exploits (Java/Python/PHP/.NET/Ruby/Node).
- **SAST Engine** (100+ OWASP-aligned patterns across 9 languages with Save-to-Project), **Finding Triage** (evidence/exploitability scoring, FP detection, dedup, 7-framework compliance), and **Coverage Tracker** (heatmaps & checkpoint/resume).

### Multi-Domain Security Suite (`Domains`)
- **Assets Inventory** with cross-domain AI Deep-Dive handoff.
- **OWASP API Top 10 Auditor** (OpenAPI spec + live probing).
- **Mobile Security (APK/IPA + ADB/Frida):** Pure-Rust Binary AXML decoder, debug/SHA-1 cert & pinning checks, WebView/deeplink/crypto checks, DEX/Smali/JS bundle inspection, Frida Bridge & hook scripts.
- **Binary & Firmware Hardening:** ELF/PE/Mach-O checks (`FORTIFY_SOURCE`, RPATH/RUNPATH, PDB leaks), disassembly, ROP gadgets, secret scanning, firmware signatures (U-Boot/OpenWrt/BusyBox/SquashFS).
- **Servers/Infra & Database Auditors:** Port/banner scanning and wire-protocol DB auditing.
- **Enterprise Web3 & Protocol Security Suite:** Solidity/Solana/Move auditing, DeFi flash-loan & rug-pull detectors, calldata decoder, 6-pillar protocol suite (EIP-1967 graph, Slither/Aderyn/Mythril, Foundry/Echidna/Anvil, runtime monitoring, risk/blast-radius scoring), live **Halmos/Certora/Kontrol** formal verification runner, and **Module H** defensive resilience, STRIDE threat modeling & Full Auto Sweep.

### Protocols & DOM Invader (`Protocols` + Extension)
- GraphQL, HTTP/2, JWT Editor, gRPC Inspector, Param Miner, Autorize, HTTP Smuggling, CORS Scanner, and DOM Invader (plus the Manifest V3 Chromium extension).

### Autonomous AI, Platform Ops & MCP Server (`Automation` + `viper mcp`)
- **49-Tool Autonomous AI Agent:** Planner/worker orchestration with persistent TodoLists, cross-worker trace search, side-question assistant, outbound MCP discovery, and direct access to 49 native Viper tools + guarded Command Execution.
- **Live Agent Bridge (ACP) & AI Brain:** BYOK, Vertex AI (`gcloud`), Ollama, `llama.cpp`, and signed-in CLI providers (`agy`, `claude`, `codex`, `gemini`).
- **Platform Ops:** Multi-provider LLM failover pool, SHA-256 content-addressed Evidence Vault, redacted alerts, guard rules, retests, outbound MCP client, and ASM sync.
- **Viper MCP Server (`viper mcp`):** 34 JSON-RPC 2.0 stdio tools (scanners, SAST, triage, reports, formal verification, and DB write-back) for Claude Code, Cursor, Codex, Gemini CLI, and Antigravity.

### Pentest Reporting (`Reports`)
- **Report Studio & Report Generator:** Self-contained dark-theme printable HTML, Markdown, and CSV pentest reports, Compliance & Gaps, Remediation, Audit Trail, Notes, Organizer, PoC Gen, CVSS, and Issue KB.

---

## Documentation
- [**Complete Usage Guide (`USAGE.md`)**](USAGE.md)
- [**Changelog (`CHANGELOG.md`)**](CHANGELOG.md)
- [**Security & Responsible Use (`SECURITY.md`)**](SECURITY.md)

## Legal & Responsible Use
Viper is built strictly for **authorized security testing, auditing, research, and education**. Only run Viper against systems, applications, and smart contracts you own or have explicit written authorization to test.
