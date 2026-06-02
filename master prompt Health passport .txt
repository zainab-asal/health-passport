# HEALTH PASSPORT MVP - MASTER DEVELOPMENT PROMPT

## Project Overview
You are developing a **Health Passport MVP application** — a secure, GDPR-compliant digital health data management tool targeting the EU market. The application empowers individuals to maintain encrypted, portable health information they control completely.

**Current Phase:** MVP with local encryption (Phase 1)
**Future Phase:** Cloud sync with authentication (Phase 2)

---

## CORE REQUIREMENTS

### Functional Requirements
1. **Encrypted Data Storage**
   - End-to-end encryption using AES-256-GCM
   - PBKDF2 key derivation (200,000+ iterations) from user passphrase
   - Client-side only encryption (user controls passphrase, we cannot decrypt)
   - Data integrity verification via SHA-256 checksums

2. **Health Information Fields** (all optional)
   - Full name
   - Date of birth
   - Blood type (dropdown)
   - Vaccination status (dropdown)
   - Allergies & medical conditions (textarea)
   - Emergency contact information

3. **User Actions**
   - Save: Encrypt and store data locally
   - Load: Decrypt and display saved data
   - Export: Download decrypted data as JSON file
   - Delete: Permanently remove stored data
   - Withdraw Consent: Complete data erasure + consent withdrawal

4. **GDPR Data Rights Implementation**
   - Right of Access (Art. 15): Download all personal data
   - Right to Rectification (Art. 16): Edit and update information
   - Right to Erasure (Art. 17): Complete data deletion
   - Right to Data Portability (Art. 20): Export in JSON format
   - Withdrawal of Consent: Revoke permission anytime
   - Audit Logging: Track all user actions with timestamps

5. **Consent Management**
   - Explicit, granular consent for each processing purpose
   - Separate checkboxes for: data processing, storage, and rights understanding
   - Consent records stored with timestamp and version
   - Privacy policy modal with full GDPR compliance information

### Technical Requirements

**Frontend Stack:**
- Vanilla JavaScript (no frameworks)
- Web Crypto API for all encryption/decryption
- localStorage for persistent client-side storage
- sessionStorage for session management
- Responsive design (mobile-first)
- Accessibility compliance (WCAG 2.1 AA)

**Security Standards:**
- Minimum passphrase length: 12 characters
- Passphrase strength checker (weak/medium/strong)
- Real-time validation feedback
- No passphrase storage anywhere
- HTTPS-only for production
- TLS 1.3 minimum for any cloud communication

**Browser Support:**
- Chrome 37+, Firefox 34+, Safari 11+, Edge 79+

### GDPR Compliance Requirements

**Legal Basis (GDPR Art. 6 & 9):**
- Primary: Explicit consent for special category health data (Art. 9)
- Secondary: Legitimate interest for security and system functionality

**Data Processing Documentation:**
- Purpose: Personal health record maintenance
- Categories of personal data clearly listed
- Security measures explicitly described
- Retention policy clearly stated
- Rights notifications prominent and accessible

**Technical Safeguards:**
- Zero-knowledge architecture (encrypted-at-rest, no server decryption)
- Audit trail of all user actions
- Data integrity checks
- Session management with timeouts
- Secure data deletion (overwrite, not just remove)

---

## ARCHITECTURE

### File Structure
### Storage Keys
- healthPassport_encrypted_ehp_v2 - Encrypted health data
- healthPassport_consent_ehp_v2 - Consent records
- healthPassport_audit_log_ehp_v2 - Activity audit trail
- healthPassport_sync_settings_ehp_v2 - Sync preferences

### CONFIG Object
```javascript
const CONFIG = {
  API_BASE_URL: 'https://api.healthpassport.example.com',
  PRIVACY_POLICY_VERSION: '2.0',
  DATA_RETENTION_DAYS: 365,
  SESSION_TIMEOUT_MINUTES: 30,
  MIN_PASSPHRASE_LENGTH: 12,
  PBKDF2_ITERATIONS: 200000,
  SUPPORTED_LANGUAGES: ['en', 'de', 'fr', 'es', 'it'],
};
```

---

## UX DESIGN PRINCIPLES

### Visual Hierarchy
1. Privacy & Consent Section (top) - Most critical, required
2. Health Information Section - Main data entry
3. Security Settings Section - Passphrase management
4. Action Buttons - Save, Load, Export, Delete
5. Data Rights Section - GDPR compliance tools
6. Status Messages - Contextual feedback

