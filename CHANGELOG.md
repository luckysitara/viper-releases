# Changelog

## v0.2.4
- **Native Two-Window Viper Splash Screen:** Full-size centered dark splash window (`splash.html` with a minimal logo-only triple-pulsing Viper emblem) appears immediately at startup while the main workspace hydrates cleanly in the background — eliminating Linux GTK white-window flashes.
- **Resilient AI Streaming & Long-Running Model Timeouts:** Enabled OpenAI-compatible SSE streaming (`stream: true`) with automatic JSON/SSE & reasoning-model fallback (`reasoning_content` / `reasoning`) for OpenAI and `llama.cpp`, increased LLM completion HTTP timeouts to `300s` (configurable via `VIPER_AI_TIMEOUT_SECS`), and added `VIPER_AI_API_KEY`/`OPENAI_API_KEY` env auth for `llama.cpp`-compatible servers.
- **Built-In Desktop Documentation Viewer (`F1`):** Offline searchable Usage Guide accessible from the Topbar Book icon, `F1`, or Command Palette (`Ctrl+K`), featuring a collapsible Table of Contents sidebar, full-text search, styled tables/callouts, and one-click Copy on all code blocks.
- **CLI Documentation & Native Unix Man Page (`viper docs`, `viper man`, `man viper`):** Embedded the full `USAGE.md` directly inside `viper` with ANSI terminal rendering, automatic pager support, `--list`, `<topic>` filtering, `--search`, `--raw`, and `--man` roff generation — plus `/usr/share/man/man1/viper.1.gz` installed automatically by the `.deb` package.
- **Hybrid Startup Project & Session Picker (Burp + Caido Style):** Spacious 2-column Startup Project Picker with **Resume Last Project**, **Temporary Session** (auto-cleaned scratch DB), **New / Existing `.viper` file** (by name or custom path), **Recent & Saved Projects**, a **"Automatically reopen my last project on startup"** toggle, prominent Topbar Project Pill for instant hot-switching, and live `Settings > Project` management.

## v0.2.3
- **New Viper Launcher Icon & Startup Splash Screen:** Redesigned the Viper desktop emblem across Tauri window icons, multi-size Linux hicolor/pixmaps icons (`32×32`–`512×512`) with `StartupWMClass` & `postinst` icon cache refresh, sidebar logo, and a zero-flash dark startup splash screen.
- **Unified Single-Screen Viper AI (`Automation > Viper AI`):** Merged Live Agent (ACP/Stream-JSON), Autonomous AI Agent, and AI Brain Quick Tools into one workspace with a single provider picker (Live CLI Agents, Cloud BYOK APIs, Local Servers), collapsible Sessions sidebar, integrated `/analyze`, `/payloads`, `/plan`, `/triage`, and `/auto` composer drawers, structured inline result cards (with Copy & Send to Intruder), and unified provider/model/key pass-through into Autonomous missions.
- **Persistent Proxy Intercept Layout:** Kept the Intercept queue, Intercept On/Off toggle, Forward/Drop toolbar, and HTTP editor permanently mounted when no requests are held or after forwarding the last request, eliminating screen flashes and layout jumps.
- **Typography, UI Scaling & Full-Width Settings:** Bundled Plus Jakarta Sans & Source Serif 4 fonts with configurable UI scale (`85%–150%`), base font size, `Ctrl+=`/`Ctrl+-`/`Ctrl+0` shortcuts, live status-bar zoom control, and full-width Settings panels.
- **Cleaner Topbar & Domains Workspace:** Converted Command Palette (`Ctrl+K`) into a compact topbar icon alongside `Find`, and decluttered the Domains Asset Inventory with collapsible Engagement Packs & Add Asset drawers and a single filter/search bar.
- **Hardened Release (BLA + Native Anti-RE):** BLA `balanced` Counter-REA shielding on UI chunks and DOM Invader extension, BLA native Rust tarpits & enclave chaff, XOR-masked Linux anti-debug guard, fat LTO, stripped ELF sections, zero local path leaks, 30-day preview TTL, and Ed25519 GPG signing.

## v0.2.2
- **Dark-Mode Linux Dropdown Fix:** Fixed WebKit2GTK rendering native `<select>` dropdowns as white with unreadable text across all workspaces.
- **Persistent Live Agent & AI Brain History:** Added collapsible Saved Sessions sidebar (auto-saving up to 50 Live Agent chats across restarts with search, Markdown export, and `Resume Context`) plus persistent AI Brain run history (last 30 runs).
- **Improved AI/MCP Compatibility:** Expanded Claude Code Live Agent `auto_approve_tools` allowlist, normalized LF→CRLF raw HTTP in `viper_passive_scan`, and added forgiving serde defaults for `ReconItem` and `ReportConfig`.
- **Faster Workspace Switching:** Tuned BLA frontend protection to `balanced` intensity (`4.7×–7×` smaller compressed workspace chunks) for snappier first-click workspace loading.

## v0.2.1
- **Attack Planner & Command Execution Engine (`Workbench > Attack Planner`):** Added unified 6-category / 42-module Attack Catalog (AD, Network, Cloud, Post-Exploit, Social Engineering, Evasion) with local CLI tool detection, selective step-by-step execution, execution history, timeouts, and destructive-command safety guards.
- **49-Tool Autonomous AI Agent:** Expanded `AgentEngine` workers with 49 native Viper tools across web scanning, fuzzing, protocols, AD/Cloud/Network/Mobile/Frida, Nuclei, SAST, compliance, reporting, and guarded command execution.

## v0.2.0
- **Multi-Domain Security Suite:** Added Domains workspace with OWASP API Top 10 auditor, Mobile APK/IPA + Binary AXML + ADB/Frida analyzer, Binary/Firmware hardening analyzer (ELF/PE/Mach-O), Infrastructure scanner, and Database wire-protocol auditor.
- **Enterprise Web3 Protocol Suite:** Added 6-pillar protocol auditor, DeFi rug-pull & flash-loan detectors, live Halmos/Certora/Kontrol formal verification runner, and Module H resilience & STRIDE threat modeling with Local Sandbox Auto Sweep.
- **Offensive Exploitation Modules (Tier 1–3):** Added 12 offensive modules across Scanner & Workbench (Frida Bridge, Payload Generator, SQLi/XSS/SSTI Engines, JWT Attacks, Protocol Fuzzer, Deserialization, Cloud Scanner, Post-Exploitation, Active Directory, Network Attacks, Evasion Engine, Social Engineering).
- **Whitebox Security Review & Reporting:** Added 9-language SAST Engine, structured Audit Workflow, Finding Triage, Coverage Tracker, and HTML/Markdown/CSV Pentest Report Generator.
- **AI Brain, Platform Ops & MCP (`viper mcp`):** Added 34-tool JSON-RPC 2.0 MCP server, outbound MCP discovery for `AgentEngine`, multi-provider LLM failover pool, SHA-256 Evidence Vault, redacted alerts, and Live Agent Bridge.
- **Viper DOM Invader:** Added Manifest V3 browser extension for client-side DOM XSS, prototype pollution, `postMessage`, and CSP analysis.
- **UX & Security Hardening:** Added Topbar Scope popover, Project Switcher modal, `Ctrl+Shift+F` Global Search, History color highlights & inline notes, workspace lazy-loading, and hardened Linux release builds.
