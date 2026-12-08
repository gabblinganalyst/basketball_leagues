# Security Policy

## Scope
This repository covers the curated men's professional basketball league directory (`README.md`), per-league team metadata (`teams/*.md`), and published daily recap Markdown updates (`daily_updates/`).

## Secrets & Sensitive Data
- Never commit API keys, OAuth tokens (`token_slides.json`), `credentials.json`, private keys, or `.env` files.
- Never commit raw scraped HTML caches (`01_references/*.html`), unauthorized third-party datasets, or restricted files.

## Reporting a Vulnerability
1. Do not disclose publicly.
2. Contact `gabblinganalyst` privately at `gabblinganalyst@gmail.com` with affected files/commits, impact, and remediation notes.
3. Rotate/revoke any exposed credential immediately before rewriting git history.

## Supported Versions
Latest commit on `main`.
