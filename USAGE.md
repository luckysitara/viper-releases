# Viper Usage Guide

Complete reference for every feature in the Viper security testing platform. Covers both the desktop GUI and the CLI.

---

## Table of Contents

1. [Getting Started](#getting-started)
2. [Desktop App Overview](#desktop-app-overview)
3. [Dashboard](#1-dashboard)
4. [Proxy](#2-proxy)
5. [Workbench & Attack Planner](#3-workbench)
6. [Target](#4-target)
7. [Scanner, SAST & Finding Triage](#5-scanner)
8. [Protocols & DOM Invader](#6-protocols)
9. [Automation, AI Agent & Platform Ops](#7-automation)
10. [Reports & Report Generator](#8-reports)
11. [Settings](#9-settings)
12. [Domains & Web3 Protocol Security Suite](#10-domains--web3-protocol-security-suite)
13. [Attack Planner & Command Execution Engine](#11-attack-planner--command-execution-engine)
14. [Offensive Exploitation Modules (Tier 1–3)](#12-offensive-exploitation-modules-tier-13)
15. [Whitebox Security Review (SAST, Audit Workflow, Triage, Coverage & Reports)](#13-whitebox-security-review-sast-audit-workflow-triage-coverage--reports)
16. [Autonomous 49-Tool AI Agent, Platform Ops & MCP Server (`viper mcp`)](#14-autonomous-49-tool-ai-agent-platform-ops--mcp-server-viper-mcp)
17. [Viper DOM Invader Browser Extension](#15-viper-dom-invader-browser-extension)
18. [CLI Reference](#cli-reference)
19. [Keyboard Shortcuts](#keyboard-shortcuts)
20. [Workflows & Recipes](#workflows--recipes)

---

## Getting Started

### Install & Launch (Linux — Ubuntu 24.04+, Kali Linux, Parrot OS)

Download `viper_0.2.2_amd64.deb` from the [Releases](https://github.com/luckysitara/viper-releases/releases/latest) page:

```bash
sudo apt update
sudo apt install ./viper_0.2.2_amd64.deb
```

Launch the desktop app or CLI:
```bash
viper-app        # Desktop GUI (or launch from Applications menu)
viper --help     # CLI interface (21 commands)
viper mcp        # 34-tool JSON-RPC 2.0 MCP server (stdio)
```

> **VM Note (VirtualBox/VMware):** If WebKit2GTK renders blank inside a VM, run `WEBKIT_DISABLE_DMABUF_RENDERER=1 viper-app`.

### First-Time Setup

1. **Start the proxy** — Click the **Start** button in the top bar. The proxy launches on `127.0.0.1:8090` by default.
2. **Install the CA certificate** — Required for HTTPS interception. Run `viper ca` in the CLI to find the certificate path, then install it in your browser or OS trust store (see [CA Certificate Setup](#ca-certificate-setup)).
3. **Configure your browser** — Set your browser's HTTP/S proxy to `127.0.0.1:8090`. Or click the **Browser** button in the top bar to launch Viper's built-in browser with the proxy pre-configured.
4. **Set scope** — Go to **Settings > Scope** or **Target > Scope** and add include patterns (e.g., `*.example.com`) to limit traffic capture to your target.
5. **Browse your target** — Traffic appears in **Proxy > History**.

### CA Certificate Setup

Viper generates a CA certificate on first run to intercept HTTPS traffic.

```bash
# Find the certificate
viper ca

# Export to a file
viper ca --out ./viper-ca.pem
```

**Install in your browser:**
- **Firefox:** Settings > Privacy & Security > Certificates > View Certificates > Import
- **Chrome/Edge:** Settings > Privacy and Security > Security > Manage Certificates > Authorities > Import
- **Linux system-wide:**
  ```bash
  sudo cp viper-ca.pem /usr/local/share/ca-certificates/viper-ca.crt
  sudo update-ca-certificates
  ```
- **macOS:**
  ```bash
  sudo security add-trusted-cert -d -r trustRoot -k /Library/Keychains/System.keychain viper-ca.pem
  ```

---

## Desktop App Overview

The Viper GUI is organized into **10 workspaces** and **91 tool tabs**, accessible from the left workspace rail, `Ctrl+1` through `Ctrl+9`, or the Command Palette (`Ctrl+K`).

### Top Bar

| Element | Description |
|---------|-------------|
| **Start / Stop** | Toggle the proxy on/off. Shows the listen address and a green pulse dot when active. |
| **Intercept ON / OFF** | Toggle request interception. Live badge shows the number of held requests in the clickable Intercept Queue. |
| **Scope Popover** | Click to view, add, or toggle include/exclude scope rules live without leaving your current workspace. |
| **Global Search** | Search across captured HTTP traffic, findings, and assets (`Ctrl+Shift+F`). |
| **Command Palette** | Fuzzy search across all workspaces, tabs, and quick actions (`Ctrl+K`). |
| **Browser** | Launch Viper's pre-configured Chromium browser with proxy & CA settings wired automatically. |

### Status Bar

Displays: clickable **Project Switcher** modal (create/open/switch `.viper` projects), proxy status (green/red dot + address), live Jobs Drawer counter, captured flow count, dev-preview countdown badge (when enabled), theme toggle (dark/light), and version.

### Command Palette & Global Search

- Press **`Ctrl+K`** (or `Cmd+K` on macOS) for fuzzy search across all **10 workspaces** (Dashboard, Proxy, Target, Scanner, Workbench, Protocols, Domains, Automation, Reports, Settings), **91 tool tabs**, and quick actions.
- Press **`Ctrl+Shift+F`** for **Global Search** across all captured requests/responses, findings, and multi-domain assets.
- In **Proxy > History**, right-click any row to set **color highlights** or attach **inline notes**.

Navigate with arrow keys, press Enter to select, Esc to close. Each result shows a kind badge (Workspace, Tab, or Action).

---

## 1. Dashboard

The landing page. Provides a high-level overview of your testing session.

### Overview Tab

- **KPI Cards**: Total Findings, Unique Hosts, Critical/High count, Requests Captured.
- **Severity Chart**: Bar chart breaking down findings by severity level.
- **Quick Actions**: One-click buttons for New Scan, Open Browser, Compliance Check, View Issues.
- **Recent Findings**: Table showing the 10 most recent findings (severity, name, URL, plugin).

### Executive Risk Tab

A visual risk gauge (0-100 score) computed from your findings:
- Critical findings: 25 points each
- High findings: 10 points each
- Medium findings: 3 points each

### Compliance Posture Tab

Progress bars showing coverage against compliance frameworks:
- OWASP Top 10
- PCI DSS 4.0
- HIPAA
- SOC 2
- OWASP ASVS

### Activity Tab

Timeline of recent testing activity and events.

---

## 2. Proxy

The core of Viper. Captures, inspects, and modifies HTTP/S traffic flowing through the proxy.

### History Tab

Your traffic log. Every request that passes through the proxy appears here.

**How to use:**
1. Start the proxy and browse your target.
2. Requests appear in a virtualized data grid with columns: #, Method, Host, URL, Status, Size, Time.
3. Use the **filter bar** to narrow results by host, path, status code, or method.
4. **Click a row** to open the split-pane inspector.
5. **Right-click a row** for the context menu: Send to Repeater, Intruder, Comparer, Decoder, or Scan.

**Inspector Tabs** (bottom pane when a row is selected):
| Tab | Description |
|-----|-------------|
| **Request** | Raw HTTP request |
| **Response** | Raw HTTP response |
| **Pretty** | Formatted/syntax-highlighted view |
| **JSON** | Collapsible JSON tree viewer (auto-expanded to depth 3) |
| **Hex** | Hex dump of the response body |
| **Render** | Rendered HTML preview |
| **Analysis** | Security analysis panel (see below) |

**Analysis Panel** provides automated checks on each response:
- **Security Headers**: Table showing header name, value, and pass/fail status (e.g., X-Frame-Options, HSTS, CSP).
- **Cookie Analysis**: For each cookie — name, domain, Secure flag, HttpOnly flag, SameSite attribute.
- **CSP Evaluation**: Parses Content-Security-Policy and flags unsafe directives (unsafe-inline, unsafe-eval, wildcards).
- **Technology Fingerprint**: Detected technologies and frameworks (badges).
- **Leaked Secrets**: Pattern-matched potential secrets with type, match string, and line number.

### Intercept Tab

Hold requests before they reach the server. Edit them in real time.

**How to use:**
1. Toggle **Intercept ON** in the top bar.
2. Browse your target — requests are held in the intercept queue.
3. The queue shows: #, Type (REQ/RESP), Method, Host, URL, Size.
4. Select a held request to edit it in the **HTTP Editor** (full CodeMirror editor with syntax highlighting).
5. Click **Forward** (`Ctrl+Enter`) to send the request onward, or **Drop** to discard it.

**Buttons:**
| Button | Action |
|--------|--------|
| **Forward** | Send the current request to the server (with your edits) |
| **Drop** | Discard the current request |
| **Revert** | Undo your edits to the original request |
| **Forward All** | Release all held requests at once |
| **Drop All** | Discard all held requests |

You can also send held requests to Repeater, Intruder, or Comparer from the intercept view.

### WebSockets Tab

Captures WebSocket connections and messages in real time.

- **Stats bar** at top: Total connections, total messages, sent count, received count.
- **Message table**: Direction (up arrow = sent, down arrow = received), Type (Text, Binary, Close, Ping, Pong), Length, Payload.
- Click a row to expand and see the full payload.

### Match & Replace Tab

Automatically modify requests and responses as they pass through the proxy.

**How to use:**
1. Click **Add Rule**.
2. Select the **Type**: Request Header, Request Body, Response Header, Response Body, or URL.
3. Enter a **regex pattern** to match.
4. Enter the **replacement string**.
5. The rule appears in the list with a toggle to enable/disable it.

**Example rules:**
- Replace `User-Agent` header: Type = Request Header, Pattern = `User-Agent: .*`, Replacement = `User-Agent: CustomBot/1.0`
- Remove CSP header: Type = Response Header, Pattern = `Content-Security-Policy: .*`, Replacement = (empty)
- Inject a parameter: Type = Request Body, Pattern = `$`, Replacement = `&admin=true`

### Logger Tab

Filterable log of all requests across all tools (not just the proxy).

- **Tool filter dropdown**: Filter by which tool generated the request (Proxy, Repeater, Intruder, Scanner, etc.) with counts per tool.
- **Search bar**: Free-text search across URLs.
- **Export CSV**: Download the full log as CSV.
- **Table columns**: Tool, Method, URL, Status, Time.

---

## 3. Workbench

Hands-on request manipulation tools.

### Repeater

Send individual HTTP requests and inspect responses. The primary tool for manual testing.

**How to use:**
1. Enter a **Target URL** (e.g., `https://example.com`).
2. Edit the **raw HTTP request** in the CodeMirror editor (full syntax highlighting for HTTP methods, headers, and body).
3. Click **Send**.
4. View the response in the read-only editor on the right, with status code badge and response time.

**Features:**
- **Multiple tabs**: Click **+** to add new request tabs. Each tab is independent with its own request/response.
- **History navigation**: Use the back/forward arrows to step through previous request/response pairs within a tab.
- **Send To integration**: Right-click a request in Proxy > History and select "Send to Repeater" to pre-populate a tab.

### Intruder

Automated request fuzzing. Insert payloads at marked positions in a request template.

**How to use:**
1. Select an **Attack Type**:
   - **Sniper**: One payload list, one position at a time. Each payload is inserted into each position separately.
   - **Battering Ram**: One payload list, all positions at once. The same payload goes into every position simultaneously.
   - **Pitchfork**: Multiple payload lists, one per position. Payloads are used in parallel (first from each list, then second from each, etc.).
   - **Cluster Bomb**: Multiple payload lists, all combinations. Every payload in list 1 is paired with every payload in list 2 (Cartesian product).

2. Enter the **Target URL**.
3. Edit the **Request Template** in the HTTP editor. Mark insertion points with `§` markers (e.g., `username=§admin§&password=§test§`).
   - Click **Auto §** to automatically detect and mark insertion points.
4. Enter **Payloads** in the textarea (one per line).
5. Click **Start Attack**.

**Results:**
- Real-time streaming results in a data grid: #, Payload, Status Code, Response Length, Time, Error.
- Progress bar shows completed/total requests.
- **Export CSV** to save results.
- **Clear** to reset results.

### Decoder

Chain encoding and decoding operations. Useful for decoding multi-layered encoded payloads.

**How to use:**
1. Paste your input in the **Input** textarea.
2. Select a transform operation from the dropdown:
   - **Encode**: URL, Base64, HTML, Hex
   - **Decode**: URL, Base64, HTML, Hex
   - **Hash**: MD5, SHA1, SHA256, SHA512
3. Click **+** to add more transform steps (they chain sequentially).
4. The **Final Output** updates automatically (250ms debounce).

**Smart Decode**: Click this button to auto-detect the encoding and decode it. Tries Base64 first, then URL encoding.

### Comparer

Side-by-side comparison of two HTTP requests/responses.

**How to use:**
1. Load two requests (from Proxy "Send to Comparer" or manual entry) into Request 1 and Request 2 panels.
2. Click **Compare**.
3. Toggle between **Side-by-side** and **Unified** diff views.

**Diff output includes:**
- **Response Header Diff**: Table showing ADD, DEL, MOD badges for each header difference.
- **Response Body Diff**: Line-by-line diff with character-level highlighting of changes.
- **Timing Comparison**: Visual bar chart comparing response times.
- **Swap**: Switch Request 1 and Request 2.

### Sequencer

Analyze the randomness quality of session tokens, CSRF tokens, or other generated values.

**How to use:**

*Manual Samples:*
1. Paste a token into the input field and click **Add**. Repeat to collect multiple samples.
2. Click **Analyze Randomness** for statistical analysis or **FIPS Test** for FIPS 140-2 compliance testing.

*Extract from Responses:*
1. Paste multiple HTTP responses separated by `---`.
2. Enter a **regex extraction pattern** to pull tokens from the responses.
3. Click **Extract**, then analyze.

### Turbo Intruder

High-speed bulk request sender. Designed for race condition testing and high-volume fuzzing.

**How to use:**
1. Select the HTTP **Method** (GET, POST, PUT, DELETE, PATCH).
2. Enter the **URL**.
3. Edit **Headers** and **Body** (use `%s` as the insertion point marker).
4. Set the **Request count**.
5. Click **Race Payloads** to auto-generate race condition payloads, or directly click **Send**.

**Results:**
- Analysis panel (JSON) with timing statistics.
- Results table: #, Status, Length, Time per request.

### Hex Editor

View and edit binary data in hex format.

**How to use:**
1. Paste a hex string or raw text into the input area.
2. Click **Load Hex** (for hex input) or **Load as Text** (for raw text).
3. View the classic hex dump: 8-digit offset | 16 hex bytes | ASCII representation.
4. **Search**: Enter a hex or ASCII pattern and click **Find**. Matches are highlighted.
5. **Patch**: Enter an offset and replacement bytes, then click **Patch** to modify bytes at that position.

---

## 4. Target

Understand and scope your testing target.

### Site Map

Visual representation of the target's URL structure.

- Hosts are listed with request counts and technology badges.
- Expand a host to see its path tree structure.
- **Filter**: Search for specific paths or hosts.
- **In Scope toggle**: Show only hosts matching your scope rules.
- **Refresh**: Re-fetch the site map from the backend.

### Scope

Define which hosts and paths are in-scope for testing.

**How to use:**
1. Enter **Include patterns** (one per line). Supports wildcards: `*.example.com`, `https://api.example.com/*`.
2. Enter **Exclude patterns** for paths or hosts to skip: `*.google.com`, `*/logout*`.
3. Click **Apply Scope**.
4. Active rules appear below with the total count.

Scope affects the entire application — History filtering, scanning targets, and traffic logging all respect scope rules.

### Browser Performance

Audit front-end performance and security of web pages.

**How to use:**
1. Enter a **URL** and click **Run Audit**.
2. View results:

| Section | What It Shows |
|---------|---------------|
| **Core Web Vitals** | 5 metrics with letter grades A-F: TTFB, FCP, LCP, CLS, INP |
| **Resource Waterfall** | Table of loaded resources: name, type badge, size, timing bar |
| **Cookie Security Audit** | Per-cookie flags: name, domain, Secure, HttpOnly, SameSite |
| **Visual Diff** | Capture Before/After screenshots and compare for visual regressions |

### Content Discovery

Discover hidden files, directories, and endpoints on your target.

**How to use:**
1. Enter the **Base URL** (e.g., `https://example.com`).
2. Optionally add **extensions** (comma-separated, e.g., `php,html,js,bak`).
3. Optionally paste a **custom wordlist** (one path per line).
4. Click **Start**.
5. Results stream in real time: URL, Status Code (color-coded), Response Length.
6. Use the filter bar to search results.
7. Click **Export CSV** to save results.

### Authenticated Crawler

Crawl a web application while maintaining an authenticated session.

**How to use:**
1. Enter the **Login URL** (the page with the login form).
2. Enter **Username** and **Password**.
3. Set the **Target scope** (glob pattern for URLs to crawl).
4. Set **Max pages** to limit crawl depth.
5. Click **Start Authenticated Crawl**.

The crawler uses Chrome DevTools Protocol (CDP) to automate a real browser, fill in login forms, maintain cookies, and discover pages behind authentication.

---

## 5. Scanner

Automated vulnerability detection.

### Issues Tab

The main findings view. Lists all vulnerabilities discovered by passive and active scanners.

**Columns**: Severity (badge), Type, URL, Parameter, Confidence, CWE.

**Filters:**
- Text search (by type, URL, parameter, CWE)
- Severity dropdown (Critical, High, Medium, Low, Info)
- Confidence dropdown (Certain, Firm, Tentative)

**Click a row** to expand and see: detail description, remediation guidance, evidence, and payload.

### Orchestrator

Full scan pipeline with scheduling and checkpointing.

**How to use:**
1. Enter **Target URLs** (one per line, supports wildcards).
2. Select a **Scan Profile**: Quick, Normal, Thorough, or Audit.
3. Set **Speed**: Slow, Normal, Fast, or Turbo.
4. Configure **Authentication** (optional): Username, Password, Login URL, Bearer Token, Custom Headers.
5. Set **Policy toggles**: Stop on Critical, Passive Only, All Checks.
6. Choose a **Schedule**: One-off, Daily, Weekly, or Monthly.
7. Click **Start Scan**.

**During a scan:**
- View real-time progress: phase, progress bar, elapsed time, ETA, URLs crawled, requests sent, findings, errors.
- **Pause/Resume/Cancel** the scan at any time.
- **Save Checkpoint**: Save scan state to resume later.
- **Resume from Checkpoint**: Continue a previously saved scan.

### Active Scan

Targeted active scanning of a single URL or captured request.

**How to use:**
1. Select mode: **Scan URL** or **Scan Flow ID** (a captured request from History).
2. Enter the target.
3. Click **Scan**.
4. Results stream in real time via event listeners — each finding appears as it's discovered with severity, type, URL, and detail.

### Passive Scan

Automatically analyze proxy traffic for vulnerabilities without sending additional requests.

**How to use:**
1. Click **Enable** to start passive scanning.
2. All traffic flowing through the proxy is analyzed automatically.
3. Findings appear in the table: Severity, Name, URL, Plugin.
4. Use the filter to search findings.
5. Click **Disable** to stop.

### OOB / Collaborator

Out-of-band interaction server for detecting blind vulnerabilities (blind SSRF, blind XSS, blind SQLi, etc.).

**How to use:**
1. Configure the **Domain**, **HTTP Port**, and **DNS Port**.
2. Click **Start Server**.
3. Generate tokens:
   - Enter a **label** for the token.
   - Click **Token** for a single payload or **All Payloads** for a full set.
   - **Copy** the token to clipboard.
4. Use the generated payload in your test requests.
5. Click **Poll** to check for interactions.
6. Click **Correlate** to match interactions with the original requests.
7. Interactions appear in the log: Type (HTTP, DNS, SMTP), Detail, Timestamp.

### Nuclei Runner

Run Nuclei vulnerability scanner templates against targets.

**How to use:**
1. The status indicator shows whether Nuclei is installed on your system.
2. Enter the **Target URL**.
3. Filter templates by **severity** (dropdown) and **tags** (clickable chips).
4. Browse available templates by severity level.
5. Click **Run Nuclei Scan**.
6. Results appear as JSON in the right pane.

### Scan Coverage

Understand how thoroughly your target has been tested.

- **Stats grid**: Endpoints discovered, Parameters found, Check Categories run, Coverage percentage.
- **Coverage Report**: Detailed JSON breakdown.
- **Coverage Graph**: Visual representation of tested vs. untested areas.
- Click **Refresh** to update.

---

## 6. Protocols

Specialized editors and scanners for specific protocols and attack vectors.

### JWT Editor

Decode, analyze, and attack JSON Web Tokens.

**How to use:**
1. Paste a JWT into the **Token** input (left pane).
2. Click **Decode** to split it into Header, Payload, and Signature.
3. Edit the Header JSON or Payload JSON as needed.
4. Click **Re-encode** to build a new token from the edited parts.
5. Click **Copy** to copy the output.

**Attack buttons:**
| Attack | Description |
|--------|-------------|
| **alg:none** | Set the algorithm to "none" and strip the signature. Tests if the server accepts unsigned tokens. |
| **Empty Sig** | Keep the algorithm but set an empty signature. Tests signature validation bypass. |
| **JWK Inject** | Inject a JWK (JSON Web Key) into the token header. Tests JWK self-signed trust. |
| **KID Inject** | Inject a Key ID pointing to a known file (default: `../../dev/null`). Tests path traversal in key lookup. |

**Analysis panel** shows: Algorithm, Issuer, Subject, Expiry (with expired flag), and security warnings.

### GraphQL Editor

Build and execute GraphQL queries with schema introspection.

**How to use:**
1. Enter the **Endpoint URL** (e.g., `https://api.example.com/graphql`).
2. Write your **Query** in the CodeMirror editor.
3. Add **Variables** (JSON) if needed.
4. Click **Introspect** to fetch the schema (SDL format appears in the right pane).
5. Click **Execute** to send the query and view the JSON response.

### HTTP/2 Editor

Parse and convert between HTTP/1.1 and HTTP/2 formats.

**How to use:**
1. Paste HTTP/2 pseudo-headers in the left pane or HTTP/1.1 request in the right pane.
2. Click **Parse** to extract pseudo-headers (`:method`, `:scheme`, `:authority`, `:path`), headers, and stream ID.
3. Click **H2 to H1** to convert HTTP/2 to HTTP/1.1 format.
4. Click **H1 to H2** to convert HTTP/1.1 to HTTP/2 format.

### gRPC Inspector

Decode raw gRPC frame data.

**How to use:**
1. Paste raw **hex data** from a gRPC connection into the input area.
2. Click **Decode Frames** (or **Load Sample** for a demo).
3. View decoded frames in the right pane: each frame shows compressed flag, length, and payload (hex + ASCII).
4. Click individual frames to inspect their payload.

### Param Miner

Discover hidden or undocumented parameters on a target.

**How to use:**
1. Enter the **Target URL**.
2. Select what to mine: **Query Params**, **Headers**, or **Cookies**.
3. Optionally paste a **custom wordlist** (one parameter name per line).
4. Click **Start**.

**Results table** shows each parameter with:
- **Name**: The discovered parameter.
- **Type**: Query, Header, or Cookie.
- **Status**: Found (green), Interesting (yellow), Not Found (gray).
- **Status Diff**: Difference in HTTP status code when the parameter is added.
- **Length Diff**: Difference in response length.

### Autorize

Test authorization controls by replaying requests with modified or removed authentication.

**How to use:**
1. Under **Session Configuration**:
   - Enter **Auth Headers to strip** (e.g., `Authorization`, `Cookie`).
   - Enter **Low-Privilege replacement headers** (e.g., headers from a low-privilege account).
2. Click **Run Autorize**.
3. Viper replays each captured request three ways: with original auth, with no auth, and with low-privilege auth.

**Results table:**
| Column | Description |
|--------|-------------|
| **URL** | The tested endpoint |
| **Original** | Status code with original auth |
| **No Auth** | Status code with auth headers stripped |
| **Low Priv** | Status code with low-privilege headers |
| **Result** | Verdict: Enforced (green), Bypassed (red), or Partial (yellow) |

**Filter buttons**: All, Bypassed, Partial, Enforced (with counts).

### HTTP Smuggling

Test for HTTP request smuggling vulnerabilities.

**How to use:**
1. Select a **captured request** from the dropdown.
2. Click **Run Smuggling Check**.
3. Results show 5 techniques tested:
   - **CL.TE**: Content-Length vs. Transfer-Encoding
   - **TE.CL**: Transfer-Encoding vs. Content-Length
   - **TE.TE**: Transfer-Encoding obfuscation
   - **H2.CL**: HTTP/2 to HTTP/1.1 Content-Length
   - **H2.TE**: HTTP/2 to HTTP/1.1 Transfer-Encoding

Each technique shows: VULNERABLE or Safe, detail explanation, and evidence. A **Cache Attacks** section checks for cache poisoning and cache deception.

### CORS Scanner

Probe for Cross-Origin Resource Sharing misconfigurations.

**How to use:**
1. Enter the **Target URL**.
2. Click **Scan** to run all checks, or **Probes** to generate the probe list without executing.

**Checks performed:**
| Check | What It Tests |
|-------|---------------|
| Reflected Origin | Does the server reflect any Origin header in ACAO? |
| Null Origin | Does the server accept `Origin: null`? |
| Wildcard + Credentials | Does the server return `*` with `Access-Control-Allow-Credentials: true`? |
| Subdomain Wildcard | Does the server trust all subdomains? |
| Prefix Attack | Does the server match Origin prefixes (e.g., `evil-example.com`)? |
| HTTP Origin | Does the server trust HTTP origins for HTTPS resources? |

Each result shows: origin sent, ACAO received, and severity badge.

### DOM Invader

Analyze client-side JavaScript for DOM XSS vulnerabilities.

**Four sub-tabs:**

**Source/Sink Analysis:**
1. Paste HTML or JavaScript source code.
2. Click **Analyze**.
3. Results show source-to-sink data flows that could lead to DOM XSS, with severity ratings.

**CSP Analysis:**
1. Paste a Content-Security-Policy header value.
2. Click **Analyze**.
3. Results flag weaknesses: unsafe-inline, unsafe-eval, missing directives.

**Gadget Detection:**
1. Paste HTML source code.
2. Click **Detect**.
3. Finds exploitable library gadgets (jQuery, Angular, etc.) that could be leveraged for XSS.

**Injection Script:**
- Click **Generate** to produce a hookable monitoring script you can inject into a page to track DOM XSS vectors in real time.

---

## 7. Automation

Automated testing workflows, unified AI copilot, and integrations.

### Viper AI (Unified Live Chat, Autonomous Agent & Security Tools)

All AI capabilities live in one unified single-screen workspace under **Automation > Viper AI** — combining streaming local CLI agents, Cloud BYOK APIs, local LLM servers, structured security tools, and autonomous multi-round pentest missions in one thread with persistent saved sessions.

**Unified Provider Selector (top toolbar):**
- **Live Agents (Streaming + MCP):** Antigravity (`agy`), Claude Code (`claude`), Gemini CLI (`gemini`), OpenAI Codex CLI (`codex`), and Ollama CLI (`ollama`). Click **Connect** (or just send a message to auto-connect) to stream live reasoning traces, tool-call cards, HITL permission prompts, and bidirectional access to Viper's 34 MCP security tools.
- **Cloud APIs (BYOK):** OpenAI / Compatible, Anthropic Claude, Google Vertex AI, and Google Gemini API. Open the **Options** (`Sliders`) toggle in the toolbar to configure Endpoint, API Key (kept in memory only), and click **Test**.
- **Local Servers:** Ollama HTTP (`http://127.0.0.1:11434`) and llama.cpp Server (`http://127.0.0.1:8089`).

**Integrated Composer Actions & Slash Commands:**
Click an action chip above the prompt box (or type the slash command) to open its inline drawer and render structured results directly in your conversation thread:

| Action / Slash Command | Purpose |
|------------------------|---------|
| **Analyze** (`/analyze`) | Structured vulnerability analysis (severity, CWE, CVSS, root cause, PoC steps, remediation) from a Proxy flow or raw HTTP exchange |
| **Payloads** (`/payloads`) | Generate targeted payloads for 11 vulnerability classes with one-click **Copy** and **Send to Intruder** |
| **Attack Plan** (`/plan`) | Import discovered endpoints from Proxy History and generate a prioritized testing plan |
| **Triage** (`/triage`) | Import Scanner findings JSON to deduplicate, prioritize, and assess exploitability |
| **Autonomous** (`/auto`) | Launch a multi-round Planner/Worker autonomous mission (Goal, Target URL, Max Rounds, Workers, Constraints) using your selected UI provider, with live **Run / Pause / Resume**, Activity log, and inline **Steer** chat |

**Saved Sessions Sidebar:**
- Auto-saves up to 50 conversations locally across restarts with instant search filtering, Markdown export, and **Resume Context**.
- Click the sidebar icon in the top-right corner of the **Sessions** header to collapse or expand the sidebar at any time.

### BCheck Scripts

Custom vulnerability check scripts.

**How to use:**
1. Enter a **Target URL**.
2. Browse the **Built-in scripts** list on the left — click one to load it into the editor.
3. View or edit the script in the **CodeMirror editor** (center).
4. Click **Validate** to check syntax.
5. Click **Run** to execute the script against the target.
6. Results appear on the right: script name, severity badge, detail, URL.
7. Click **Run All Builtins** to execute all built-in scripts at once.

### Bambdas

Expression-based traffic filtering for the proxy.

**How to use:**
1. Write a filter expression in the CodeMirror editor (e.g., `response.status >= 400`).
2. Click **Validate** to check syntax.
3. Click **Test** to see which flows match.

**Example expressions:**
| Expression | What It Filters |
|-----------|-----------------|
| `response.status >= 400` | Error responses |
| `request.method == "POST"` | POST requests only |
| `response.body.length > 10000` | Large response bodies |
| `response.headers["Set-Cookie"]` | Responses that set cookies |

Click the **Examples** list at the bottom for pre-built filters.

### Session Macros

Automate login sequences and session handling.

**How to use:**
1. Enter the **Login URL**.
2. Enter **Username** and **Password**.
3. Expand **Field Configuration** to set custom field names (e.g., `email` instead of `username`).
4. Click **Build Login Macro** to create the macro.
5. The macro appears in the list with a status badge (Ready, Running, Success, Failed).
6. Click **Play** to replay the macro.
7. Click **Add Session Rule** to create rules for when the macro should run (e.g., when a 401 is received).
8. View **Last Replay Result** in JSON format.

### Strike Fuzzer

Category-based vulnerability fuzzing.

**How to use:**
1. Enter a **Target URL** with the `FUZZ` marker where payloads should be inserted (e.g., `https://example.com/page?q=FUZZ`).
2. Select a **Category**: XSS, SQLi, Path Traversal, Command Injection, SSTI, XXE, or LDAP.
3. Optionally add **Custom Payloads** (one per line).
4. Click **Fuzz**.

**Results table**: Payload, Status Code, Response Length, Result (HIT badge for interesting responses).

### CI/CD Integration

Generate pipeline configurations for automated security scanning in your CI/CD system.

**How to use:**
1. Select your **CI system**: GitHub Actions, GitLab CI, Jenkins, Azure DevOps, or CircleCI.
2. Enter the **Target URL**.
3. Select a **Preset**: Quick, Standard, Thorough, or Passive Only.
4. Click **Generate**.
5. The generated YAML/config appears in the output panel.
6. Click **Copy** to copy to clipboard and paste into your CI configuration file.

### Extensions

Browse and manage community extensions.

**How to use:**
1. **Search** for extensions by name.
2. Filter by **category** chips: Auth, Crypto, API, Scanner.
3. Each extension card shows: name, version, category badge, description, author.
4. Click **Install** to add an extension, or toggle the **Enable/Disable** switch for installed extensions.

### API Import

Import API specifications to generate requests automatically.

**Supported formats:** OpenAPI 3.x, Swagger 2.0, Postman, HAR, WSDL.

**How to use:**
1. Select the **format tab**.
2. Paste the specification content.
3. Click **Import**.
4. Results show: spec title, version, base URL, and endpoint count.
5. Each endpoint appears with: method badge (color-coded), path, and summary.
6. Click **Send to Repeater** on any endpoint to open it for testing.

### IP Scanner

Network-level reconnaissance with port scanning.

**How to use:**
1. Enter a **CIDR range** (e.g., `192.168.1.0/24`) or single IP.
2. Enter **Ports** to scan (comma-separated, e.g., `80,443,8080,8443`).
3. Click **Scan** (or **Stop** to cancel).
4. Progress bar shows scan completion.
5. Summary: host count, open ports found, total probes.
6. Results table: IP, Hostname, Port, Service, Status (open/closed/filtered), Banner.

---

## 8. Reports

Generate reports and manage findings.

### Report Studio

Generate professional security assessment reports.

**Report types:**
- Executive Dashboard
- Interactive Findings
- Pentest Report
- Compliance Audit
- Bug Bounty

**Branding options:**
- Company name
- Primary and secondary color pickers
- Logo upload (drag and drop)

**Preview**: Shows severity summary and sample findings before export.

**Export formats:** HTML, PDF (via HTML), Nessus XML, SARIF, JUnit XML, CSV, Markdown.

### Compliance

Map findings against compliance frameworks.

**Frameworks:** OWASP Top 10, PCI DSS 4.0, HIPAA, SOC 2, Custom.

- **Coverage bar** with pass rate percentage.
- **Gap analysis table**: Requirement ID, Description, Status (Passed, Failed, Not Tested).
- **Business Risk Calculator**: Select Asset Criticality, Data Classification, and Exposure Level to compute a risk score.

### Remediation

Prioritized remediation guidance grouped by CWE.

Each entry shows:
- CWE ID and name
- Priority score
- Estimated effort
- Affected URL count

Expand an entry to see **fix code examples** in multiple languages: Java, Python, Node.js, C#, Go, Rust.

### Audit Trail

Complete log of all actions taken during the testing session.

- **Filter** by action type and date range.
- **Table**: Timestamp, Actor, Action (color-coded badges), Details.
- **Export** to CSV.

### Notes

Markdown notes for documenting your testing process.

**How to use:**
1. Click **Add** to create a new note.
2. Enter a **Title**.
3. Select a **Category**: General, Recon, Findings, or Methodology.
4. Write content in **Markdown** format.
5. Click **Save**.
6. Use **Search** to find notes.
7. Click **Export** to save as Markdown files.

### Organizer

Track and manage individual vulnerability findings.

**How to use:**
1. Click **Add** to create an item with: Title, Vulnerability Type, Severity, URL.
2. Items appear in a table with severity badges.
3. Set the **Status** for each item via dropdown: New, Confirmed, False Positive, Remediated, Accepted Risk.

### PoC Generator

Generate proof-of-concept exploit code for CSRF and Clickjacking vulnerabilities.

**CSRF PoC:**
1. Enter the **Target URL**.
2. Select the **Method** (POST or GET).
3. Enter **Parameters** (name=value, one per line).
4. Click **Generate PoC**.
5. Copy or download the generated HTML form.

**Clickjacking PoC:**
1. Enter the **Target URL**.
2. Set **iframe opacity** (0 = invisible, 1 = fully visible).
3. Click **Generate PoC**.
4. Copy or download the generated HTML page with the iframe overlay.

### CVSS Calculator

Calculate CVSS v3.1 scores for vulnerability severity assessment.

**Quick buttons**: Click Critical, High, Medium, Low, or Info for instant severity lookup.

**Vector Builder** — click options for each of the 8 metrics:
| Metric | Options |
|--------|---------|
| Attack Vector | Network, Adjacent, Local, Physical |
| Attack Complexity | Low, High |
| Privileges Required | None, Low, High |
| User Interaction | None, Required |
| Scope | Unchanged, Changed |
| Confidentiality | None, Low, High |
| Integrity | None, Low, High |
| Availability | None, Low, High |

The **vector string** (e.g., `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H`) and **base score** update live as you click options.

### Issue KB

Knowledge base for tracking issues across your project.

**How to use:**
1. Click **Add** to create an issue: Title, Severity, URL, Description.
2. Issues appear in the left panel list with severity badges and status.
3. Click an issue to view/edit its details in the right panel.
4. Set **Status**: Open, Confirmed, Remediated, Accepted, False Positive.
5. Add **Notes** to document investigation steps.
6. Set **Remediation** guidance.
7. Stats at the top show total and open issue counts.

---

## 9. Settings

Configure Viper's behavior.

### General

| Setting | Description |
|---------|-------------|
| Theme | Dark or Light mode |
| Font Size | 11px to 14px |
| Default Listen Address | Proxy address (default: `127.0.0.1:8090`) |
| Show Request Timing | Display response times in History |
| Show Method Colors | Color-code HTTP methods |

### Proxy & TLS

| Setting | Description |
|---------|-------------|
| Listen Address | Proxy bind address and port |
| CA Certificate Path | Location of the generated CA cert (with copy button) |
| TLS Passthrough Hosts | Hostnames to pass through without interception (one per line) |
| Upstream Proxy URL | Chain to another proxy (e.g., corporate proxy) |

### Scope

Same as Target > Scope: Include and Exclude patterns with Apply button.

### Credentials

- **Cookie Jar**: Table of captured cookies (name, domain, value, secure flag). Refresh and Clear All buttons.
- **API Keys**: Store API keys for tools that need them. Add API Key button.

### Resource Pools

| Setting | Description |
|---------|-------------|
| Max Concurrent Connections | Limit simultaneous requests |
| Rate Limit | Requests per second |
| Connection Timeout | Seconds before timeout |
| Auto-Throttle | Automatically slow down when errors increase |
| Retry on Failure | Automatically retry failed requests |

### Project

| Action | Description |
|--------|-------------|
| Current Project Path | Shows the active project directory |
| Database Name | SQLite database file name |
| New Project | Create a new project |
| Open Project | Open an existing project |
| Export Data | Export project data |
| Import HAR | Import HTTP Archive files |

---

## 10. Domains & Web3 Protocol Security Suite

The **Domains** workspace unifies security testing beyond classic web apps across **8 tabs**:

### Assets (`Domains > Assets`)
- Unified cross-domain asset inventory across Web, API, Mobile, Binary/Firmware, Servers/Infra, Databases, and Web3/Smart Contracts.
- Track asset counts, filter findings by domain, and trigger **Cross-Domain AI Deep-Dive** handoffs directly into AI Brain / AI Agent.

### API Audit (`Domains > API Audit`)
- **OWASP API Top 10 Auditor:** Import OpenAPI/Swagger specifications for static schema analysis (BOLA/BFLA, mass assignment, auth gaps, rate limiting) and run live endpoint probes.

### Mobile Security (`Domains > Mobile`)
- **APK/IPA Static Analysis:** Pure-Rust Binary AXML manifest decoder (no `apktool` required), debuggable/backup flags, debug & weak SHA-1 certificate detection, certificate pinning checks, insecure WebView & deeplink/intent-filter analysis, weak cryptography, clipboard exposure, and license URL filtering.
- **Deep Code & Bundle Inspection:** DEX class & string extraction, Smali analysis, React Native/Cordova JS bundle auditing, and native `.so` library inspection.
- **Live Instrumentation (ADB / Frida):** Built-in ADB environment checker and ready-to-use Frida hook scripts (SSL pinning bypass, iOS Keychain dumper, clipboard monitor, WebView bridge tracer, iOS URL scheme tracer).

### Servers & Infra (`Domains > Servers & Infra`)
- High-speed TCP port scanning, service banner grabbing, TLS/protocol hygiene checks, and exposure inventory.

### Databases (`Domains > Databases`)
- Wire-protocol security auditing for PostgreSQL, MySQL/MariaDB, MongoDB, Redis, MSSQL, and SQLite (unauthenticated access, weak TLS, default creds, dangerous configurations).

### Software & Binary (`Domains > Software & Binary`)
- Lightweight format detection for **ELF, PE, and Mach-O** binaries.
- Hardening audit: NX/DEP, PIE/ASLR, RELRO, Stack Canaries, `FORTIFY_SOURCE`, RPATH/RUNPATH injection, debug symbols & PDB path disclosure, dangerous/privesc imports, disassembly, ROP gadget discovery, dependency auditing, embedded secret patterns (GitHub/GitLab PATs, DB URIs), and firmware signatures (**U-Boot, OpenWrt, BusyBox, SquashFS**).

### Web3 & DLT (`Domains > Web3 & DLT`)
- **Multi-Chain Smart Contract Auditing:** Static vulnerability detectors for **Solidity, Solana/Anchor, and Move** (including SWC-113 external call in loop / gas DoS, reentrancy, access control, integer/oracle bugs).
- **DeFi & Token Risk Analysis:** Flash-loan callback detection, rug-pull pattern scanner (unlimited mint, blacklist/honeypot traps, unbounded fees), ERC-20/721/1155 token compliance checks, 20+ EVM selector decoding, calldata decoder, and live JSON-RPC node auditing.

### Enterprise Web3 Protocol Security Suite (`Domains > Protocol Security`)
A **6-pillar protocol auditing suite** plus live formal verification and defensive resilience:
1. **Discovery & Dependency Graph:** Block explorer source fetching, EIP-1967 proxy resolution, multisig/oracle/bridge relationship mapping.
2. **Static Analysis Orchestrator:** Orchestrates Slither, Aderyn, Mythril, Anchor/Move analyzers, plus custom detector generation.
3. **Dynamic Fuzzing & Fork Simulation:** Generates Foundry, Echidna, Titanoboa fuzz harnesses and Anvil mainnet-fork simulation plans.
4. **Live Formal Verification Runner:** Generates specs and executes **Halmos**, **Certora CVL**, and **Kontrol** directly from the UI or MCP.
5. **Runtime Monitoring:** Tracks on-chain proxy upgrades, oracle staleness, TVL z-score anomalies, risky token approvals, and off-chain KMS/CI signals.
6. **Risk Scoring & Module H Defensive Resilience:** Weighted protocol risk & blast-radius scoring, oracle cascade & governance stress-testing, bridge audits, economic invariant checks, STRIDE threat modeling, **Auto Mode (Local Sandbox)** toggle, and one-click **Full Auto Sweep**.

---

## 11. Attack Planner & Command Execution Engine

Located at **`Workbench > Attack Planner`**, this module turns Viper's planning modules into an interactive, safety-guarded execution workflow:

### Attack Catalog Mode
- Browse **6 categories / 42 ready-to-run modules**:
  - **Active Directory (8):** LDAP Enumeration, Kerberoast, AS-REP Roast, Pass-the-Hash, Golden Ticket, DCSync, Attack Paths, Full AD Audit
  - **Network Attacks (8):** ARP Spoofing, DNS Poisoning, LLMNR/NBT-NS Poisoning, SMB Relay, MITM Techniques, WiFi Attacks, VLAN Hopping, Full Network Audit
  - **Cloud Security (8):** AWS S3 Checks, AWS IAM Checks, AWS Metadata Exploits, GCP Checks, Azure Checks, Kubernetes Checks, Container Escape, Full Cloud Audit
  - **Post-Exploitation (7):** Linux PrivEsc, Windows PrivEsc, Lateral Movement, Persistence, Credential Harvesting, Data Exfiltration, Full Post-Exploit Plan
  - **Social Engineering (6):** Phishing Templates, Credential Harvester, Spear Phishing Recon, Vishing Scripts, Email Spoofing Check, SE Campaign Plan
  - **Evasion & Obfuscation (5):** AMSI Bypass, EDR Evasion, WAF Bypass, LOLBins, Full Evasion Plan
- Fill required parameters → click **Generate Plan** → inspect extracted steps → click **Check Tools** to verify which local binaries (`which` + version) are installed → check/uncheck individual steps → execute step-by-step with `abort_on_failure` control.

### Manual Execute Mode & Safety Guards
- Run ad-hoc local commands with configurable timeouts (default `120s`, max `600s`) and output truncation (`512 KB`).
- **Dry-Run Safety Check:** Every command is validated against built-in destructive-command regex guards (`rm -rf /`, `mkfs.*`, `dd of=/dev/`, fork bombs, `shutdown`/`reboot`, raw disk writes) before execution.

### History Mode
- View past command runs, exit codes, stdout/stderr, durations, and clear execution history.

---

## 12. Offensive Exploitation Modules (Tier 1–3)

Dedicated UI views across **Scanner** and **Workbench** backed by 12 Rust modules:

- **Tier 1:**
  - **Exploit Engine (`Scanner > Exploit Engine`):** Automated SQLi, XSS, and SSTI exploitation & payload synthesis.
  - **Payload Generator (`Workbench > Payload Gen`):** Reverse shells, bind shells, web shells, and encoded one-liners across platforms.
  - **JWT Attack Suite (`Workbench > JWT Attack`):** Brute-force secret cracking, algorithm confusion (`RS256 → HS256`), `alg:none` variants, and header injection.
  - **Frida Bridge:** Live process attach, script injection, and instrumentation hooks.
- **Tier 2:**
  - **Protocol Fuzzer (`Scanner > Protocol Fuzzer`):** Grammar & mutation fuzzing plans for HTTP, WebSockets, GraphQL, and gRPC.
  - **Deserialization Exploits (`Scanner > Deserialization`):** Gadget-chain payload generators for Java, Python, PHP, .NET, Ruby, and Node.js.
  - **Cloud Scanner (`Workbench > Cloud Scanner`):** AWS, GCP, Azure, and Kubernetes misconfiguration & container-escape auditing.
  - **Post-Exploitation (`Workbench > Post-Exploit`):** Structured Linux/Windows/macOS privesc, lateral movement, persistence, credential, and exfil checklists.
- **Tier 3:**
  - **AD Attacks (`Workbench > AD Attacks`):** Kerberoasting, AS-REP roasting, Pass-the-Hash, Golden/Silver tickets, DCSync, and BloodHound attack paths.
  - **Network (`Workbench > Network`):** ARP/DNS/LLMNR/SMB relay, MITM, WiFi, and VLAN hopping playbooks.
  - **Evasion (`Workbench > Evasion`):** AMSI/EDR/AV/WAF bypass techniques, LOLBins catalog, and obfuscation helpers.
  - **Social Engineering (`Workbench > Social Eng`):** Authorized phishing/vishing templates, email spoofing checks (SPF/DKIM/DMARC), and campaign planning.

---

## 13. Whitebox Security Review (SAST, Audit Workflow, Triage, Coverage & Reports)

### SAST Engine (`Scanner > SAST Engine`)
- Scans source code across **9 languages** using **100+ OWASP Top 10-aligned patterns** (injection, auth/crypto flaws, SSRF, path traversal, deserialization, hardcoded secrets).
- Click **Save Findings to Project** to persist SAST hits directly into the active `.viper` project database.

### Structured Audit Workflow (`Workbench > Audit & Triage`)
- Guides manual and AI-assisted security reviews through a deterministic 5-phase pipeline: **`recon → routing → scenario → review → triage`**.

### Finding Triage (`Scanner > Finding Triage`)
- Click **Load Project Findings** to pull live project findings into the triage engine:
  - Evidence quality scoring & exploitability grading
  - Automated false-positive heuristics & severity validation
  - Finding deduplication
  - **7-framework compliance mapping** (OWASP Top 10, PCI-DSS, NIST, SOC 2, ISO 27001, HIPAA, CIS)

### Coverage Tracker (`Scanner > Coverage Tracker`)
- Visualizes attack-surface coverage heatmaps, supports checkpoint/resume for long audits, tracks compliance evidence, and computes run metrics.

### Pentest Report Generator (`Reports > Report Generator`)
- Generates polished, client-ready pentest deliverables directly from project findings:
  - **Dark-theme self-contained HTML** (with clean print/PDF stylesheets, executive summary, severity breakdown charts, finding cards, compliance tables, and remediation roadmap)
  - **Markdown** and **CSV** exports with live in-app preview.

---

## 14. Autonomous 49-Tool AI Agent, Platform Ops & MCP Server (`viper mcp`)

### Autonomous AI Agent (`Automation > AI Agent`)
Viper's planner/worker `AgentEngine` supports goal decomposition, persistent cross-wake TodoLists, cross-worker trace search, non-mutating Side-Question assistance, outbound MCP tool discovery, and **49 native Viper worker tools**:
- **Web Scanning & Protocols (25):** `passive_scan`, `active_scan`, `crawl`, `content_discover`, `intruder_attack`, `cors_scan`, `smuggling_detect`, `param_mine`, `autorize_test`, `jwt_analyze`, `decode_encode`, `compare_http`, `dom_analyze`, `fingerprint_tech`, `exploit_payloads`, `evasion`, `strike_fuzz`, `turbo_attack`, `ws_scan`, `sast_scan`, `graphql_introspect`, `sequencer_analyze`, `protocol_fuzz_plan`, `collab_payloads`, `repeater_send`
- **Multi-Domain & Offensive (8):** `ad_attack`, `cloud_scan`, `network_attack`, `social_engineering`, `post_exploit`, `deser_exploit`, `frida_hook`, `mobile_test`
- **Nuclei, Compliance & Reporting (6):** `nuclei_scan`, `poc_generate`, `compliance_check`, `cicd_integrate`, `report_generate`, `finding_triage`
- **Advanced Protocols & Browsers (6):** `grpc_tools`, `http2_tools`, `bcheck_run`, `browser_crawl`, `login_detect`, `payload_search`
- **Command Execution (4):** `execute_command`, `execute_plan`, `check_tools`, `execution_history`

### Live Agent Bridge (ACP) & AI Brain (`Automation > Live Agent (ACP)` & `AI Brain`)
- Supports **BYOK** (OpenAI, Anthropic, Gemini, OpenRouter), **Google Vertex AI (`gcloud` auth)**, local **Ollama** & **`llama.cpp`**, and signed-in CLI providers (**`agy`, `claude`, `codex`, `gemini`**).
- Stream live agent sessions, switch models, and approve/deny tool permissions in real time.

### Platform Ops (`Automation > Platform Ops`)
- **LLM Failover Pool:** Configure primary + fallback LLM providers with automatic failover.
- **SHA-256 Evidence Vault:** Content-addressed evidence storage with cryptographic integrity verification.
- **Redacted Alerts & Guard Rules:** Webhook/alert dispatch with automatic secret redaction, plus policy guard rules blocking unsafe agent actions.
- **Retests, Outbound MCP & ASM Sync:** Track finding retests, discover/call external MCP servers, and enrich/import external ASM assets.

### Viper MCP Server (`viper mcp`)
Expose **34 Viper tools** over JSON-RPC 2.0 stdio to Claude Code, Cursor, Codex, Gemini CLI, or Antigravity:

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

- **Analyzers & Scanners:** `viper_sast_scan`, `viper_triage_findings`, `viper_coverage_report`, `viper_generate_report`, `viper_audit_workflow`, `viper_passive_scan`, `viper_jwt_analyze`, `viper_graphql_introspect`, `viper_infra_scan`, `viper_db_audit`, `viper_compliance_gap`, formal verification (`Halmos`/`Certora`/`Kontrol`), and more.
- **Project DB Write-Back Tools:** `viper_save_finding`, `viper_save_asset`, `viper_store_evidence` (persists AI-triaged findings, assets, and SHA-256 evidence straight into your `.viper` project database).

---

## 15. Viper DOM Invader Browser Extension

A standalone **Manifest V3** Chromium extension for real-time client-side vulnerability hunting:
- **Source/Sink Tracking:** Hooks dangerous DOM sinks (`innerHTML`, `eval`, `document.write`, `location`, etc.) and traces attacker-controlled sources (URL params, hash, `localStorage`, `window.name`).
- **Prototype Pollution Scanner:** Automatically detects client-side prototype pollution gadgets.
- **`postMessage` Interception:** Logs, edits, and replays cross-origin `postMessage` handlers.
- **CSP Evaluator:** Flags weak Content Security Policy directives on the active page.

**Install in Chromium / Chrome / Brave:**
1. Open `chrome://extensions` and enable **Developer mode**.
2. Download & unzip `dom-invader-extension-hardened.zip` from the [Releases](https://github.com/luckysitara/viper-releases/releases/latest) page, click **Load unpacked**, and select the extracted folder.

---

## CLI Reference

### Proxy

```bash
# Start the proxy
viper proxy --listen 127.0.0.1:8090 --project ./myproject

# With scope
viper proxy --scope "*.example.com" --exclude "*.google.com" --project ./myproject

# Launch pre-configured browser
viper browser
```

### Traffic Inspection

```bash
# View captured traffic
viper history --project ./myproject

# Show a specific request
viper show 42 --project ./myproject
```

### Repeater

```bash
# Replay a captured request
viper repeat --id 42 --project ./myproject

# Send a raw request from a file
echo -e "GET /admin HTTP/1.1\r\nHost: target.com\r\n\r\n" | viper repeat --file - --target https://target.com
```

### Scanning

```bash
# Active scan a captured request
viper scan --id 42 --project ./myproject

# Crawl and scan
viper crawl --target https://example.com --project ./myproject

# Headless scan (CI-friendly)
# Exit code: 2 = critical, 1 = high, 0 = clean
viper headless --target https://example.com --project ./myproject
```

### Decoder

```bash
# Chain decode operations
viper decode base64-decode url-decode -i 'JTNDYQ=='
```

### Strike Fuzzer

```bash
viper strike --target https://example.com --mode directory --wordlist /path/to/wordlist.txt
```

### AI Tools

```bash
# AI analysis of a request
viper ai analyze --id 42 --project ./myproject

# AI attack suggestions
viper ai suggest --target https://example.com
```

### Reporting

```bash
# Generate HTML report
viper report --project ./myproject --format html --output report.html
```

### BCheck Scripts

```bash
viper bcheck --script checks/custom.bcheck --id 1 --project ./myproject
```

### CA Certificate

```bash
# Show CA cert path
viper ca

# Export to file
viper ca --out ./viper-ca.pem
```

---



### `viper mcp`

Start the Viper Model Context Protocol (MCP) JSON-RPC 2.0 stdio server exposing 34 security analysis, SAST, triage, reporting, and project write-back tools to external AI coding agents.

```bash
viper mcp
```

### `viper docs` / `viper man` (Built-In CLI Documentation & Man Page)

Browse or search the full embedded Viper Usage Guide directly from the terminal (works 100% offline):

```bash
# Open the full formatted Usage Guide in your terminal pager
viper docs
viper man

# List all documentation sections and topics
viper docs --list

# Jump straight to a specific topic (proxy, mcp, web3, ai, scan, shortcuts, etc.)
viper docs proxy
viper docs mcp
viper man shortcuts

# Search across all sections for a keyword
viper docs --search smuggling

# Render as a Unix man page (or run `man viper` after installing the .deb package)
viper docs --man | man -l -
man viper
```

---

## Keyboard Shortcuts

| Shortcut | Action |
|----------|--------|
| `F1` | Open built-in Documentation Viewer |
| `Ctrl+K` / `Cmd+K` | Open Command Palette |
| `Ctrl+Shift+F` | Global search across captured traffic |
| `Ctrl+1` through `Ctrl+9` | Switch to workspace 1-9 |
| `Ctrl+Shift+I` | Toggle intercept on/off |
| `Ctrl+Enter` | Forward intercepted request |
| `Ctrl+=` / `Ctrl+-` / `Ctrl+0` | Increase / decrease / reset UI scale |
| `Esc` | Close Command Palette / Docs / dialogs |
| Arrow Keys | Navigate Command Palette results |
| `Enter` | Select Command Palette result |

---

## Workflows & Recipes

### Basic Web App Test

1. **Start proxy** and configure browser.
2. **Set scope** to your target domain.
3. **Browse the application** thoroughly — click every link, fill every form.
4. Review **Proxy > History** for interesting endpoints.
5. Check **Dashboard** for the overview and risk score.
6. Run **Scanner > Orchestrator** with a "Normal" profile.
7. While scanning, manually test interesting endpoints with **Repeater**.
8. Review **Scanner > Issues** for findings.
9. Use **Reports > Report Studio** to generate the final report.

### Finding SQL Injection

1. Browse the target and identify endpoints with parameters.
2. Right-click a request in History > **Send to Intruder**.
3. Mark the parameter value with `§` markers.
4. Set attack type to **Sniper**.
5. Enter SQLi payloads: `' OR 1=1--`, `" OR ""="`, `1; DROP TABLE users--`, etc.
6. Start the attack and look for anomalous status codes or response lengths.
7. For confirmed injection, **Send to Repeater** to explore manually.

### Testing JWT Authentication

1. Capture a request with a JWT in the Authorization header.
2. Copy the JWT value.
3. Go to **Protocols > JWT Editor** and paste it.
4. Click **Decode** to view header, payload, and signature.
5. Try the **alg:none** attack — if the server accepts the modified token, it's vulnerable.
6. Try **JWK Inject** and **KID Inject** attacks.
7. Edit the payload (change user ID, role, etc.) and **Re-encode**.
8. Use Repeater to send the modified token.

### Authorization Testing

1. Log in as a **high-privilege user** and browse the application (builds the flow history).
2. Go to **Protocols > Autorize**.
3. Enter the auth headers used by the high-privilege session in "Headers to strip".
4. Enter the auth headers from a **low-privilege account** in "Low-Privilege headers".
5. Click **Run Autorize**.
6. Review results — any "Bypassed" (red) results indicate broken access control.

### Race Condition Testing

1. Identify an endpoint susceptible to race conditions (e.g., coupon redemption, funds transfer).
2. Go to **Workbench > Turbo Intruder**.
3. Configure the request (method, URL, headers, body).
4. Set a high **Request count** (e.g., 50-100).
5. Click **Race Payloads** to generate simultaneous payloads.
6. Click **Send** and analyze timing + results for successful races.

### API Security Testing

1. Go to **Automation > API Import**.
2. Paste your OpenAPI/Swagger spec.
3. Click **Import** — all endpoints are listed.
4. Click **Send to Repeater** for each endpoint to test individually.
5. Use **Protocols > Param Miner** to discover hidden parameters.
6. Use **Protocols > Autorize** to test authorization on API endpoints.
7. Run **Scanner > Active Scan** on interesting API endpoints.

### CORS Misconfiguration Check

1. Go to **Protocols > CORS Scanner**.
2. Enter the target URL.
3. Click **Scan**.
4. Review results for reflected origins, null origin acceptance, or wildcard credentials.
5. Any "Vulnerable" results indicate CORS misconfiguration.

### Generating CI/CD Pipeline

1. Go to **Automation > CI/CD Integration**.
2. Select your CI system (e.g., GitHub Actions).
3. Enter your target URL.
4. Choose a preset (Standard for most cases).
5. Click **Generate**.
6. Copy the generated YAML and add it to your repository's CI configuration.
7. The pipeline will automatically scan on each push/PR.