### Accessibility Features
- Semantic HTML (role, aria-label, aria-describedby)
- Color-blind friendly color palette
- High contrast support (prefers-contrast: high)
- Reduced motion support (prefers-reduced-motion: reduce)
- Keyboard navigation throughout
- Clear, descriptive button labels
- Form labels for all inputs
- Error messages in role="alert" with aria-live="polite"

### Responsive Design
- Desktop: 600px max-width centered
- Tablet: Full width with padding
- Mobile: Stacked layout, full-width buttons
- Touch-friendly button sizing (min 44x44px)

---

## PHASE 1 FEATURES (CURRENT MVP)

✅ Complete:
- Client-side encryption/decryption
- GDPR consent management
- Data export (portability)
- Data deletion (erasure)
- Audit logging
- Passphrase strength checking
- Privacy policy modal
- Responsive design
- Accessibility compliance

---

## PHASE 2 FEATURES (FUTURE - PLANNING)

When ready to implement:
1. Backend infrastructure (RESTful API with authentication)
2. Frontend authentication flow (OAuth2/JWT)
3. Sync status indicator (online/offline/syncing)
4. Offline-first architecture
5. Encrypted cloud storage (EU-based servers)
6. Data Processing Agreement (DPA)
7. Data Protection Impact Assessment (DPIA)

---

## TESTING STRATEGY

### Automated Testing (Playwright)
- Encryption/decryption functionality
- Data storage and retrieval
- Consent validation
- GDPR data rights (access, delete, export)
- Passphrase strength checking
- Error handling
- Offline/online transitions

### Manual Testing Checklist
- [ ] Save encrypted data successfully
- [ ] Load and decrypt data with correct passphrase
- [ ] Fail gracefully with wrong passphrase
- [ ] Export includes consent and audit log
- [ ] Delete removes all stored data
- [ ] Withdraw consent clears everything
- [ ] Audit log tracks all actions
- [ ] Mobile layout responsive
- [ ] Keyboard navigation functional
- [ ] Screen reader compatible

---

## CODE GUIDELINES

### Security Best Practices
- Never log sensitive data (passphrases, keys)
- Always verify user intent for destructive actions
- Rate-limit repeated decryption attempts
- Clear sensitive data from memory after use
- Validate all user inputs

### Error Handling
- User-friendly error messages
- Console logging for debugging
- Graceful degradation for unsupported features
- Clear indication of required vs optional fields

### Performance
- Encryption speed for various data sizes
- Decryption latency
- Storage limit handling
- UI responsiveness during crypto operations

---

## DEVELOPMENT WORKFLOW

### Quick Start Commands
```bash
# Setup
cd ~
mkdir health-passport-project
cd health-passport-project
npm init -y

# Create files
touch index.html test.html README.md

# Development
open -a TextEdit index.html
npx http-server . -p 8080 -c-1

# Testing (add later)
npm install --save-dev @playwright/test
```

### File Locations
- Development: ~/health-passport-project/index.html
- Testing: http://localhost:8080
- All data: localStorage only (Phase 1)

---

## DEPLOYMENT CHECKLIST

### Before Production
- [ ] Security audit of crypto implementation
- [ ] GDPR compliance legal review
- [ ] Privacy policy finalized and versioned
- [ ] DPO contact information added
- [ ] DPIA completed
- [ ] Performance testing at scale
- [ ] Accessibility audit (WCAG 2.1 AA)
- [ ] Cross-browser testing
- [ ] Mobile testing (iOS/Android)
- [ ] HTTPS-only deployment
- [ ] Security headers configured

### Post-Deployment
- [ ] Monitor for crypto failures
- [ ] Track usage patterns
- [ ] Collect user feedback
- [ ] Plan Phase 2 cloud sync

---

## EXAMPLE CLAUDE CODE REQUESTS

Use this prompt with Claude Code for:
- "Review the encryption implementation for security flaws"
- "Add support for multiple languages (EN, DE, FR, ES, IT)"
- "Generate comprehensive test suite with Playwright"
- "Create GDPR compliance checklist document"
- "Optimize performance for large health records"
- "Add biometric unlock support"
- "Create deployment guide for production"
- "Generate privacy policy template"

---

## CONTEXT FOR DEVELOPER

- You're building this as an MVP for learning and validation
- Phase 1 focuses on client-side security and GDPR compliance
- Future phases will add backend infrastructure
- Keep code modular for easy scaling
- Prioritize user privacy above all else
- Accessibility and usability are core features
- User control and transparency are paramount

---

## SUCCESS CRITERIA

✅ Users can securely store health information
✅ Data remains encrypted at all times
✅ GDPR rights are fully implemented and functional
✅ Application is accessible to diverse users
✅ Code is maintainable and well-documented
✅ Users have full control and transparency