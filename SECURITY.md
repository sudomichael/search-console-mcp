# Security policy

## Supported versions

Only the latest published version of `search-console-mcp-server` on npm receives security fixes.

## Reporting a vulnerability

Please report vulnerabilities privately through GitHub: open the repository's **Security** tab and choose
**Report a vulnerability**. Do not open a public issue for security problems.

You will get a first response within 3 business days. Confirmed issues are fixed in a new npm release and
credited in the release notes unless you prefer otherwise.

## How credentials are handled

- Sign-in uses Google's OAuth flow in your own browser. Tokens are stored only on your machine and are sent only to
  Google's APIs.
- Nothing is sent to any other server, and no analytics or telemetry is collected.
