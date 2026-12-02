<p align="center">
  <img src="assets/btg_looker_logo.png" alt="BTG Looker Logo" width="220" />
</p>

# BTG Looker

[![Version](https://img.shields.io/badge/version-1.0.0-0284c7?style=flat-square)](https://beardedtechnicalgroup.ca/)
[![Platform](https://img.shields.io/badge/platform-Windows%2010%2F11%20x64-0f172a?style=flat-square)](https://beardedtechnicalgroup.ca/)
[![Stack](https://img.shields.io/badge/stack-FastAPI%20%7C%20SQLite%20%7C%20Playwright-38bdf8?style=flat-square)](https://fastapi.tiangolo.com/)
[![Security](https://img.shields.io/badge/licensing-Ed25519%20Offline%20Lease-22c55e?style=flat-square)](https://beardedtechnicalgroup.ca/)

**BTG Looker** is a local-first Windows desktop & web application built by **Bearded Technical Group** for product reviewers and content creators. Manage your shipping & creator profile, discover legitimate free product-testing and creator-seeding campaigns across US and Canadian feeds, send tailored PR/seeding outreach emails to 130+ curated brands, pre-fill application forms safely in a visible Chromium window, and track every approved product from shipment through review-video publication.

---

## Screenshot Gallery

| Tracker & Review Video Pipeline | Discover Online & Paid-Trial Trap Detection |
| :---: | :---: |
| ![Tracker & Videos Dashboard](screenshots/01-tracker-dashboard.png) | ![Discover Online & Trap Warnings](screenshots/02-discover-opportunities.png) |

| Direct Brand Email Outreach (130+ Brands) | Shipping & Creator Profile + 1-Click Copy Card |
| :---: | :---: |
| ![Direct Brand Email Outreach](screenshots/03-email-outreach.png) | ![Shipping Profile & Copy Card](screenshots/04-shipping-profile.png) |

| Curated US & Canadian Platforms & RSS Feeds |
| :---: |
| ![Curated Platforms & Feeds](screenshots/05-platforms-feeds.png) |

---

## Safety & Human-in-the-Loop Design Principles

- **Local-First Private Storage**: Your shipping address, SMTP credentials, brand directory, and application history stay strictly on your PC in SQLite (`%LOCALAPPDATA%\BTG_Looker\data\looker.db` in packaged builds, or `data/looker.db` in development mode).
- **Human-in-the-Loop Assisted Browser**: Assisted Browser opens a visible Chromium window backed by a persistent local profile (`browser_profile`) so your platform logins stay signed in. Looker pre-fills only safe shipping/creator fields and **never** clicks Submit, **never** fills payment/credit-card/SSN/password fields, and **never** bypasses CAPTCHAs or login gates.
- **Automatic Paid-Trial Trap Detection**: Every discovered RSS feed entry, web search result, and manually scanned URL is inspected for credit-card requirements, auto-renewal language, post-trial billing clauses, shipping & handling fees, and rebate caveats.

---

## Key Capabilities

- **End-to-End Application & Review Video Tracker**: Track products across 8 lifecycle stages (`Saved`, `Applied`, `Approved`, `Shipped`, `Received`, `Video In Progress`, `Video Posted`, `Rejected`), 5 video production stages (`Not Started`, `Scripted`, `Filmed`, `Edited`, `Posted`), carrier tracking numbers, review deadlines, script notes, and 1-click CSV export.
- **Online Opportunity Discovery**: Combines 13 built-in US & Canadian RSS/Atom freebie feeds with interest-aware DuckDuckGo web discovery and single-URL metadata + risk scanning.
- **Direct Brand Email Outreach**: Includes a curated seed directory of **130+ major brands** across Beverages & Snacks, Consumer Electronics, PC Peripherals & Gaming, Home Appliances, Outdoors & Fitness, Skincare & Beauty, and Clothing & Footwear, with category-adaptive pitch templates, live personalized previews, SMTP presets (Gmail / Outlook), batch sending, and automatic tracker logging.
- **Shipping Profile & 1-Click Copy Card**: Store your creator identity and mailing address once; copy any field in one click or pre-fill supported forms via Assisted Browser.

See [FEATURES.md](FEATURES.md) for the complete categorized feature breakdown.

---

## Installation (Windows)

1. Download **`BTG-Looker-Setup.exe`** from Bearded Technical Group.
2. Run the installer (per-user installation — no administrator rights required).
3. Launch **BTG Looker** from your Desktop or Start Menu shortcut. The local server starts on `http://127.0.0.1:18765` and opens automatically in your browser.
4. Enter your BTG License Key on the activation screen to unlock the application.

---

## BTG Ed25519 Licensing & IIS Auto-Updates

### Offline-Capable Ed25519 Licensing (`btg-looker`)
- **Hardware-Bound Verification**: Computes a deterministic 64-character SHA-256 Machine HWID and activates online against `https://license.beardedtechnicalgroup.ca/api/activate`.
- **Cryptographic Offline Leases**: Stores a signed Ed25519 lease at `%APPDATA%\BeardedTechnicalGroup\btg-looker\license.dat` and verifies signatures locally against the embedded obfuscated Ed25519 public key before parsing JSON.
- **Background Silent Refresh & Revocation**: Silently refreshes the lease every 6 hours while tolerating offline/captive-portal states; immediately deletes `license.dat` and locks the app if the server returns `403 Revoked`.
- **Self-Service Deactivation**: Move your license to another PC anytime from the **License & Updates** tab (`Deactivate This PC`).

### Automatic Background Updates
- **IIS Generic Feed**: Polls `https://beardedtechnicalgroup.ca/downloads/Looker/latest.yml` 8 seconds after startup and every 4 hours thereafter in packaged builds (or when `BTG_LOOKER_FORCE_AUTO_UPDATE=1` is set).
- **SHA-512 Integrity Verification**: Downloads newer releases to `%LOCALAPPDATA%\BTG_Looker\updates` and verifies the base64 SHA-512 digest before staging.
- **One-Click Install & Restart / Silent Install on Quit**: Click **Install & Restart** from the top banner or **License & Updates** tab, or let a staged update apply silently when BTG Looker closes.

---

## Tech Stack

- **Backend**: Python 3.12, FastAPI, Uvicorn, Pydantic v2, SQLite3, HTTPX, BeautifulSoup4
- **Assisted Browser**: Playwright (visible persistent Chromium profile)
- **Security & Updates**: `cryptography` (Ed25519), SHA-512 manifest verification, Inno Setup 6 silent helper
- **Frontend**: Single-file dark-mode HTML/CSS/JS SPA (zero external runtime CDN dependencies)
- **Packaging**: PyInstaller 6 (`--onedir`) + Inno Setup 6 single-file Windows installer

---

## Building from Source

```powershell
# 1. Create virtual environment & install dependencies
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
playwright install chromium

# 2. Run the automated test suite
.\.venv\Scripts\python.exe -m pytest -v

# 3. Run in development mode
.\run.bat

# 4. Build the single-file Windows installer + latest.yml + web.config
powershell -ExecutionPolicy Bypass -File .\build-installer.ps1
```

Build outputs are written to `dist/`:
- `dist\BTG-Looker-Setup.exe` — Single-file Windows installer
- `dist\latest.yml` — IIS auto-update manifest with SHA-512 digest & file size
- `dist\web.config` — IIS MIME types (`.yml`, `.blockmap`) and `Cache-Control: no-cache` headers

To publish an update to the BTG IIS server:
```powershell
powershell -ExecutionPolicy Bypass -File .\installer\deploy_update.ps1
```

---

**Bearded Technical Group** — [https://beardedtechnicalgroup.ca](https://beardedtechnicalgroup.ca/)
