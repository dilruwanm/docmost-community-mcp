# Security policy

## Reporting a vulnerability

Please report security problems privately: open the repository's **Security** tab and choose **Report a vulnerability** ([direct link](https://github.com/dilruwanm/docmost-community-mcp/security/advisories/new)). Don't open a public issue.

Include what an attacker could do, the steps to reproduce it, and the versions of this package and Docmost. Once a fix is released, the advisory is published with credit to you, unless you'd rather not be named.

## Supported versions

Only the latest release on npm gets security fixes. Update with `npx -y docmost-community-mcp@latest`, or pin the new version in your MCP config.

## Scope

In scope: this server's code, for example leaking credentials or the session token, bypassing `DOCMOST_READ_ONLY` or `DOCMOST_TOOLSETS`, or writing outside `output_path` on export.

Out of scope: vulnerabilities in Docmost itself (report those to [Docmost](https://github.com/docmost/docmost/security)), and actions the configured Docmost user is already allowed to take. The AI acts with that user's permissions by design, so use a dedicated user with only the access it needs.
