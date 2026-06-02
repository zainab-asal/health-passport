# Security Policy

## Supported Versions

| Version | Supported |
|---------|-----------|
| 1.x (MVP) | ✅ Active |

## Threat Model

Health Passport is designed around the following threat model:

### In Scope (Protected Against)
| Threat | Mitigation |
|--------|-----------|
| **Device theft** | AES-256-GCM encryption at rest — data is unreadable without passphrase |
| **Malicious browser extension** | Data in localStorage is encrypted; plaintext never persists |
| **Shoulder surfing** | Session data cleared on tab close (future: auto-lock) |
| **Ciphertext tampering** | GCM authentication tag detects any modification |
| **Rainbow table / dictionary attacks** | PBKDF2 with 200,000 iterations + random 16-byte salt |
| **Data corruption** | SHA-256 checksum on decrypted payload |

### Out of Scope (Not Protected Against)
| Threat | Reason |
|--------|--------|
| **Compromised browser** | If the browser itself is malicious, no client-side app is safe |
| **Physical access + passphrase known** | Social engineering / rubber hose attack is out of scope |
| **OS-level keylogger** | System-level compromise is out of scope for a web app |

### Assumptions
- The device is trusted (user-owned)
- The browser is unmodified
- The user keeps their passphrase secret

## Reporting a Vulnerability

If you discover a security vulnerability, please **do not open a public issue**.

Instead, email: `security@[your-domain].com` (or use GitHub's private vulnerability reporting)

Please include:
- Description of the vulnerability
- Steps to reproduce
- Potential impact
- Suggested fix (if any)

We will respond within 48 hours and aim to release a fix within 7 days for critical issues.

## Cryptographic Choices

### Why AES-256-GCM?
- Industry standard for authenticated symmetric encryption
- Native browser support via Web Crypto API (no third-party crypto library needed)
- GCM mode provides both confidentiality and integrity in one pass

### Why PBKDF2 over Argon2?
- Web Crypto API has native PBKDF2 support; Argon2 requires a WASM library (dependency risk)
- 200,000 iterations with SHA-256 provides strong resistance to brute-force on modern hardware
- Future versions may add Argon2id via WebAssembly

### Why not bcrypt/scrypt?
- Not available natively in Web Crypto API
- Avoiding third-party cryptography libraries reduces supply chain attack surface
