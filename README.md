<p align="center">
  <pre align="center" style="color:#00d4aa;font-size:0.55rem;line-height:1.1;">
  $$$$$$\  $$\   $$\ $$$$$$$\        $$$$$$$$\ $$$$$$\ $$\   $$\ $$$$$$$\  $$$$$$$$\ $$$$$$$\
 $$  __$$\ $$ |  $$ |$$  __$$\       $$  _____|\_$$  _|$$$\  $$ |$$  __$$\ $$  _____|$$  __$$\
$$ /  \__|$$ |  $$ |$$ |  $$ |      $$ |        $$ |  $$$$\ $$ |$$ |  $$ |$$ |      $$ |  $$ |
\$$$$$$\  $$ |  $$ |$$$$$$$\ |      $$$$$\      $$ |  $$ $$\$$ |$$ |  $$ |$$$$$\    $$$$$$$  |
 \____$$\ $$ |  $$ |$$  __$$\       $$  __|     $$ |  $$ \$$$$ |$$ |  $$ |$$  __|   $$  __$$<
$$\   $$ |$$ |  $$ |$$ |  $$ |      $$ |        $$ |  $$ |\$$$ |$$ |  $$ |$$ |      $$ |  $$ |
\$$$$$$  |\$$$$$$  |$$$$$$$  |      $$ |      $$$$$$\ $$ | \$$ |$$$$$$$  |$$$$$$$$\ $$ |  $$ |
 \______/  \______/ \_______/       \__|      \______|\__|  \__|\_______/ \________|\__|  \__|
  </pre>
  <br/>
  <h2 align="center">SUBSETTER — Subdomain Finder</h2>
  <p align="center">
    <strong>OSINT Enumeration Tool</strong><br/>
    <sub>v1.0 — built for reconnaissance &amp; security research</sub>
  </p>
</p>

---

## Overview

**SubDomain Finder** is a lightweight OSINT tool that enumerates live subdomains of a target domain. It combines a **Python backend** (multi-threaded HTTP probe engine) with a **dark-theme dashboard** for real-time results.

It ships with a built-in wordlist of **250+ common subdomains** covering admin panels, dev environments, cloud services, monitoring stacks, CDNs, authentication portals, and more.

## Features

- **Multi-threaded scanning** — concurrent HTTP/HTTPS probes for speed
- **Live status detection** — identifies alive subdomains with HTTP status codes & server banners
- **Built-in web dashboard** — terminal-styled UI with scan summary & live results table
- **REST API** — easy to integrate with other tools (`/scan?domain=target.com`)
- **CORS enabled** — can be used from browser extensions or external UIs
- **Extensible wordlist** — drop-in your own subdomain wordlist

## How It Works

```
User Input (domain)
       |
       v
  Backend (Python HTTP server on :8081)
       |
       v
  Concurrent DNS/HTTP probes against 250+ subdomain prefixes
       |
       v
  Results classified as alive/dead with HTTP status & server banner
       |
       v
  JSON response displayed in the web dashboard
```

## Quick Start

### Prerequisites

- Python 3.7+
- A modern web browser

### 1. Start the backend

```bash
python backend.py
```

The server listens on `http://0.0.0.0:8081`.

### 2. Open the dashboard

Open `index.html` in your browser (directly or via a local server).

### 3. Run a scan

Enter a domain (e.g. `example.com`) and click **Scan**. Results appear in real-time.

## API Reference

| Endpoint | Method | Description |
|----------|--------|-------------|
| `/scan?domain=<target>` | GET | Scan a domain for subdomains |
| `/health` | GET | Backend health check |

### Example Response

```json
{
  "domain": "example.com",
  "total_scanned": 250,
  "live_found": 3,
  "results": [
    {
      "subdomain": "www",
      "url": "https://www.example.com",
      "status_code": 200,
      "server_banner": "cloudflare",
      "alive": true
    }
  ]
}
```

## Custom Wordlist

Pass a custom wordlist by modifying the `SUBDOMAIN_WORDLIST` variable in `backend.py`, or extend the existing list.

## Notes

- **Rate limiting** — the tool uses reasonable concurrency; adjust `max_workers` in `discover_subdomains()` if needed
- **SSL verification** is disabled for broader compatibility (self-signed certs, internal services)
- This tool is intended for **authorized security testing and research only**

---

> **Advanced Notice:** This is an advanced tool. If you need the full source code without encryption, contact [@taingbunthea](https://t.me/taingbunthea) via Telegram.

---

<p align="center">
  <sub>Created by <strong>thea</strong> &middot; OSINT &amp; Security Research</sub>
</p>
