# Citrix Product Updates
*Last 24 hours — 2026-12-01*

## Citrix

### Citrix SecurSpaces
- **2026.9.11 – Default Region can no longer be deleted (Nov 30, 2026):** The console no longer offers a delete action for Default Region, and the API refuses to remove it. Platform image tests, image builds and TLS certificate tasks depend on this region, so deleting it used to break them. Automation that cleans up regions should skip region ID 1. ([What's new](https://docs.citrix.com/us/en/securspaces/release-notes/whats-new.html), [Fixed issues](https://docs.citrix.com/us/en/securspaces/release-notes/fixed-issues.html))
- **2026.9.11 – Updated image-build tooling (security fix, Nov 30, 2026):** The sidecar used to build workspace images had dependencies with known vulnerabilities. It now ships BuildKit 0.35.1 on a newer base image. ([Fixed issues](https://docs.citrix.com/us/en/securspaces/release-notes/fixed-issues.html))
- **2026.9.11 – Bitbucket Cloud, People page and template fixes (Nov 30, 2026):** Valid Bitbucket Cloud connections no longer fail the OAuth permission check for a missing pull-request scope. The People page now shows current members and group-based roles. Workspaces created from a template or copied from another workspace now keep their custom access items. ([Fixed issues](https://docs.citrix.com/us/en/securspaces/release-notes/fixed-issues.html))
- **Tab completion in the installer CLI (first seen 2026-11-30):** The interactive `sds-cli` prompt can now complete command names and long flags with Tab, and keeps a command history for the session. Flag values and file paths are not completed. ([What's new](https://docs.citrix.com/us/en/securspaces/release-notes/whats-new.html))
- **Azure DevOps access after upgrade (first seen 2026-11-30):** New Azure DevOps imports turn old organization URLs into dev.azure.com and ssh.dev.azure.com, so they work with the platform's repository credentials. Microsoft Entra ID connections now ask for offline_access so tokens can be refreshed; users with an older connection must sign out and sign in once after the upgrade. Repositories imported earlier from old hosts must be imported again. ([What's new](https://docs.citrix.com/us/en/securspaces/release-notes/whats-new.html))
- **External regions must be registered before they start (first seen 2026-11-30):** Services in an external region now need an exact, registered proxy domain to find their identity. They no longer fall back to Default Region or accept a partial match, and they stop at startup if the lookup fails. Check each external region under System Configuration > Regions before you upgrade. ([What's new](https://docs.citrix.com/us/en/securspaces/release-notes/whats-new.html))
- **Quickstart opens the workspace's default app (first seen 2026-11-30):** If a template sets a default custom access item, Quickstart links open that app instead of the browser IDE. The launch page waits up to two minutes for the workspace and app to be ready, then reports if it could not open. ([What's new](https://docs.citrix.com/us/en/securspaces/release-notes/whats-new.html))

## XenServer

### XenServer 9
- **Security update on Early Access and Normal channels (Nov 30, 2026):** A new update bundle with security fixes, including upstream changes for CVE-2026-119783, was released to both update channels on the same day. See the XenServer security bulletin for details. ([Early Access updates](https://docs.xenserver.com/us/en/xenserver/9/whats-new/early-access.html), [Normal updates](https://docs.xenserver.com/us/en/xenserver/9/whats-new/normal.html))

### XenServer 8.4
- **Security update on Early Access and Normal channels (Nov 30, 2026):** The same security fix (upstream changes for CVE-2026-119783) is available for XenServer 8.4 on both update channels. ([Early Access updates](https://docs.xenserver.com/us/en/xenserver/8/whats-new/early-access.html), [Normal updates](https://docs.xenserver.com/us/en/xenserver/8/whats-new/normal.html))

---

<sub>
Window: 2026-11-30 ~02:17 UTC → 2026-12-01 ~02:40 UTC · Sources: 85 per-product sitemaps of <a href="https://docs.citrix.com/sitemap.xml">docs.citrix.com</a>, <a href="https://docs.netscaler.com/sitemap.xml">docs.netscaler.com</a> and <a href="https://docs.xenserver.com/sitemap.xml">docs.xenserver.com</a> (39,267 pages; 2,120 with lastmod 2026-11-30), plus the 44 What's New, release-notes and document-history pages among them<br>
"First seen" items carry no date of their own on the page; they appeared with the Nov 30 republish. Republished without new entries: Citrix DaaS, DaaS Flex for Azure, DaaS Profiles Flex, StoreFront Cloud / Workspace and web extension, Unicon eLux Scout 2611 (reported 2026-11-23), XenServer WLB, Conversion Manager and SDK. No docs.netscaler.com page changed in the window.
</sub>
