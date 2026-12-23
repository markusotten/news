# Citrix Product Updates
*Last 24 hours — 2026-12-23*

## XenServer

### XenServer 9 — Early Access update (Dec 22, 2026)
- **Python update:** Python on the host is updated to 3.11.18. ([What's new](https://docs.xenserver.com/us/en/xenserver/9/whats-new/early-access.html#dec-22,-2026))
- **Newer Broadcom network driver:** The broadcom-bnxt-en driver moves to 1.10.3_239.1.177.0. ([What's new](https://docs.xenserver.com/us/en/xenserver/9/whats-new/early-access.html#dec-22,-2026))
- **Fixed: LVM commands hanging:** LVM commands for other devices could hang when all paths under a multipath device were lost. The same fix reached XenServer 8.4 Early Access on Dec 21. ([What's new](https://docs.xenserver.com/us/en/xenserver/9/whats-new/early-access.html#dec-22,-2026))
- **Fixed: VDI removal blocked:** Under rare conditions, a garbage collection journal was not cleared, which prevented VDIs from being removed. This fix is also in the Dec 21 update for XenServer 8.4 Early Access. ([What's new](https://docs.xenserver.com/us/en/xenserver/9/whats-new/early-access.html#dec-22,-2026))
- **Fixed: wrong SSH status in xsconsole:** The host console could show the wrong status for the SSH service. ([What's new](https://docs.xenserver.com/us/en/xenserver/9/whats-new/early-access.html#dec-22,-2026))
- **Fixed: SNMP daemon crash:** The SNMP daemon could crash with a segmentation fault while it was being stopped. ([What's new](https://docs.xenserver.com/us/en/xenserver/9/whats-new/early-access.html#dec-22,-2026))
- **Fixed: LLDP left disabled:** Because of a race condition, turning LLDP off and on again could leave it disabled. ([What's new](https://docs.xenserver.com/us/en/xenserver/9/whats-new/early-access.html#dec-22,-2026))

---

<sub>
Window: 2026-12-22 ~02:10 UTC → 2026-12-23 ~02:10 UTC · Sources: per-product sitemaps of <a href="https://docs.citrix.com/sitemap.xml">docs.citrix.com</a>, <a href="https://docs.netscaler.com/sitemap.xml">docs.netscaler.com</a> and <a href="https://docs.xenserver.com/sitemap.xml">docs.xenserver.com</a> (42,407 pages; 4,163 with lastmod 2026-12-22), plus the changed What's New, release-note and document-history pages, the What's New pages in the product catalog and the per-platform Workspace app pages.<br>
Republished without new dated entries: Citrix DaaS (newest entry Dec 15), Citrix Virtual Apps and Desktops (2603, 2402/2507/2607 LTSR), Citrix SecurAccess ZTNA service (newest entry Dec 16) and hybrid (newest entry Oct 27), Unicon eLux Scout (UniconOS 2611.2 reported 2026-12-22), NetScaler Gateway and BLX, XenServer 9 Normal channel (newest entry Dec 16), WLB, Conversion Manager and SDK 26.22.0.<br>
<a href="https://docs.citrix.com/us/en/citrix-workspace-app-for-windows/2701/whats-new.html">Citrix Workspace app for Windows 2701</a> (Dec 15) was also republished on Dec 22. Its entries are undated, so small additions to that page can't be ruled out.
</sub>
