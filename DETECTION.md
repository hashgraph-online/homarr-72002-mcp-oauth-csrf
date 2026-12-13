# Detecting CVE-2026-72002 exposure and abuse

Based on the HOL write-up: https://hol.org/blog/homarr-72002-mcp-oauth-csrf

These notes help you find exposure and signs of misuse. They do not describe how to attack the flaw.

## Exposure

- Homarr version between 1.65.0 and 2.4.1 (see About in the UI).
- MCP endpoint reachable from outside your network.
- Users who browse the web while logged in to Homarr, especially admins.

## Signs of misuse to look for

- API keys under Management > Tools > API > Authentication that nobody on your team created.
- OAuth clients you did not register, particularly ones with redirect URIs pointing at unfamiliar external domains.
- Unexpected requests to /api/mcp/oauth/authorize in reverse proxy or Homarr logs, especially with Referer or Origin headers from outside sites.
- Calls to the MCP integration_request tool, or to services saved in Homarr, that do not match your own automation.
- Activity on downstream services (using credentials stored in Homarr) at unusual times or from unusual sources.

## Ongoing monitoring

- Alert on creation of new API keys and OAuth clients in Homarr.
- Keep the reverse proxy logging requests to the MCP OAuth endpoints.
- Watch local AI agent and MCP tool activity with HOL Guard: https://hol.org/guard/install
