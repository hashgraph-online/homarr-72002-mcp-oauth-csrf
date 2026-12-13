# CVE-2026-72002: Homarr MCP OAuth CSRF (defensive companion)

Defensive companion to the HOL write-up: [Homarr CVE-2026-72002: MCP OAuth CSRF key theft](https://hol.org/blog/homarr-72002-mcp-oauth-csrf).

This repository holds remediation and detection notes only. It contains no exploit code, proof of concept, or attack steps.

## Summary

| Field | Value |
| --- | --- |
| CVE | CVE-2026-72002 |
| Product | Homarr (self-hosted dashboard with an MCP gateway) |
| Affected versions | 1.65.0 up to, but not including, 2.5.0 (1.65.0 through 2.4.1) |
| Fixed version | 2.5.0, released December 11, 2026 |
| Severity | CVSS 8.7 (high) |
| Exploitation | No confirmed exploitation reported as of December 11, 2026 |
| Advisory | VulnCheck |

The MCP OAuth authorization endpoint in affected Homarr versions issued authorization codes without a consent step or a check of where the request came from. A malicious web page visited by a logged-in user could end up with a persistent Homarr API key carrying that user's privileges. Because Homarr's MCP integration can call the services saved in Homarr with their stored credentials, an admin-level key reaches well beyond the dashboard.

## What to do

1. Upgrade Homarr to 2.5.0 or later. The release notes do not call out the security fix (it landed in PR 7146), so do not rely on them to judge urgency.
2. Upgrading does not revoke keys that were already issued. Delete every API key and OAuth client you do not recognise under Management > Tools > API > Authentication.
3. If you ran an affected version with the MCP endpoint reachable from outside your network, do the cleanup in step 2 regardless of when you upgrade.

See [MITIGATION.md](MITIGATION.md) and [DETECTION.md](DETECTION.md) for detail.

## How HOL Guard helps

A stolen Homarr key matters most when an AI agent or tool uses it to reach the services behind the dashboard. [HOL Guard](https://hol.org/blog/what-is-hol-guard) watches what AI coding tools and other local processes do on your machine, so an unexpected MCP tool call or credential use can be surfaced and stopped before it runs. The HOL Guard record for this CVE: [CVE-2026-72002 on hol.org](https://hol.org/guard/security/cves/CVE-2026-72002-homarr-before-250-cross-site-request-forgery-in).

Install Guard Desktop for free: [hol.org/guard/install](https://hol.org/guard/install). It runs on macOS 13 or later (Apple silicon), Windows x64 and Linux x86_64. Run `hol-guard doctor` to confirm the daemon and intercepts are working.

## Sources

- [HOL write-up](https://hol.org/blog/homarr-72002-mcp-oauth-csrf)
- [Homarr 2.5.0 release](https://github.com/homarr-labs/homarr/releases/tag/v2.5.0)
- [Homarr MCP documentation](https://homarr.dev/docs/management/mcp/)
- [VulnCheck advisory](https://www.vulncheck.com/advisories/homarr-before-2.5.0-cross-site-request-forgery-in-mcp-oauth-authorization-endpoint)
