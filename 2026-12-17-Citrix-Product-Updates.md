# Citrix Product Updates
*Last 24 hours — 2026-12-17*

## Citrix

### Citrix Virtual Apps and Desktops — 2607 LTSR Cumulative Update 1 (Dec 16, 2026)
- **2607 LTSR CU1 released:** First cumulative update for the 2607 LTSR. It has no new features but fixes more than 35 issues found since the initial release, and updates 15 baseline components, including the VDAs, Delivery Controller, Studio, Director, StoreFront, Profile Management, Session Recording and FAS. Citrix recommends updating all LTSR components in a deployment to CU1. ([What's new](https://docs.citrix.com/us/en/citrix-virtual-apps-desktops/2607-ltsr/whats-new/cumulative-update-1.html))
- **Local Host Cache visibility tool:** A new tool comes with the CU1 Delivery Controller. It lets admins query the LHC broker directly and run basic checks against it, and the documentation includes a step-by-step guide. ([Fixed issues](https://docs.citrix.com/us/en/citrix-virtual-apps-desktops/2607-ltsr/whats-new/cumulative-update-1/fixed-issues.html))
- **MCS fixes for Windows Server 2025 and VMware:** CU1 fixes several Machine Creation Services problems. These include lost MAK activation and black screens on Windows Server 2025 VDAs, lost network connectivity after a PCI slot change with vmx-21 hardware on VMware, and New-ProvVM being blocked by unrelated VM tasks. ([Fixed issues](https://docs.citrix.com/us/en/citrix-virtual-apps-desktops/2607-ltsr/whats-new/cumulative-update-1/fixed-issues.html))

### Linux Virtual Delivery Agent — 2607 LTSR CU1 (Dec 16, 2026)
- **2607 LTSR CU1 released:** This update has only fixes, no new features. Most of the fixes are for smart card, FIDO2/YubiKey redirection and FAS reconnect problems, plus an issue where non-domain-joined multi-session VDAs could give users a new, empty local profile. ([What's new](https://docs.citrix.com/us/en/linux-virtual-delivery-agent/2607-ltsr/whats-new/cumulative-update-1.html), [Fixed issues](https://docs.citrix.com/us/en/linux-virtual-delivery-agent/2607-ltsr/whats-new/cumulative-update-1/fixed-issues.html))

### Profile Management — 2607 LTSR CU1 (Dec 16, 2026)
- **2607 LTSR CU1 released:** This update fixes seven issues reported since the 2607 LTSR initial release (version 26.7.1100.65). ([What's new](https://docs.citrix.com/us/en/profile-management/2607-ltsr/whats-new/cumulative-update-1.html), [Fixed issues](https://docs.citrix.com/us/en/profile-management/2607-ltsr/whats-new/cumulative-update-1/fixed-issues.html))

### Citrix Provisioning — 2607 LTSR CU1 (Dec 16, 2026)
- **2607 LTSR CU1 released:** This update has no new features and fixes six issues reported since the 2607 LTSR initial release. ([What's new](https://docs.citrix.com/us/en/provisioning/2607-ltsr/whats-new/cumulative-update-1.html), [Fixed issues](https://docs.citrix.com/us/en/provisioning/2607-ltsr/whats-new/cumulative-update-1/fixed-issues.html))

### Session Recording — 2607 LTSR CU1 (Dec 16, 2026)
- **2607 LTSR CU1 released:** This update has a single fix: upgrading the Session Recording server no longer fails when its databases are hosted on Azure SQL with Microsoft Entra ID authentication. ([What's new](https://docs.citrix.com/us/en/session-recording/2607-ltsr/whats-new/cumulative-update-1.html), [Fixed issues](https://docs.citrix.com/us/en/session-recording/2607-ltsr/whats-new/cumulative-update-1/fixed-issues.html))

### Citrix SecurAccess ZTNA (formerly Secure Private Access) service — 16 December 2026
- **Policy modeling for browser policies:** On tenants that use Chrome Enterprise Premium (CEP), admins can now simulate which CEP browser policies apply to a given user under specific conditions. This makes it easier to check policies before they are enforced. ([What's new](https://docs.citrix.com/us/en/citrix-secure-private-access/service/whats-new.html))
- **CEP integration on Android and iOS (preview):** The Chrome Enterprise Premium integration now extends to Chrome on Android and iOS. This preview doesn't support device posture checks, and on Android it doesn't support OIDC single sign-on with Citrix Identity. ([What's new](https://docs.citrix.com/us/en/citrix-secure-private-access/service/whats-new.html))
- **DTLS 1.2 support:** The SecurAccess ZTNA service now supports DTLS 1.2. ([What's new](https://docs.citrix.com/us/en/citrix-secure-private-access/service/whats-new.html))

## XenServer

### XenServer 9 — Dec 16, 2026 update
- **Security update:** This update includes security fixes for 21 upstream CVEs (see the linked Security Bulletin) and updates Xen to v4.21.3. ([What's new](https://docs.xenserver.com/us/en/xenserver/9/whats-new/normal.html))
- **New guest templates and driver updates:** This update adds guest templates for Oracle Linux 9 and Oracle Linux 10, handles SAN LUNs that switch in and out of read-only state better, and updates the mpt3sas (59.00.00.00) and broadcom-mpi3mr (8.19.1.0.0) drivers. ([What's new](https://docs.xenserver.com/us/en/xenserver/9/whats-new/normal.html))
- **Storage and pool fixes:** This update fixes a rare coalesce relink issue that could cause data loss, possible data corruption on suspend/resume when a GFS2 SR is used, host evacuations that never finish, delays enabling clustering after a pool restart, and multipath SR attach failures. ([What's new](https://docs.xenserver.com/us/en/xenserver/9/whats-new/normal.html))

### XenServer 8 — Dec 16, 2026 update
- **Security update:** This update includes security fixes for the same 21 upstream CVEs as XenServer 9. Admins should apply it from the Normal or Early Access update channel. ([What's new](https://docs.xenserver.com/us/en/xenserver/8/whats-new/normal.html), [Early Access](https://docs.xenserver.com/us/en/xenserver/8/whats-new/early-access.html))

---

<sub>
Window: 2026-12-16 ~02:10 UTC → 2026-12-17 ~02:10 UTC · Sources: per-product sitemaps of <a href="https://docs.citrix.com/sitemap.xml">docs.citrix.com</a>, <a href="https://docs.netscaler.com/sitemap.xml">docs.netscaler.com</a> and <a href="https://docs.xenserver.com/sitemap.xml">docs.xenserver.com</a> (42,398 pages; 2,231 with lastmod 2026-12-16/17), plus 100 changed What's New, release-note and document-history pages checked for entries dated Dec 16–17, 2026<br>
NetScaler: the NetScaler Console service release notes were republished, but their newest entry is dated Dec 10, 2026. No other NetScaler What's New page changed.
</sub>
