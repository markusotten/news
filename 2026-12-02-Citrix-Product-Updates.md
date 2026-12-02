# Citrix Product Updates
*Last 24 hours — 2026-12-02*

## Citrix

### Citrix ITSM Adapter service
- **Support for ServiceNow Brazil (Dec 2, 2026):** The ITSM Adapter service and its ServiceNow connector plug-in are now supported on the ServiceNow Brazil release, so customers can upgrade their ServiceNow instance without losing the Citrix integration. ([What's new](https://docs.citrix.com/us/en/citrix-itsm-adapter-service/whats-new.html), [Document history](https://docs.citrix.com/us/en/citrix-itsm-adapter-service/document-history.html))

### Mobile Productivity Apps (Secure Hub)
- **Early Adopter Release of Secure Hub for Android 26.11.0 (Dec 1, 2026):** A preview build of the next Secure Hub for Android is out for early adopters. The EAR page does not list its features yet. ([Document history](https://docs.citrix.com/us/en/mobile-productivity-apps/document-history.html), [Early Adopter Release](https://docs.citrix.com/us/en/mobile-productivity-apps/early-adopter-release.html))

## NetScaler

### NetScaler Console service
- **Improved CVE Insights and Security Advisory settings (Dec 1, 2026):** The CVE Detected column now shows a count per severity. Clicking it opens a side panel with each CVE's ID, severity, CVSS score and description, plus any virtual patches applied. The Security Advisory Settings page now explains each option and links to the docs. ([What's new](https://docs.netscaler.com/us/en/netscaler-console-service/release-notes/whats-new.html))
- **Announcements in NetScaler Console (Dec 1, 2026):** A new Announcements feature sends security notices, new-feature news and deprecation notices to administrators in the Console GUI and by email. It works alongside existing Citrix notification subscriptions and does not replace them. ([What's new](https://docs.netscaler.com/us/en/netscaler-console-service/release-notes/whats-new.html))
- **Deprecation of Console Advisory Connect and low-touch onboarding (Dec 1, 2026):** Both ways of connecting NetScaler instances are being deprecated. To keep using NetScaler Console, customers need a Citrix Cloud account and must add their instances in NetScaler Console directly. ([What's new](https://docs.netscaler.com/us/en/netscaler-console-service/release-notes/whats-new.html))
- **Fixed: WAF signatures and partition certificates (Dec 1, 2026):** WAF signatures applied from the Recommendation Scanner could fail silently while Console marked them as applied, which broke the next Security Checks deployment. SSL certificate installs on an admin partition could fail pre-checks because Console validated against the default partition. Both are fixed. ([What's new](https://docs.netscaler.com/us/en/netscaler-console-service/release-notes/whats-new.html))

## XenServer

### XenServer 9
- **Normal channel update: LLDP support and newer storage drivers (Dec 1, 2026):** XenServer 9 hosts can now use Link Layer Discovery Protocol (LLDP) to find neighboring network devices. The update also brings newer Broadcom storage drivers: mpi3mr 8.19.0.11.0, mpt3sas 58.255.09.00 and megaraid_sas 07.739.07.00. ([Normal updates](https://docs.xenserver.com/us/en/xenserver/9/whats-new/normal.html))

### XenServer 8.4
- **Early Access update: reliability fixes and telemetry changes (Dec 1, 2026):** Fixes host evacuation that could stall, or fail with NOT_ENOUGH_MEMORY in mixed-version pools. Also fixes HA statefile and metadata VDIs left attached to a fenced host after it restarts, cross-pool migration of VMs with tagged disks, VM metadata restore failures in backup tools, and a "VDI is not available" error that could persist after a crash. The telemetry XenServer collects has also changed. ([Early Access updates](https://docs.xenserver.com/us/en/xenserver/8/whats-new/early-access.html))

---

<sub>
Window: 2026-12-01 ~02:25 UTC → 2026-12-02 ~02:40 UTC · Sources: 84 per-product sitemaps of <a href="https://docs.citrix.com/sitemap.xml">docs.citrix.com</a>, <a href="https://docs.netscaler.com/sitemap.xml">docs.netscaler.com</a> and <a href="https://docs.xenserver.com/sitemap.xml">docs.xenserver.com</a> (39,257 pages; 4,850 with lastmod 2026-12-01/02), plus the 61 What's New, release-notes and document-history pages among them<br>
Republished without new entries: Citrix DaaS, Citrix Virtual Apps and Desktops (current release and LTSRs), Citrix Cloud, Cloud Government/Japan, Secure Hub, NetScaler Gateway, XenCenter, WLB, Conversion Manager and SDK.
</sub>
