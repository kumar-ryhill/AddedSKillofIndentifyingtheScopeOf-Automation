# Automation Constraints and Blockers

This reference documents common technical and user-experience constraints that limit or prevent web automation.

## 1. Technical Blockers (Hard Constraints)

### CAPTCHA and Bot Detection
- **Reason**: Specifically designed to stop automated interaction.
- **Example**: Google reCAPTCHA, Cloudflare Turnstile, Geetest.
- **Automation Impact**: Requires expensive third-party solving services or human intervention. High risk of account lockout.

### Multi-Factor Authentication (MFA/2FA)
- **Reason**: Requires a physical device or external communication channel (SMS, Email, TOTP app).
- **Automation Impact**: Extremely difficult to automate without API access to the TOTP provider or an email/SMS gateway.

### Iframes from Cross-Domain Sources
- **Reason**: Browser security (Same-Origin Policy) prevents scripts from accessing content inside iframes from different domains.
- **Automation Impact**: Selectors cannot see inside cross-origin iframes unless specifically controlled via individual frame switching, which is often blocked.

### Shadow DOM (Closed)
- **Reason**: Encapsulated DOM trees that are hidden from the main document.
- **Automation Impact**: Standard query selectors cannot penetrate closed Shadow Roots.

### Canvas / WebGL / SVG-Heavy Graphics
- **Reason**: These render to a single bitmap or complex set of coordinates rather than standard HTML elements.
- **Automation Impact**: Cannot interact with "objects" inside a canvas using DOM selectors. Requires coordinate-based clicking or visual AI, which is flaky.

## 2. Dynamic and Behavioral Constraints

### Highly Dynamic/Streaming Content
- **Reason**: Elements appear and disappear or change identifiers rapidly based on unpredictable events.
- **Automation Impact**: Leads to "Stale Element Reference" errors or timing race conditions.

### Drag-and-Drop / Complex Gestures
- **Reason**: Interactions that rely on precise physical timing and sub-pixel movement.
- **Automation Impact**: Hard to replicate reliably across different screen resolutions and browser versions.

### Biometric Requirements
- **Reason**: Requires physical fingerprint or face ID.
- **Automation Impact**: Impossible to automate without low-level hardware virtualization/spoofing.

## 3. Compliance and Ethical Constraints

### Financial Transactions / Credit Card Data
- **Reason**: PCI DSS compliance and anti-fraud filters.
- **Automation Impact**: Frequent bot detection on payment gateways; automated credit card entry often triggers immediate "suspicious activity" flags.

### Sensitive PII (Personally Identifiable Information)
- **Reason**: Privacy laws and risk of data exposure.
- **Automation Impact**: Automation should be avoided for highly sensitive data unless explicitly approved and audited.
