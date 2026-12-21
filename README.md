# Viper — Official Releases & Documentation

**Multi-domain offensive security, intercepting HTTP/S proxy, whitebox SAST/triage, Web3 protocol auditing, and AI/MCP security testing platform — native Rust & Tauri desktop app + CLI.**

> This repository hosts **official pre-built releases**, checksums, and usage documentation for Viper.
> Download the latest binaries from the [**Releases**](https://github.com/luckysitara/viper-releases/releases) page.

---

## Quick Install (Linux — Ubuntu 24.04+, Kali Linux, Parrot OS)

### 1. Desktop App + CLI (`.deb` Package — Recommended)
Download `viper_0.2.0_amd64.deb` and `SHA256SUMS.txt` from the [latest release](https://github.com/luckysitara/viper-releases/releases/latest):

```bash
# Verify SHA-256 integrity
sha256sum -c SHA256SUMS.txt --ignore-missing

# Install Desktop App + CLI together (auto-resolves dependencies)
sudo apt update
sudo apt install ./viper_0.2.0_amd64.deb
```

Launch Viper:
```bash
# Desktop GUI (or open "Viper" from your applications menu)
viper-app

# CLI & MCP Server
viper --help
viper mcp
```

> **VM / VirtualBox / VMware Note (Kali / Parrot):** If the WebView renders blank under a virtual GPU, launch with:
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
- **Runtime libraries** (automatically installed by `apt install ./viper_*.deb`): `libwebkit2gtk-4.1-0`, `libgtk-3-0`, `libssl3`

---

## What's Included in Viper v0.2.0
- **Proxy & Interception:** HTTP/S MITM proxy, clickable intercept queue, WebSockets, scope & match/replace rules, HAR export, row highlights & notes.
- **Multi-Domain Security Suite:** OWASP API Top 10 auditor, Mobile APK/IPA + Binary AXML + ADB/Frida suite, Binary/Firmware hardening (ELF/PE/Mach-O/ROP), Infrastructure & Database wire-protocol auditors.
- **Enterprise Web3 Protocol Suite:** Solidity/Solana/Move static analysis, DeFi flash-loan & rug-pull detectors, 6-pillar risk/blast-radius engine, live Halmos/Certora/Kontrol formal verification, Module H defensive resilience & STRIDE threat modeling.
- **Offensive Exploitation Modules (Tier 1–3):** Live Frida Bridge, Payload Generator, SQLi/XSS/SSTI Exploit Engines, JWT Attack Suite, Protocol Fuzzer (HTTP/WS/GraphQL/gRPC), Deserialization Exploits, Cloud Misconfig Scanner (AWS/GCP/Azure/K8s), Post-Exploitation, Active Directory, Network Attacks, Evasion Engine, Social Engineering Toolkit.
- **Whitebox Review & Reporting:** 9-language SAST Engine (100+ OWASP patterns), structured Audit Workflow, Finding Triage (scoring, FP detection, dedup, 7-framework compliance), Coverage Tracker, and dark-theme printable HTML/Markdown/CSV Report Generator.
- **AI Brain, Platform Ops & MCP Server (`viper mcp`):** 34 JSON-RPC 2.0 MCP tools, outbound MCP tool discovery, multi-provider LLM failover pool (BYOK, Vertex AI, Ollama, `llama.cpp`, signed-in CLI providers), SHA-256 content-addressed Evidence Vault, and Live Agent Bridge.

---

## Documentation
- [**Complete Usage Guide (`USAGE.md`)**](USAGE.md)
- [**Changelog (`CHANGELOG.md`)**](CHANGELOG.md)
- [**Security & Responsible Use (`SECURITY.md`)**](SECURITY.md)

## Legal & Responsible Use
Viper is built strictly for **authorized security testing, auditing, research, and education**. Only run Viper against systems, applications, and smart contracts you own or have explicit written authorization to test.
