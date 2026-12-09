# Citrix Product Updates
*Last 24 hours — 2026-12-09*

## Citrix

### Citrix Licensing — License Server 11.17.2 build 57100 (Dec 8, 2026)
- **Newer Apache and OpenSSL:** The License Server now ships with Apache HTTP Server 2.4.71 and OpenSSL 1.1.1zj, so it picks up the security fixes in both components. Admins should upgrade from earlier 11.17.2 builds. ([What's new](https://docs.citrix.com/us/en/licensing/current-release/whats-new.html#what%27s-new-in-the-license-server-version-11.17.2-build-57100), [Document history](https://docs.citrix.com/us/en/licensing/current-release/document-history.html))

### XenMobile Server — 10.16 Rolling Patch 10 (Dec 8, 2026)
- **Support for Apple's VPP v2 API:** XenMobile Server can now connect to Apple's Volume Purchase Program through the newer Apps and Books for Organizations (v2) API. Apple is retiring the v1 API, and calls to it will fail from April 2027. ([Release notes](https://docs.citrix.com/us/en/xenmobile/server/release-notes/release-notes-10-16/release-notes-10-16-rolling-patch-10.html#what%27s-new))
- **Fixed: VPP licenses for free apps stopped syncing:** Apple stopped tracking licenses for free apps, which caused VPP app pushes to fail or stop being silent. This is now fixed. ([Release notes](https://docs.citrix.com/us/en/xenmobile/server/release-notes/release-notes-10-16/release-notes-10-16-rolling-patch-10.html#fixed-issues))
- **Fixed: Policy validation for bundle IDs and SSIDs:** The App Settings (Declarative) policy now accepts iOS bundle IDs that aren't in reverse-DNS format, such as FortiToken-Mobile. The Windows Network policy now accepts SSIDs that contain periods. ([Release notes](https://docs.citrix.com/us/en/xenmobile/server/release-notes/release-notes-10-16/release-notes-10-16-rolling-patch-10.html#fixed-issues))
- **Fixed: "No license" error in Secure Hub:** Secure Hub no longer shows a "No license" error when the sync with the License Server times out. ([Release notes](https://docs.citrix.com/us/en/xenmobile/server/release-notes/release-notes-10-16/release-notes-10-16-rolling-patch-10.html#fixed-issues))

## XenServer

### XenServer 9 — Early Access update (Dec 8, 2026)
- **Oracle Linux 9 and 10 guest templates:** New VM templates for Oracle Linux 9 and Oracle Linux 10 are now available. ([Early Access updates](https://docs.xenserver.com/us/en/xenserver/9/whats-new/early-access.html#dec-8,-2026))
- **Better handling of read-only SAN LUNs:** Hosts handle SAN LUNs more reliably when the LUNs switch into or out of a read-only state. ([Early Access updates](https://docs.xenserver.com/us/en/xenserver/9/whats-new/early-access.html#dec-8,-2026))
- **Newer Broadcom storage drivers:** mpt3sas moves to 59.00.00.00 and broadcom-mpi3mr moves to 8.19.1.0.0. ([Early Access updates](https://docs.xenserver.com/us/en/xenserver/9/whats-new/early-access.html#dec-8,-2026))
- **Telemetry changes:** The telemetry data that hosts collect has been updated. The Data governance page has the details. ([Early Access updates](https://docs.xenserver.com/us/en/xenserver/9/whats-new/early-access.html#dec-8,-2026))
- **Storage and migration fixes:** This update fixes a rare storage coalesce problem that could lead to data loss, LVM SRs that didn't recover after a path dropped, and multipath SRs that sometimes failed to attach. It also fixes host evacuations that never finished, cross-pool migration of VMs whose disks have tags, and failed restores of VM metadata from backup tools. ([Early Access updates](https://docs.xenserver.com/us/en/xenserver/9/whats-new/early-access.html#dec-8,-2026))
- **Clustering and networking fixes:** Enabling clustering on a host after a clustered pool restarts no longer stalls and then fails. On hosts with many NICs, or whose host name doesn't resolve, the network service now starts quickly. ([Early Access updates](https://docs.xenserver.com/us/en/xenserver/9/whats-new/early-access.html#dec-8,-2026))

### XenServer 8.4 — Normal update (Dec 8, 2026)
- **Telemetry changes:** The telemetry data that hosts collect has been updated. The Data governance page has the details. ([Normal updates](https://docs.xenserver.com/us/en/xenserver/8/whats-new/normal.html#dec-8,-2026))
- **HA and evacuation fixes:** If HA is disabled while a fenced host is down, the HA statefile and metadata VDIs no longer stay attached to that host when it restarts. Host evacuation no longer fails with NOT_ENOUGH_MEMORY in pools that have hosts on mixed versions, and no longer stalls before all VMs have been migrated. ([Normal updates](https://docs.xenserver.com/us/en/xenserver/8/whats-new/normal.html#dec-8,-2026))
- **Migration, backup and storage fixes:** Cross-pool migration of VMs whose disks have tags now works. Restores of VM metadata from backup tools no longer fail, and a rare persistent "VDI is not available" error after a crash is fixed. ([Normal updates](https://docs.xenserver.com/us/en/xenserver/8/whats-new/normal.html#dec-8,-2026))

---

<sub>
Window: 2026-12-08 ~02:20 UTC → 2026-12-09 ~02:15 UTC · Sources: per-product sitemaps of <a href="https://docs.citrix.com/sitemap.xml">docs.citrix.com</a>, <a href="https://docs.netscaler.com/sitemap.xml">docs.netscaler.com</a> and <a href="https://docs.xenserver.com/sitemap.xml">docs.xenserver.com</a> (37,884 pages; 4,197 with lastmod 2026-12-08), plus the What's New and release-note pages of the products affected<br>
Republished without new entries: Citrix Experience Insights (all versions; the newest entry, uberAgent 8.1, was reported in August), Citrix Cloud Government (newest entry September 2023), XenServer WLB 2026.1.1, Conversion Manager 2026.2.0 and SDK 26.22.0 (all from November). No page on docs.netscaler.com changed in the window.
</sub>
