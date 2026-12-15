# Security & Hardening

## Security Controls Implemented

1. **Secrets & Encryption at Rest**
   - `backend/setup.py` generates unique per-installation secrets (`RIS_SECRET_KEY`, `RIS_PASSWORD_PEPPER`, `RIS_OTP_PEPPER`, `RIS_CREDENTIALS_KEY`, `POSTGRES_PASSWORD`, and `RIS_BOOTSTRAP_ADMIN_PASSWORD`) from `backend/.env.example`.
   - ISP payment gateway keys and RouterOS API/RADIUS credentials are encrypted at rest with Fernet (`RIS_CREDENTIALS_KEY`) and never returned by list/status APIs.
2. **Authentication, Sessions & Rate Limiting**
   - Passwords hashed with PBKDF2-HMAC-SHA256 (310,000 iterations) + server-side pepper; minimum 12 characters.
   - Server-side `auth_sessions` table with SHA-256 hashed session IDs, HttpOnly/Lax/Secure cookies, and automatic revocation of other sessions on password change.
   - Sliding-window rate limiting on `/api/auth/login`, `/api/public/portal/{slug}/purchase`, and `/api/public/portal/{slug}/redeem-voucher`.
   - Suspended ISP workspaces are rejected at login before session creation.
3. **Request & Input Hardening**
   - CSRF token verification (`X-CSRF-Token`) on all mutating endpoints.
   - Security headers middleware including `Content-Security-Policy`, `X-Content-Type-Options: nosniff`, `X-Frame-Options: DENY`, `Referrer-Policy`, `Permissions-Policy`, and `Cache-Control: no-store` on `/api/*`.
   - SSRF protection blocking loopback, link-local (`169.254.0.0/16`), multicast, and unspecified RouterOS host targets.
   - Host header validation in `public_base_url()` against `RIS_ALLOWED_ORIGINS` / `PUBLIC_BASE_URL`.
   - Atomic conditional updates (`rowcount == 1`) preventing TOCTOU double-redemption on vouchers and trial checkouts.
   - Exact `Decimal` amount verification and safe JSON parsing on payment webhooks.

## Automated Verification

The backend test suite (`pytest -q`) includes **35 automated tests** covering onboarding, OTP enforcement, CSRF, tenant isolation, encrypted credentials, SaaS plan limits, idempotent payment settlement, RouterOS/RADIUS mocks, and security regression tests.
