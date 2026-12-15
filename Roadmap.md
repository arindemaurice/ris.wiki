# RIS Product & Engineering Roadmap

**Repository:** https://github.com/arindemaurice/ris  
**Issue Tracker:** https://github.com/arindemaurice/ris/issues

---

## Phase 1 — Foundation & Security Hardening (Completed)
- Unified public site, platform-admin console (`/super-admin`), ISP workspace, and customer portal (`/portal/{slug}`).
- SQLite local mode and PostgreSQL-compatible connection layer with Docker Compose (`db`, `ris`, `worker`).
- First-run secret generation (`setup.py` + `backend/.env.example`) and Fernet encryption at rest for ISP payment and router credentials.
- Dual-channel email + SMS OTP verification for ISP and customer onboarding.
- Idempotent payment settlement (`settle_customer_payment`) with unique subscription-per-payment constraint.
- Security hardening pass (Issues #5–#11):
  - Restored `backend/.env.example` (#5)
  - Sliding-window rate limiting on login and public portal endpoints (#6)
  - Atomic TOCTOU guards on voucher redemption and trial checkout confirmation (#7)
  - Host header validation in `public_base_url()` (#8)
  - SSRF host validation for RouterOS host registration (#9)
  - Strict input validation on package updates and tenant custom domains (#10)
  - Safe webhook JSON parsing, exact `Decimal` amount comparison, `Content-Security-Policy` headers, and suspended-tenant login rejection (#11)

---

## Phase 2 — Database Isolation & Schema Governance (Issue #12)
- PostgreSQL Row-Level Security (RLS) policies enforced by `tenant_id`.
- Alembic versioned database migrations.
- Verified SQLite-to-PostgreSQL data migration CLI.
- Least-privilege database roles (`ris_app`, `freeradius`, `backup`) and encrypted PITR backup/restore drills.

---

## Phase 3 — Live Payment Certification & Finance Operations (Issue #13)
- End-to-end sandbox-to-live merchant certification for Flutterwave and MTN MoMo Collections.
- Live Airtel Money Uganda collection adapter against approved API contract.
- Live mobile-money/card checkout from the public captive portal (`/portal/{slug}`).
- Refunds, reversals, chargebacks, durable webhook retry queue, and accounting exports.

---

## Phase 4 — Network Automation & FreeRADIUS Accounting (Issue #14)
- Lab-verified RouterOS 7 Hotspot & PPPoE subscriber provisioning and live session disconnect.
- FreeRADIUS `radacct` accounting ingestion for combined upload/download usage dashboards.
- RADIUS CoA/Disconnect sender with retry and acknowledgement.
- Live voucher authentication, QR/printable batch export, and agent commission settlement.

---

## Phase 5 — SaaS Scale, Access Governance & Observability
- Staff invitations, granular RBAC permission matrix, MFA, and self-service password recovery.
- Automated DNS verification and TLS provisioning for ISP custom portal domains.
- Redis + durable task queue with distributed locks, centralized logs/metrics/traces, and alerting.
- Independent OWASP ASVS security review, SAST/DAST, load testing, and penetration testing.
