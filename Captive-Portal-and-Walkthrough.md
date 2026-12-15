# Captive Portal & UI Walkthrough

Visual clips captured from a live local RIS v1.0.0 instance (`http://127.0.0.1:8000`).

---

## 1. Public SaaS Homepage

The public landing page introduces the RIS multi-tenant platform, core capabilities, onboarding flow, and security posture without exposing private ISP package pricing.

![RIS Public Homepage](assets/01-public-homepage.png)

---

## 2. ISP Workspace Registration & Dual-Channel OTP

ISPs self-register with a unique workspace slug, strong password (12+ characters), and dual-channel email + SMS OTP verification.

![ISP Workspace Registration](assets/02-isp-registration.png)

---

## 3. ISP Business Overview Dashboard

Each ISP operates in an isolated workspace showing active customers, active packages, collected revenue, unused vouchers, and recent transactions.

![ISP Business Overview Dashboard](assets/03-isp-dashboard.png)

---

## 4. Internet Packages (Hotspot & PPPoE)

ISPs configure prepaid/postpaid packages with price, validity hours, data caps, upload/download speeds, and device limits.

![Internet Packages](assets/04-internet-packages.png)

---

## 5. Captive Portal Designer

Workspace owners and admins customize their branded Wi-Fi landing page (headline, welcome message, brand colours, footer, package visibility, and voucher redemption) with a live preview.

![Captive Portal Designer](assets/05-captive-portal-designer.png)

---

## 6. Public Customer Captive Portal (`/portal/{workspace-slug}`)

End-users connecting to the ISP's hotspot see the branded portal, browse active hotspot packages, complete checkout, or redeem a one-time voucher.

![Public Customer Portal](assets/06-public-customer-portal.png)
