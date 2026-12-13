# Mitigating CVE-2026-72002 in Homarr

Based on the HOL write-up: https://hol.org/blog/homarr-72002-mcp-oauth-csrf

## 1. Check your version

Open About in the Homarr UI. Versions 1.65.0 through 2.4.1 are affected. Earlier versions do not include the MCP OAuth endpoint.

## 2. Upgrade to 2.5.0 or later

Homarr 2.5.0 (December 11, 2026) adds the missing checks on the MCP OAuth authorization endpoint. From 2.5.0, new consents for clients that request wide permissions default to read-only.

The 2.5.0 release notes lead with System Health tab ordering and dashboard speed improvements and do not mention a security fix. Treat the upgrade as a security update anyway.

## 3. Revoke keys and clients you do not recognise

Upgrading closes the endpoint but does not invalidate API keys that were already issued.

- Go to Management > Tools > API > Authentication.
- Delete every API key you cannot account for.
- Delete every OAuth client you did not register yourself.

## 4. Reduce exposure

- If the MCP endpoint does not need to be reachable from outside your network, keep it internal.
- Use the least-privileged account you can for day-to-day browsing while logged in to Homarr.
- Review which services and stored credentials are reachable through Homarr's MCP integration, since a key with admin rights can use all of them.

## 5. Rotate downstream credentials if in doubt

If you find unknown keys or clients, assume the services saved in Homarr may have been reached and rotate the credentials stored for them.
