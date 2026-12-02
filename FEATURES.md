# BTG Looker — Complete Feature List

## Application & Review Video Pipeline Tracker
- **8-Stage Application Lifecycle**: Track every product sample from `Saved` → `Applied` → `Approved` → `Shipped` → `Received` → `Video In Progress` → `Video Posted` (or `Rejected`).
- **5-Stage Review Video Production Tracker**: Manage content creation status (`Not Started`, `Scripted`, `Filmed`, `Edited`, `Posted`), video title/hook, script & B-roll talking points, and published video URL.
- **Interactive Pipeline Summary Bar**: Live count cards for each stage with 1-click status filtering.
- **Automatic Milestone Timestamps**: Automatically stamps `applied_at`, `approved_at`, `received_at`, and updates `video_status` to `Posted` when moving to `Video Posted`.
- **Shipment & Deadline Tracking**: Store carrier name, tracking number, campaign URL, deliverable requirements, and review deadlines.
- **Quick Actions & CSV Export**: 1-click status progression buttons (`Mark Approved`, `Mark Received`, `Start Video`), Assisted Browser launch, and full `looker-applications.csv` export.

## Online Discovery & Paid-Trial Trap Safety Engine
- **Multi-Source Discovery**: Pulls fresh listings from enabled RSS/Atom feeds and interest-tailored DuckDuckGo HTML web searches in a single click.
- **Country-Aware Search Queries**: Automatically incorporates non-US profile countries (e.g., Canada) into web searches for region-relevant campaigns.
- **Manual URL Inspector**: Paste any product sample or seeding URL to fetch page title, meta description, and body text for automated safety scanning.
- **Paid-Trial Trap Detector**: Flags high-risk language including credit card requirements, auto-renewal, automatic billing, future charges, post-trial billing, cancellation windows, shipping & handling (`S&H`), processing fees, and monthly subscriptions.
- **Caution Signal Detector**: Highlights rebate offers, cashback missions requiring upfront purchase, survey requirements, and limited-stock disclaimers.
- **Safety Filtering & Deduplication**: Filter discovered opportunities by `Safe / Free Only`, `Caution`, or `Paid-Trial Traps`, deduplicate by URL, dismiss unwanted items, or promote directly to the tracker.

## Human-in-the-Loop Assisted Browser Autofill
- **Visible Persistent Chromium Session**: Launches a real, visible Chromium browser backed by a local `browser_profile` directory so platform logins persist across sessions.
- **Smart Safe Field Mapping**: Maps `autocomplete` attributes, input types, labels, placeholders, names, and IDs to safe shipping & creator fields (name, email, phone, address lines, city, state/province, postal code, country, creator handle, channel URL).
- **Strict Sensitive-Field Blocklist**: Never touches credit card numbers, CVV/CVC, expiry dates, bank/routing/IBAN numbers, SSN/Tax ID, passwords, hidden fields, or CAPTCHA inputs.
- **Gate & Hazard Detection**: Automatically detects and reports login/password forms, CAPTCHA widgets (reCAPTCHA, hCaptcha, Cloudflare Turnstile), and payment/card inputs so the user stays in full control.
- **Never Auto-Submits**: Always pauses after pre-filling and brings the browser to the front for human review and manual submission.

## Direct Brand Email Outreach & Curated Brand Directory
- **130+ Seeded Brands**: Pre-populated directory spanning Beverages & Snacks, Consumer Electronics, PC Peripherals & Gaming, Home Appliances & Tech, Outdoors & Fitness, Skincare & Beauty, and Clothing & Footwear across US, Canada, and Global regions.
- **Full Directory Management**: Search, filter by category or email availability, add custom brands, edit PR/creator contact emails and portal notes, or remove entries.
- **Category-Adaptive Pitch Templates**: Built-in creator outreach templates automatically tailor `{category_pitch}` and `{deliverable_idea}` to each company's category while merging shipping & channel details from your profile.
- **Live Personalized Preview**: Inspect the exact rendered subject line and email body for any selected company before sending.
- **SMTP Setup & Connection Tester**: Supports STARTTLS (587), SSL/TLS (465), or plain SMTP with 1-click Gmail and Outlook presets, masked local password storage, and live `NOOP` connection testing.
- **Batch Sending & Outreach History**: Send personalized pitches to multiple selected brands in one run, skip brands without emails cleanly, log every result (`sent`, `skipped`, `failed`), and optionally auto-create `Applied` entries in the tracker.

## Shipping & Creator Profile
- **Unified Local Profile**: Store full/first/last name, email, phone, street address, apartment/unit, city, state/province, postal/ZIP code, country, creator handle, channel URL, product interests, and reviewer bio.
- **1-Click Copy Card**: Instant clipboard copy pills for every populated profile field and formatted full shipping address.

## Curated Platforms & RSS/Atom Feeds
- **14 Built-In Product-Testing Platforms**: Includes US and Canadian communities (Influenster, BzzAgent, Home Tester Club, Ripple Street, Tryazon, PinchMe, Social Nature, JoinBrands, Stack Influence, Skeepers, Butterly, Topbox Circle, Shopper Army, SampleSource) with video-friendly badges and creator tips.
- **13 Built-In US & Canadian RSS Feeds**: Pre-configured freebie and sample feeds with custom feed add/remove management and last-checked timestamps.

## BTG Licensing & Automatic Updates
- **Offline-Capable Ed25519 Licensing**: Hardware-bound (`btg-looker`) activation via `license.beardedtechnicalgroup.ca`, obfuscated embedded Ed25519 public key verification, local `license.dat` offline lease, 6-hour background silent refresh, HTTP 403 revocation enforcement, and self-service PC deactivation.
- **Full-Screen Activation Gate & License Dashboard**: Displays Machine HWID with 1-click copy, license status, masked key, UTC expiry, remaining offline lease days, and deactivation controls.
- **IIS Auto-Updater (`latest.yml`)**: Checks `https://beardedtechnicalgroup.ca/downloads/Looker/latest.yml` 8 seconds after launch and every 4 hours in packaged builds, streams downloads with live progress bar, enforces SHA-512 base64 verification, and applies updates via a silent Inno Setup helper on **Install & Restart** or normal app exit.
- **Single-File Windows Installer**: Per-user Inno Setup 6 installer (`BTG-Looker-Setup.exe`) with Desktop/Start Menu shortcuts, clean upgrade handling, and optional data preservation on uninstall.
