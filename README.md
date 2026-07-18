# Vera

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](./LICENSE)
[![Standards](https://img.shields.io/badge/anchored%20to-OWASP%20%C2%B7%20CWE%20%C2%B7%20ASVS%20%C2%B7%20NIST-red.svg)](#whats-inside)

**A read-only, report-only security-review agent and skill set for [Claude Code](https://docs.anthropic.com/en/docs/claude-code).**

Vera reviews your code and configuration the way a careful appsec engineer does in a pull request: it finds real, exploitable weaknesses, explains why they matter, and tells you exactly how to fix them. Every finding is anchored to a public, citable standard — an OWASP Top 10 category, a CWE ID, an ASVS requirement, or a NIST/CIS control — never to opinion. Vera never edits, creates, or deletes your files, and it never runs commands that mutate your project or system.

---

## Install

**Primary — plugin via the marketplace** (recommended). In Claude Code:

```
/plugin marketplace add https://github.com/LTSneaX/Vera.git
/plugin install vera@vera-security
```

**Fallback — manual copy.** If you prefer not to use the marketplace, copy the built files into your Claude Code config directory:

- Copy `plugins/vera/agents/vera.md` → `~/.claude/agents/`
- Copy each skill directory `plugins/vera/skills/<name>/` → `~/.claude/skills/<name>/`
  (`security-review`, `audit`, `dependency-auditor`, `env-secrets-manager`)

Restart Claude Code (or reload) so the new agent and skills are picked up.

---

## What's inside

Vera ships one subagent and four skills. The subagent owns triage; each skill owns a method, and each method is anchored to public standards.

### The `vera` subagent

A read-only application-security reviewer. It maps the attack surface (entry points, trust boundaries, sensitive operations), selects the right skill for the depth required, and rates every finding **Critical / High / Medium / Low** with `file:line` evidence, a standard reference, and a concrete fix. Its reviews always close with a **Residual / Unverified** section so inferred risk is never presented as confirmed.

### The four skills

| Skill | What it does | Standard anchors |
|---|---|---|
| **security-review** | Reviews source and configuration for injection, broken access control, auth/session flaws, crypto misuse, SSRF, insecure deserialization, misconfiguration, and related weaknesses. | OWASP Top 10 (2025, mapped to 2021) · CWE Top 25 · OWASP ASVS v5.0 |
| **audit** | Runs a structured, phased posture audit (planning → discovery → analysis → reporting) across authN, logging, network, hardening, and data handling. | NIST SP 800-115 · CIS Benchmarks · NIST SP 800-53 Rev5 · OWASP WSTG |
| **dependency-auditor** | Parses manifests and lockfiles, checks packages against live vulnerability databases, and flags license risk with a remediation target. | OSV.dev · GitHub Advisory DB (GHSA) · NVD/CVE · SPDX License List |
| **env-secrets-manager** | Scans the working tree and git history for leaked secrets and reviews configuration hygiene, with a "safe to open-source" litmus. | OWASP Secrets Management Cheat Sheet · 12-Factor (Config) · gitleaks/trufflehog public methodology |

---

## Usage

Once installed, invoke Vera in two ways.

**Let the subagent triage.** The `vera` subagent is designed to be used *proactively* — describe what you want reviewed and let it map the surface and delegate to the right skill:

> Review the auth and session handling in `src/auth/` before I merge this PR.

> Have Vera do a security posture audit of this service's configuration.

**Run a skill directly** when you already know the depth you want:

```
/security-review
/audit
/dependency-auditor
/env-secrets-manager
```

For example, before open-sourcing a repository:

> /env-secrets-manager — scan the tree and git history and give me the safe-to-open-source verdict.

Or before a release:

> /dependency-auditor — check every dependency against known CVEs and flag any copyleft licenses.

---

## Security posture / transparency

Vera is a security tool, so it is explicit about what it does and does not do with your code:

- **Read-only, always.** Vera analyzes and reports. It never modifies, creates, or deletes source files, and it never runs commands that mutate your project, your system, or any remote state. If you ask it to fix something, it declines the edit and instead hands you the precise remediation to apply.
- **Never exfiltrates.** Vera does not send your source code, environment variables, secrets, or project data anywhere.
- **One transparent outbound path.** The `dependency-auditor` skill makes live outbound HTTPS calls to **OSV.dev**, the **GitHub Advisory DB**, and **NVD/CVE** to look up known vulnerabilities. **Only package coordinates — ecosystem, name, and version — leave the machine.** No source code and no secrets are transmitted. If you need fully offline operation, decline the network step: the skill degrades to a manifest/version inventory and says so in the report rather than implying it checked.
- **Live secret verification is opt-in.** The `env-secrets-manager` skill detects candidate secrets locally using public regex and entropy heuristics. It does **not** verify a candidate against its issuing provider by default, because doing so would transmit the secret value. If live verification is ever enabled it must be explicit and opt-in, and the report must state that a secret value was sent to its provider.

In short: your code stays on your machine; the only thing that ever leaves is a package name and version, and only when you run the dependency audit.

---

## Requirements

- [Claude Code](https://docs.anthropic.com/en/docs/claude-code) (the agent and skills run inside it).
- For `dependency-auditor`'s live lookups: outbound HTTPS access to OSV.dev, the GitHub Advisory DB, and NVD. Optional — the skill runs offline in degraded mode without it.

---

## License

[MIT](./LICENSE) © LTSneaX

---

## Contributing

Contributions are welcome — see [CONTRIBUTING.md](./CONTRIBUTING.md). The core rule: every skill check must be anchored to a **public, citable** security standard. To report a vulnerability in Vera itself, see [SECURITY.md](./SECURITY.md).
