<div align="center">

# Privacy-First Checklist

**A practical, actionable checklist for building privacy-respecting software**

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Privacy](https://img.shields.io/badge/privacy-first-34d399)](#)

</div>

---

## Why this exists

Most privacy guides are either too theoretical or too long.  
This repository gives you a clear, copy-pasteable checklist you can actually use on real projects.

---

## Core Checklist

### 1. Secrets & Credentials
- [ ] Never hard-code API keys, tokens, passwords, or private URLs
- [ ] Use environment variables or a secrets manager
- [ ] Add `.env`, `*.pem`, `*.key`, `secrets/` to `.gitignore`
- [ ] Redact sensitive values in documentation and examples (`<YOUR_TOKEN>`, `example.com`)
- [ ] Rotate any credential that may have been exposed

### 2. Data Minimization
- [ ] Collect only the data that is strictly necessary
- [ ] Prefer anonymous or pseudonymous identifiers
- [ ] Do not log personal data (emails, IPs, full names, etc.) by default
- [ ] Provide clear retention limits and deletion paths

### 3. Network & Telemetry
- [ ] No analytics, tracking, or telemetry unless explicitly required and disclosed
- [ ] No silent external requests
- [ ] Prefer local-first or offline-capable design
- [ ] Document every external endpoint the software contacts

### 4. Defaults & Configuration
- [ ] Secure defaults (least privilege, encryption where sensible)
- [ ] No open CORS or overly permissive permissions
- [ ] Fail closed when configuration is missing or invalid

### 5. Repository Hygiene
- [ ] Strong `.gitignore` covering secrets, OS files, editor folders, and build artifacts
- [ ] `LICENSE` present
- [ ] `SECURITY.md` with clear reporting instructions
- [ ] No real personal data or production secrets in git history

### 6. Dependencies
- [ ] Prefer well-maintained, minimal-dependency libraries
- [ ] Run dependency audits regularly
- [ ] Pin versions for reproducibility

### 7. User-Facing Privacy
- [ ] Clear privacy statement when any data leaves the device
- [ ] Easy way for users to export or delete their data
- [ ] No dark patterns around consent

---

## Recommended Files for Every Project

```text
.gitignore
LICENSE
SECURITY.md
README.md          (with a Privacy section)
```

---

## Example `.gitignore` (starter)

```gitignore
# Secrets
.env
.env.*
*.pem
*.key
secrets/

# OS / Editor
.DS_Store
Thumbs.db
.vscode/
.idea/

# Dependencies & build
node_modules/
__pycache__/
*.pyc
.venv/
venv/
dist/
build/

# Logs
*.log
```

---

## Contributing

Improvements and additional checks are welcome via pull requests.  
Keep suggestions practical and actionable.

---

## License

MIT

---

<div align="center">

If this checklist helps you ship safer software, please give it a ⭐

</div>
