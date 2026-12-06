# Security Policy

## Reporting a vulnerability

**Please do not report security problems in public issues.**

Report them privately in one of these ways:

1. **GitHub private vulnerability reporting (preferred).** Open the affected repository, go to the
   **Security** tab and choose **Report a vulnerability**.
2. **Contact form.** Use <https://easedup.com/contact> with "Security" in the subject. Do not include
   exploit details in the first message; we will reply with a private channel.

Please include:

- the affected repository, connector or URL (for example `https://<source>.easedup.com/mcp`)
- what an attacker could do, and the steps to reproduce it
- any proof-of-concept, logs or screenshots, with personal information removed

## What to expect

| Step | Target |
|---|---|
| Acknowledge your report | within 2 business days |
| Initial assessment and severity | within 5 business days |
| Fix or mitigation for high-severity issues | as soon as practical, usually within 30 days |

We will keep you informed and, if you wish, credit you when we publish the fix.

## Scope

In scope:

- EasedUP MCP connectors (`*.easedup.com/mcp`) and the websites that serve them
- Code in public `easedup/*` repositories, including scripts bundled with skills
- Skills whose instructions could cause an AI tool to leak, mishandle or retain student information

Out of scope:

- Vulnerabilities in the AI host tools themselves (Claude, ChatGPT, Microsoft Copilot, Gemini).
  Please report those to the vendor.
- Rate-limit or denial-of-service findings that need large request volumes
- Reports from automated scanners with no demonstrated impact

## How our connectors are designed

EasedUP connectors are read-only, require no login, store no prompts and log only aggregate request
counts. A report that shows any of these properties does not hold is always in scope and treated as
high severity.

## Supported versions

Only the latest release of each repository and the currently deployed connectors receive security
fixes.
