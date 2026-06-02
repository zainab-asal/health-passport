# 🛡️ Health Passport

> **Privacy-first, offline health record management — built for the EU, designed for everyone.**

[![GDPR Compliant](https://img.shields.io/badge/GDPR-Compliant-green?style=flat-square&logo=shield)](https://gdpr.eu/)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue?style=flat-square)](LICENSE)
[![HTML Validation](https://img.shields.io/badge/HTML-Valid-brightgreen?style=flat-square)](https://validator.w3.org/)
[![WCAG 2.1 AA](https://img.shields.io/badge/WCAG-2.1%20AA-orange?style=flat-square)](https://www.w3.org/TR/WCAG21/)
[![Web Crypto API](https://img.shields.io/badge/Encryption-AES--256--GCM-red?style=flat-square)](https://developer.mozilla.org/en-US/docs/Web/API/Web_Crypto_API)

---

## What is Health Passport?

Health Passport is a **client-side, zero-server health record application** that lets individuals store, manage, and carry their personal health data — encrypted, portable, and fully under their control.

No cloud. No accounts. No tracking. Your health data never leaves your device.

Built as a portfolio project demonstrating **privacy engineering**, **GDPR compliance by design**, and **health tech UX** — by a clinical research professional transitioning into health informatics and AI.

---

## ✨ Key Features

| Feature | Implementation |
|---|---|
| 🔐 **Military-grade encryption** | AES-256-GCM with PBKDF2-SHA256 (200,000 iterations) |
| 🏛️ **GDPR Article 6 & 9 compliant** | Explicit consent, granular controls, full audit trail |
| 📴 **Fully offline** | Web Crypto API — zero network requests for core functionality |
| 📦 **Data portability** | Export encrypted or plain JSON — GDPR Art. 20 right |
| 🗑️ **Right to erasure** | One-click full deletion — GDPR Art. 17 right |
| ♿ **Accessible** | WCAG 2.1 AA — keyboard navigation, screen reader support |
| 📱 **Responsive** | Mobile-first, works on any device |

---

## 🔒 Security Architecture

```
User Passphrase
      │
      ▼
PBKDF2-SHA256 (200,000 iterations + random 16-byte salt)
      │
      ▼
AES-256-GCM Encryption Key
      │
      ▼
Encrypted Ciphertext + IV + Auth Tag
      │
      ▼
localStorage (never leaves the device)
```

**Key design decisions:**
- **No key escrow** — if you forget your passphrase, data cannot be recovered. This is a feature, not a bug.
- **Salt regenerated on every save** — prevents rainbow table attacks.
- **SHA-256 checksum** on decrypted data — detects tampering or corruption.
- **Authenticated encryption (GCM mode)** — detects any modification of the ciphertext.

---

## 🏛️ GDPR Compliance Map

| GDPR Requirement | Implementation |
|---|---|
| **Art. 6 — Lawful basis** | Explicit informed consent before any data processing |
| **Art. 9 — Health data** | Special category consent with granular checkboxes |
| **Art. 13 — Transparency** | Privacy policy modal with plain-language explanation |
| **Art. 15 — Right of access** | View and export all stored data at any time |
| **Art. 16 — Rectification** | Edit any field and re-save |
| **Art. 17 — Erasure** | Full deletion with localStorage clear |
| **Art. 20 — Portability** | JSON export in machine-readable format |
| **Art. 37 — DPO** | DPO contact placeholder (for institutional deployment) |

---

## 🚀 Quick Start

```bash
# Clone the repository
git clone https://github.com/YOUR_USERNAME/health-passport.git
cd health-passport

# Run with a local server (required for Web Crypto API)
npx http-server . -p 8080 -c-1

# Open in browser
open http://localhost:8080
```

> ⚠️ **Must be served over HTTP/HTTPS** — the Web Crypto API is unavailable on `file://` protocol for security reasons.

---

## 🗂️ Project Structure

```
health-passport/
├── index.html          # Single-file application (HTML + CSS + JS)
├── docs/
│   ├── SECURITY.md     # Security policy and threat model
│   ├── PRIVACY.md      # Privacy impact assessment
│   └── ARCHITECTURE.md # Technical design decisions
├── .github/
│   ├── workflows/
│   │   └── validate.yml  # CI: HTML validation on push
│   └── ISSUE_TEMPLATE/
│       ├── bug_report.md
│       └── feature_request.md
├── LICENSE
└── README.md
```

---

## 🛤️ Roadmap

- [x] **Phase 1 (MVP)** — Encrypted local storage, consent management, GDPR rights
- [ ] **Phase 2** — Optional encrypted cloud sync (zero-knowledge)
- [ ] **Phase 3** — Multi-language support (Arabic, French, German, Spanish)
- [ ] **Phase 4** — Verifiable health credentials (W3C VC standard)
- [ ] **Phase 5** — FHIR R4 export format for interoperability with health systems

---

## 🧑‍💻 About the Developer

Built by **Zainab** — a clinical research and operations professional with 10+ years in oncology at [Children's Cancer Hospital 57357](https://www.57357.org/) and the National Cancer Institute (Cairo).

This project sits at the intersection of my clinical background and my interest in **privacy-preserving health technology**. The threat model was informed by real experience handling sensitive patient data under institutional governance frameworks.

📫 [LinkedIn](#) · [Email](#)

---

## 📄 License

MIT — see [LICENSE](LICENSE) for details.

*Health Passport is a portfolio/educational project. It is not a certified medical device and should not be used as a substitute for professional medical record systems in clinical settings.*
