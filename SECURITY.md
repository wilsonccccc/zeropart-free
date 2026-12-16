# Security Policy

## Supported Versions

Only the latest published release of **ZeroPart Free** on [GitHub Releases](https://github.com/zeropartcad/zeropart-free/releases) receives security updates.

## Reporting a Vulnerability

Please **do not** open a public GitHub issue for security vulnerabilities.

Instead, report security issues privately by emailing:

- **`support@zeropart.dev`** (subject prefix: `[SECURITY]`)

Include:
1. Affected ZeroPart version and OS (e.g., `ZeroPart Free 4.0.4`, Windows 11 x64).
2. Minimal reproduction steps or malformed input file (e.g., `.zeropart`, `.stl`, `.3mf`, MCP payload).
3. Impact assessment (crash, sandbox escape, arbitrary file write, privilege escalation).

We acknowledge valid security reports within **72 hours** and coordinate disclosure once a signed fix is published.

## Binary Integrity

All official installers published in [GitHub Releases](https://github.com/zeropartcad/zeropart-free/releases) include:
- Authenticode / Apple Developer code signatures (where applicable); and
- Verified SHA-256 checksums in `SHA256SUMS-free.txt`.
