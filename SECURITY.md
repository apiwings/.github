# Security policy

Thank you for helping keep APIWings and its users safe.

## Reporting a vulnerability

Please **do not open a public issue**. Report it privately in one of these ways:

- **GitHub:** the "Report a vulnerability" button in the Security tab of the affected repository (private vulnerability reporting).
- **Email:** [security@apiwings.com](mailto:security@apiwings.com).

Include what you found, how to reproduce it and the impact you expect. We confirm receipt within 2 business days, keep you informed while we fix it, and credit you in the release notes if you wish.

## Scope

- The open source code in this organization: the SDKs, the CLI, the MCP server package and the examples.
- The hosted service (`api.apiwings.com`, `mcp.apiwings.com`, `app.apiwings.com` and the connect pages). Test only against your own account; do not access other customers' data, degrade the service or use social engineering.

## Supported versions

APIWings is a hosted API, so there is no self-hosted version to patch: fixes to the service reach everyone at once. For the SDKs, CLI and MCP package, fixes go into the latest release; please upgrade to it.
