# Viper Usage Guide

Complete reference for every feature in the Viper security testing platform. Covers both the desktop GUI and the CLI.

---

## Table of Contents

1. [Getting Started](#getting-started)
2. [Desktop App Overview](#desktop-app-overview)
3. [Dashboard](#1-dashboard)
4. [Proxy](#2-proxy)
5. [Workbench](#3-workbench)
6. [Target](#4-target)
7. [Scanner](#5-scanner)
8. [Protocols](#6-protocols)
9. [Automation](#7-automation)
10. [Reports](#8-reports)
11. [Settings](#9-settings)
12. [CLI Reference](#cli-reference)
13. [Keyboard Shortcuts](#keyboard-shortcuts)
14. [Workflows & Recipes](#workflows--recipes)

---

## Getting Started

### Install & Launch (Linux — Ubuntu 24.04+, Kali Linux, Parrot OS)

Download `viper_0.2.0_amd64.deb` from the [Releases](https://github.com/luckysitara/viper-releases/releases/latest) page:

```bash
sudo apt update
sudo apt install ./viper_0.2.0_amd64.deb
```

Launch the desktop app or CLI:
```bash
viper-app        # Desktop GUI (or launch from Applications menu)
viper --help     # CLI interface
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

The Viper GUI is organized into **9 workspaces**, each accessible from the left sidebar or via `Ctrl+1` through `Ctrl+9`.

### Top Bar

| Element | Description |
|---------|-------------|
| **Start / Stop** | Toggle the proxy on/off. Shows the listen address and a green pulse dot when active. |
| **Intercept ON / OFF** | Toggle request interception. Badge shows the number of held requests. |
| **Scope** | Indicator showing whether scope filtering is active. |
| **Search** | Opens the Command Palette (`Ctrl+K`). |
| **Browser** | Launch Viper's built-in browser with proxy pre-configured. |

### Status Bar

Displays: project name, proxy status (green/red dot + address), jobs count (click to open the Jobs Drawer), captured flow count, theme toggle (dark/light), and version.

### Command Palette

Press `Ctrl+K` (or `Cmd+K` on macOS) to open the fuzzy search overlay. It searches across:
- **9 workspaces** (Dashboard, Proxy, Workbench, Target, Scanner, Protocols, Automation, Reports, Settings)
- **15+ tool tabs** within workspaces
- **5 quick actions**: Start/Stop Proxy, Toggle Intercept, Open Browser, Toggle Theme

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

Automated testing workflows and integrations.

### AI Agent

Autonomous security testing powered by AI with a planner/worker architecture.

**How to use:**
1. Enter a **Goal** (e.g., "Find SQL injection vulnerabilities").
2. Enter the **Target URL**.
3. Add a **Description** of the target application.
4. Set **Max Rounds** (default: 50) and **Max Workers** (default: 3).
5. Add **Constraints** (e.g., "Do not test logout endpoints") as chips.
6. Click **Create Agent**, then **Run Autonomous**.

**During execution:**
- View the **Status** pane (JSON) showing agent state.
- Monitor the **Activity Log** for step-by-step actions.
- Use the **Agent Chat** to interact with the agent in real time (e.g., redirect its focus, ask questions).
- **Pause/Resume** the agent at any time.

### AI Brain

LLM-powered request analysis and attack suggestions.

**Setup:**
1. Select a **Provider**: OpenAI, Anthropic, or Local (llama.cpp).
2. Enter the **Model name**.
3. Enter your **API key**.

**Four modes:**

| Mode | Input | Output |
|------|-------|--------|
| **Ask** | Free-form prompt | AI response |
| **Analyze** | HTTP request + response + context | Vulnerability analysis |
| **Suggest** | Target URL + endpoints + technologies | Attack strategy suggestions |
| **Triage** | Findings JSON | Prioritized and exploitability assessment |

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

## Keyboard Shortcuts

| Shortcut | Action |
|----------|--------|
| `Ctrl+K` / `Cmd+K` | Open Command Palette |
| `Ctrl+1` through `Ctrl+9` | Switch to workspace 1-9 |
| `Ctrl+Shift+I` | Toggle intercept on/off |
| `Ctrl+Enter` | Forward intercepted request |
| `Esc` | Close Command Palette / dialogs |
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


---

## What's New in v0.2.0

### Multi-Domain Security Suite (`Domains` Workspace)
- **Assets Inventory:** Unified cross-domain asset registry across Web, API, Mobile, Binary, Infrastructure, Database, and Web3 targets.
- **API Audit:** Automated OWASP API Top 10 specification and live probe auditing.
- **Mobile Security (APK/IPA):** Pure-Rust Binary AXML manifest decoding, debug/SHA-1 certificate detection, certificate pinning & WebView checks, DEX class/string extraction, and ready-to-run ADB/Frida scripts.
- **Binary & Firmware Hardening:** ELF/PE/Mach-O security header checks (`FORTIFY_SOURCE`, RPATH/RUNPATH, symbols/PDB leaks), ROP gadget discovery, secret scanning, and firmware signatures (U-Boot/OpenWrt/BusyBox/SquashFS).
- **Infrastructure & Database Auditors:** Network port/banner scanning and database wire-protocol security auditing.
- **Enterprise Web3 Protocol Suite:** Solidity/Solana/Move static analysis, DeFi flash-loan & rug-pull detectors, calldata decoder, 6-pillar protocol risk & blast-radius scoring, live Halmos/Certora/Kontrol formal verification runner, and Module H defensive resilience & STRIDE threat modeling (including Local Sandbox Auto Sweep).

### Offensive Exploitation Modules (Tier 1–3)
- **Tier 1:** Live Frida Bridge, Payload Generator (reverse/bind/web shells), SQLi/XSS/SSTI Exploit Engines, JWT Attack Suite.
- **Tier 2:** Protocol Fuzzer (HTTP/WebSocket/GraphQL/gRPC), Deserialization Exploits (Java/Python/PHP/.NET/Ruby/Node), Cloud Misconfig Scanner (AWS/GCP/Azure/K8s), Post-Exploitation Framework.
- **Tier 3:** Active Directory Attacks, Network Attack Toolkit, Evasion Engine (AMSI/EDR/AV/WAF & LOLBins), Social Engineering Toolkit.

### Whitebox Security Review & Reporting
- **SAST Engine (`Scanner > SAST Engine`):** 100+ OWASP-aligned patterns across 9 languages with one-click Save Findings to Project.
- **Structured Audit Workflow (`Workbench > Audit Workflow`):** Multi-phase `recon -> routing -> scenario -> review -> triage` pipeline.
- **Finding Triage (`Scanner > Finding Triage`):** Evidence quality & exploitability scoring, false-positive detection, deduplication, and 7-framework compliance mapping.
- **Coverage Tracker (`Scanner > Coverage Tracker`):** Attack-surface heatmaps, checkpoint/resume, and run metrics.
- **Report Generator (`Reports > Report Generator`):** Self-contained printable dark-theme HTML, Markdown, and CSV pentest reports with executive summaries and compliance mapping.

### Viper MCP Server (`viper mcp`) & Platform Ops
Connect Viper's **34 security tools** directly to Claude Code, Cursor, Codex, Gemini CLI, or Antigravity via stdio MCP:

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

- **Included MCP capabilities:** SAST scanning, finding triage, coverage & report generation, passive/active/JWT/GraphQL/infra/DB/compliance analyzers, formal verification, plus project DB write-back (`viper_save_finding`, `viper_save_asset`, `viper_store_evidence`).
- **Platform Ops (`Automation > Platform Ops`):** Multi-provider LLM failover pool, SHA-256 content-addressed Evidence Vault, redacted alert notifications, retest tracking, outbound MCP discovery, and Live Agent Bridge.

### Viper DOM Invader Browser Extension
Unzip `dom-invader-extension-hardened.zip` from the release page and load it unpacked in Chromium (`chrome://extensions` → Developer mode → Load unpacked) for live source/sink tracking, prototype pollution detection, `postMessage` interception, and CSP analysis.
