# CYBERGUARD AI

> **Intelligent protection for your digital life.**

CYBERGUARD AI is a unified, enterprise-oriented personal cybersecurity ecosystem built from scratch in a single monorepo:

- **`apps/web`** — Next.js + React + TypeScript + Tailwind CSS SaaS command center (dark default + light theme, English & Nepali support, Recharts analytics, real `jsqr` QR image scanner, CSV/print export).
- **`apps/extension`** — Chrome Manifest V3 extension with automatic background navigation scanning, Layer 1 `declarativeNetRequest` rules, popup, side panel, warning page, settings, and anti-spam notification cooldowns.
- **`apps/android`** — Native Kotlin + Jetpack Compose companion app with Room persistence, WorkManager sync hook, notification channels, and `ACTION_SEND` share-intent analysis.
- **`services/security-api`** — FastAPI backend with deterministic rules engine, SSRF protections, rate limiting, pluggable threat-intel adapters, and configurable AI provider abstraction (`openai`, `gemini`, `anthropic`, and deterministic fallback).
- **`supabase/`** — PostgreSQL schema migrations (`0001_initial_schema.sql`) and strict Row-Level Security policies (`0001_rls_policies.sql`).
- **`packages/`** — Shared design tokens, TypeScript contracts (`@cyberguard/shared-types`), and validation utilities (`@cyberguard/validation`).

## Quick Start

### 1. Security API (FastAPI)

```powershell
cd services/security-api
pip install -r requirements.txt
uvicorn app.main:app --reload --port 8000
```

OpenAPI docs: `http://localhost:8000/docs`

### 2. Web Dashboard (Next.js)

```powershell
npm install
npm run dev:web
```

Open: `http://localhost:3000`

### 3. Chrome Extension (Manifest V3)

```powershell
npm run build:extension
```

1. Open `chrome://extensions` in Chrome.
2. Enable **Developer mode**.
3. Click **Load unpacked** and select `apps/extension/dist`.

### 4. Android Companion App

Open `apps/android` in Android Studio (JDK 17 + Android SDK 35 required). Run or build the `:app` module.

### 5. Supabase Database

Apply in order via Supabase CLI or SQL Editor:
1. `supabase/migrations/0001_initial_schema.sql`
2. `supabase/policies/0001_rls_policies.sql`

## Automated Tests

```powershell
# FastAPI deterministic rules & SSRF tests
python -m pytest services/security-api/tests -v

# Web & Chrome extension unit tests
npm run test:web
npm run test:extension
```

## Synthetic Test Fixtures

- Malicious URL: `https://malware-test.cyberguard.invalid/`
- Phishing URL: `https://phishing-test.cyberguard.invalid/`
- Phone scam fixture: `+9779800000000`

## Honesty & Platform Limitations

- External threat intelligence (Google Safe Browsing / VirusTotal), breach monitoring (Have I Been Pwned), Supabase Cloud Sync, and live AI providers are **clearly marked unavailable / setup-required** unless their API keys are set in environment variables.
- HTTPS is treated strictly as a transport signal, never as proof of legitimacy.
- Unknown never automatically means safe.
- AI is never the sole authority for blocking a website.
- Neither Chrome nor Android silently inspects private SMS, passwords, cookies, or unrelated app data.
