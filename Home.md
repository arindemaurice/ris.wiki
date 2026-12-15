# RIS — Reliable Internet Solutions Wiki

**RIS is a commercial, multi-tenant SaaS platform for independent internet service providers (ISPs), WISPs, and hotspot/PPPoE operators.** It provides a unified cloud control plane for subscriber billing, mobile-money collections, voucher distribution, branded captive portals, MikroTik/RADIUS network orchestration, and reseller operations.

---

## Project Objective

RIS replaces fragmented spreadsheets, manual router edits, and disconnected billing scripts with a single, security-first ISP operating system:

- **Automated Revenue & Mobile-Money Collections:** Prepaid/postpaid billing, recurring invoicing, voucher batching, and instant mobile-money/card checkout (Flutterwave, MTN MoMo, and extensible regional gateways) with idempotent, server-verified settlement.
- **Zero-Touch Network & Captive Portal Orchestration:** Branded Wi-Fi captive portals, automated MikroTik RouterOS API-SSL integration, FreeRADIUS SQL provisioning, live session visibility, and policy-driven expiry/suspension.
- **Multi-Tenant SaaS & Reseller Scale:** Isolated ISP workspaces with role-based staff permissions, agent/reseller commission tracking, a customer self-service portal, and a built-in SaaS subscription engine.
- **Security-First Engineering:** Fernet-encrypted tenant credentials, dual-channel OTP onboarding, CSRF/CSP/rate-limit defenses, SSRF host validation, and a clear path to PostgreSQL Row-Level Security (RLS).

---

## Wiki Navigation

- [[Captive Portal & UI Walkthrough|Captive-Portal-and-Walkthrough]] — Visual clips and end-to-end product walkthrough
- [[Product & Engineering Roadmap|Roadmap]] — Phased roadmap from security hardening to full production certification
- [[Security & Hardening|Security-and-Hardening]] — Security architecture, audited vulnerabilities, and deployment checklist

---

## Quick Preview

![RIS Public Homepage](assets/01-public-homepage.png)

![RIS ISP Business Overview](assets/03-isp-dashboard.png)
