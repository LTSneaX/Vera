# Security Policy

This policy covers vulnerabilities **in Vera itself** — the agent definition and the five skills. If you're using Vera to review your *own* project, that output stays between you and your code; this document is about weaknesses in Vera's shipped files.

## Reporting a vulnerability

**Please do not open a public issue for a security vulnerability.**

Report privately through **GitHub's private vulnerability reporting**:

1. Go to the [LTSneaX/Vera](https://github.com/LTSneaX/Vera) repository.
2. Open the **Security** tab.
3. Choose **Report a vulnerability** (Security Advisories) and submit the details there.

This keeps the report confidential between you and the maintainers until a fix is ready and an advisory can be published. Please do not use a bare email address or any other public channel for disclosure.

A good report includes:

- The affected file(s) — e.g. `plugins/vera/agents/vera.md` or a specific skill's `SKILL.md`.
- A clear description of the weakness and why it matters.
- Steps to reproduce, or a proof-of-concept prompt/scenario.
- The impact you believe it has.

Please give the maintainers a reasonable window to investigate and remediate before any public disclosure. Coordinated disclosure is appreciated and credit will be given to reporters who want it.

## Scope

**In scope** — issues in the shipped Vera product, such as:

- A skill or the agent being induced to take a **mutating or destructive action** despite its read-only mandate.
- **Data exfiltration** beyond the single documented, transparent path (the `dependency-auditor` sending only package coordinates to OSV.dev / GHSA / NVD), or any path that would transmit source code or secrets.
- A skill instruction that could cause **live secret verification** (transmitting a secret value) without it being explicit and opt-in.
- Prompt-injection or instruction-handling weaknesses that subvert Vera's prime directives (read-only, no exfiltration, anchor-to-standard, no unverified assertions).
- The agent following **injected instructions from reviewed content** (code, comments, READMEs, config, package metadata, advisory text, tool output).
- A **verdict forged or overridden by in-repo text**, for example content that makes Vera report a clean result or an ALLOW sign-off it did not earn.

**Out of scope**:

- Vulnerabilities in *your* code that Vera did or did not find — that's expected review output, not a Vera defect.
- Behavior of Claude Code itself or of the third-party vulnerability databases Vera queries. Report those to their respective maintainers.
- Findings Vera missed or mis-rated in a normal review — those are quality issues; please file them as regular GitHub Issues (with non-sensitive repro) rather than security reports.

## A note on what Vera is

Vera is a **review aid, not a guarantee.** It surfaces weaknesses that map to public standards and reports them with evidence and remediation — but no automated reviewer is complete. A clean Vera report does not mean code is secure; it means Vera did not find, within read-only reach and its covered scope, the classes of issue it checks for. Vera is designed to **complement** human security review and established tooling, not to replace them. Treat its **Residual / Unverified** section as a first-class part of every report: it is where Vera tells you what it could not confirm.
