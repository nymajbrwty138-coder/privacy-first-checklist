# Full Privacy-First Checklist (Detailed)

## Secrets Management
- [ ] No secrets in source code
- [ ] No secrets in commit history
- [ ] Secrets loaded from environment or secret store
- [ ] Placeholders used in all public examples
- [ ] Pre-commit hooks or secret scanning recommended

## Data Handling
- [ ] Inventory of all personal or sensitive data processed
- [ ] Legal basis or clear justification for each data type (when applicable)
- [ ] Data retention policy defined
- [ ] Deletion / export path implemented where relevant

## Logging & Monitoring
- [ ] Logs do not contain passwords, tokens, or full personal identifiers
- [ ] Log levels configurable
- [ ] Sensitive fields redacted by default

## Third-Party Services
- [ ] Every external service documented
- [ ] Data shared with third parties minimized and disclosed
- [ ] Prefer self-hosted or privacy-respecting alternatives when possible

## Frontend / Client-Side
- [ ] No unnecessary third-party scripts
- [ ] Local storage / IndexedDB used carefully and documented
- [ ] Clear user control over stored data

## Backend / Server
- [ ] Authentication and authorization enforced
- [ ] Rate limiting and input validation present
- [ ] Error messages do not leak internal details

## Open Source Specific
- [ ] CONTRIBUTING.md and CODE_OF_CONDUCT.md (optional but recommended)
- [ ] Clear security reporting channel
- [ ] No real production credentials in issues, PRs, or docs
