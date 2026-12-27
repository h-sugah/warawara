# Security Policy

## Supported Versions

Warawara is a small hobby project maintained by one person. Security fixes are made on the `main` branch only; older releases are not patched.

| Version | Supported |
|---|---|
| Latest `main` | Yes |
| Older commits and releases | No |

If you are using an older release, please update to the latest code and rebuild before reporting an issue.

## Reporting a Vulnerability

**Please do not open a public issue, pull request, or discussion for a security problem.**

Report it privately through GitHub instead:

1. Go to the [Security tab](https://github.com/h-sugah/warawara/security) of this repository.
2. Click **Report a vulnerability**, or open the [report form](https://github.com/h-sugah/warawara/security/advisories/new) directly.

Please include:

- what the problem is and what an attacker could do with it
- the steps to reproduce it
- the commit or release you tested, and your operating system
- whether it affects the browser version, the desktop app, or both

### What to expect

Reports are handled on a best-effort basis, so there is no guaranteed response time. I will confirm the report, tell you whether I can reproduce it, and keep you informed about a fix. Please give me a reasonable chance to fix the problem before disclosing it publicly. If you would like to be credited, say so in your report.

## Scope

Warawara runs entirely on your own machine. It has no server, user accounts, or network features of its own.

Examples of issues that are **in scope**:

- running unintended script or code in the game or the desktop app (for example through stored score data)
- a way around the desktop app's Content Security Policy or Tauri permissions
- a vulnerable dependency that is actually reachable in this application

Examples of issues that are **out of scope**:

- editing your own score history (it is stored locally and is not meant to be tamper-proof)
- operating system warnings caused by the builds not being code-signed or notarized
- vulnerability scanner output for a dependency with no explanation of how it affects this application

## Dependencies

Rust dependencies are monitored with Dependabot, and the code is scanned with CodeQL and GitHub secret scanning. A Software Bill of Materials in CycloneDX format is available at [`src-tauri/warawara.cdx.json`](src-tauri/warawara.cdx.json).
