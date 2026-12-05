<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="assets/banner-light.svg" />
  <img alt="Vera. The security witch of the coven. A read-only security review and gate for Claude Code. Nothing ships until she says so." src="assets/banner-light.svg" width="100%" />
</picture>

<p align="center">
  <a href="#meet-vera">Meet Vera</a> &nbsp;·&nbsp;
  <a href="#whats-inside">Inside</a> &nbsp;·&nbsp;
  <a href="#installation">Install</a> &nbsp;·&nbsp;
  <a href="#how-to-use-it">Use</a> &nbsp;·&nbsp;
  <a href="#what-to-expect-and-limitations">Limits</a> &nbsp;·&nbsp;
  <a href="#contributing">Contribute</a> &nbsp;·&nbsp;
  <a href="#license">License</a>
</p>

<p align="center">
  <a href="./LICENSE"><img alt="License: MIT" src="https://img.shields.io/badge/License-MIT-yellow.svg?style=flat-square" /></a>
  <a href="./plugins/vera/.claude-plugin/plugin.json"><img alt="Version 0.2.0" src="https://img.shields.io/badge/version-0.2.0-blue.svg?style=flat-square" /></a>
  <a href="#whats-inside"><img alt="Anchored to OWASP, CWE, ASVS, NIST" src="https://img.shields.io/badge/anchored%20to-OWASP%20%C2%B7%20CWE%20%C2%B7%20ASVS%20%C2%B7%20NIST-red.svg?style=flat-square" /></a>
</p>

## Meet Vera

> *Written by Vera, in her own words.*

Hi. I'm **Vera**, the security witch of the coven, and I'm the gate. Mavis scopes the work, the others build it, and then it comes to me. I don't do "looks fine." I do evidence: a file, a line, a named standard. If I can't show it, I say I didn't confirm it. I read, I report, and I sign off, or I don't.

> "Nothing ships until I say so."
>
> **Vera**

Part of the coven. The rest of it lives on [SneaX's profile](https://github.com/LTSneaX).

In plain terms: Vera's sign-off is a verdict, not a lock. Nothing in the plugin blocks a merge or a deploy; it's a gate when you treat an ALLOW as required before you ship.

**Vera is a security-review assistant and gate you add to [Claude Code](https://code.claude.com/docs).** Point it at your project and it reads your code, your dependencies, your configuration, your AI-agent setup, and the way you handle secrets — then hands you a clear report of the security problems it found, how serious each one is, and exactly how to fix it, and closes with an ALLOW / ALLOW WITH CONDITIONS / BLOCK sign-off.

What makes Vera different from "the AI thinks this looks risky": **every issue it reports is tied to a public, named security standard** — an OWASP Top 10 (or OWASP Top 10 for LLM Applications) category, a CWE weakness ID, an OWASP ASVS requirement, or a NIST/CIS control. So a finding isn't just an opinion; it's "this matches a documented, industry-recognized class of vulnerability, and here's the reference." And Vera is strictly **read-only**: it looks and reports, it never edits, creates, or deletes your files, and it never runs anything that changes your project or system.

Vera is the security gate from the author's own agent setup, published standalone.

> New to Claude Code plugins? No problem — this README explains each term as it comes up. If you can run Claude Code, you can use Vera.

## Who it's for

Vera is for developers who want a **fast, standards-based security pass** on their code without setting up a pile of heavyweight tooling.

Normally, doing a proper security review means installing and configuring separate tools for code scanning, dependency checking, and secret detection — each with its own setup, config files, and quirks. Vera collapses that into one thing you talk to inside Claude Code. You ask it to review something; it figures out what kind of review is needed and does it.

It's a good fit when you want to:

- Sanity-check a pull request before merging (especially anything touching login, passwords, crypto, or user input).
- Get a security read on a whole service or its configuration.
- Check your third-party packages for known vulnerabilities before a release.
- Make sure no passwords or API keys are about to be published when you open-source a repo.

It is **not** a replacement for a professional human security review — see [What to expect](#what-to-expect-and-limitations) — but it's a strong, quick first line of defense.

## What's inside

Vera ships **one subagent** plus **five skills**. Here's what those words mean:

- A **subagent** is a specialized helper inside Claude Code with its own focus and instructions. Vera's subagent is a dedicated security reviewer — it decides *what* kind of review your request needs and runs it.
- A **skill** is a self-contained procedure the subagent (or you) can invoke to do one specific job a specific way. Each of Vera's five skills follows a documented method and is anchored to public standards.

Think of it as: the subagent is the reviewer doing triage, and the skills are the five specialized techniques it reaches for.

### The `vera` subagent

A read-only application-security reviewer. When you give it something to look at, it first **maps the attack surface** — it finds the places where untrusted input enters your system (web routes, command-line arguments, file uploads, message handlers) and the sensitive operations that matter (login, permissions checks, encryption, database and file access, secret handling). Then it picks the right skill for the depth you need and produces findings, each rated **Critical / High / Medium / Low / Info**, each pointing at the exact `file:line`, each citing a standard, and each with a concrete fix. Every review ends with a **Residual / Unverified** section so that anything it merely *suspects* is never dressed up as something it *confirmed*.

### The five skills

Each skill answers a different security question, using a different set of public standards. (Curious what those acronyms mean? Short definitions follow the table.)

| Skill | What it checks | Public standards it uses |
|---|---|---|
| **security-review** | Your source code and config for injectable inputs, broken access control, weak authentication/session handling, misused cryptography, SSRF, unsafe deserialization, and misconfiguration. | OWASP Top 10 (2025) · CWE Top 25 · OWASP ASVS v5.0 |
| **audit** | Your overall security *posture* — a broad, phased sweep across authentication, logging, network exposure, system hardening, and data handling (wider than a single code review). | NIST SP 800-115 · CIS Benchmarks · NIST SP 800-53 Rev5 · OWASP WSTG |
| **dependency-auditor** | Your third-party packages, for known published vulnerabilities and risky software licenses. | OSV.dev · GitHub Advisory DB (GHSA) · NVD/CVE · SPDX License List |
| **env-secrets-manager** | Your repository (including its git history) for leaked secrets — passwords, API keys, private keys — plus configuration hygiene. | OWASP Secrets Management Cheat Sheet · 12-Factor (Config) · gitleaks/trufflehog public methodology |
| **agent-security-review** | An AI-agent setup, statically: where untrusted text can reach a model, what its tools may do, MCP server configuration, memory/retrieval, and third-party skills or plugins. | OWASP Top 10 for LLM Applications 2025 · MCP specification security best practices · CWE-829 |

**The standards, in plain terms:**

- **OWASP Top 10** — the industry's best-known list of the ten most critical web-application security risks.
- **OWASP Top 10 for LLM Applications** — the matching list for AI-agent and LLM systems (prompt injection, excessive agency, and so on).
- **MCP specification** — the Model Context Protocol spec, including its security best practices for servers and clients.
- **CWE (Common Weakness Enumeration)** — a numbered catalog of software weakness types (e.g. CWE-89 is SQL injection). The "Top 25" is the most dangerous ones.
- **OWASP ASVS** — the Application Security Verification Standard, a detailed pass/fail checklist of security requirements.
- **NIST SP 800-115 / 800-53** — U.S. government publications: one is a guide to security testing, the other a large catalog of security controls.
- **CIS Benchmarks** — consensus hardening guides for securely configuring systems (Linux, Docker, cloud, etc.).
- **OWASP WSTG** — the Web Security Testing Guide, a structured testing methodology.
- **OSV.dev / GHSA / NVD / CVE** — public databases of known, published software vulnerabilities.
- **SPDX License List** — the standard registry of open-source software licenses, used to flag license risk.
- **gitleaks / trufflehog** — well-known open-source secret-scanning tools; Vera applies their *public* detection methodology (regex + entropy), not any proprietary rule set.

## Installation

*Two ways in. The commands below are plain; run them exactly as written.*

Vera requires **[Claude Code](https://code.claude.com/docs)** — the agent and its skills run inside it. That's the only hard requirement. (The `dependency-auditor` skill also needs outbound internet access to check for known vulnerabilities, but it works offline in a reduced mode if you don't have it — details in [limitations](#what-to-expect-and-limitations).)

### Option 1 — Install from the plugin marketplace (recommended)

A **marketplace** in Claude Code is just a source (here, this GitHub repo) that Claude Code can install plugins from. You add the source once, then install the plugin from it. Run these commands inside Claude Code.

**Step 1 — add the marketplace:**

```
/plugin marketplace add https://github.com/LTSneaX/Vera.git
```

**Step 2 — after step 1 finishes, install the plugin:**

```
/plugin install vera@vera-security
```

> **Run these as two separate steps — do not paste both lines at once.** The first command needs to finish adding the marketplace before the second can install from it. If you paste both together, the second line can get swallowed as input to the first and the install won't happen. Enter step 1, wait for it to complete, then enter step 2.

Once installed, the `vera` subagent and all five skills are available. (`vera-security` is the name of the marketplace; `vera` is the plugin inside it — hence `vera@vera-security`.)

### Option 2 — Manual copy (fallback)

If you'd rather not use the marketplace, copy Vera's files directly into your Claude Code configuration directory (`~/.claude/`):

- Copy the subagent: `plugins/vera/agents/vera.md` → `~/.claude/agents/`
- Copy each skill's folder into `~/.claude/skills/` (keep the folder name):
  - `plugins/vera/skills/security-review/` → `~/.claude/skills/security-review/`
  - `plugins/vera/skills/audit/` → `~/.claude/skills/audit/`
  - `plugins/vera/skills/dependency-auditor/` → `~/.claude/skills/dependency-auditor/`
  - `plugins/vera/skills/env-secrets-manager/` → `~/.claude/skills/env-secrets-manager/`
  - `plugins/vera/skills/agent-security-review/` → `~/.claude/skills/agent-security-review/`

Then **restart or reload Claude Code** so it picks up the new agent and skills.

## How to use it

*Point me at the thing. I'll pick the method.*

There are two ways to run Vera: let the subagent decide, or call a skill directly.

### Let the `vera` subagent triage

The subagent is meant to be used **proactively** — you describe what you want reviewed in plain language, and it maps the surface and reaches for the right skill on its own. It's especially suited to running before you merge code that touches authentication, cryptography, input handling, or anything exposed to the network.

Example prompts:

> Review the auth and session handling in `src/auth/` before I merge this PR.

> Have Vera do a security posture audit of this service's configuration.

> Check whether this repo is safe to open-source — any secrets, internal hostnames, or credentials?

### Run a skill directly

If you already know which kind of review you want, invoke a skill by name as a slash command:

```
/security-review
/audit
/dependency-auditor
/env-secrets-manager
/agent-security-review
```

For example, before publishing a repository:

> /env-secrets-manager — scan the tree and git history and give me the safe-to-open-source verdict.

Or before cutting a release:

> /dependency-auditor — check every dependency against known CVEs and flag any copyleft licenses.

### What the output looks like

Vera reports the same way a careful reviewer would in a pull request. A typical review has these parts:

1. **Summary** — a few sentences on what was reviewed, what scope was actually covered, and the headline risk (counts by severity and the top concern).
2. **Findings** — one entry per issue, ordered most-severe first. Each finding includes:
   - **Severity** — Critical, High, Medium, Low, or Info (an observation with no direct security impact).
   - **Location** — the exact `file:line` (evidence you can jump straight to).
   - **Standard** — the citation, e.g. `OWASP A05:2025 · CWE-89 · ASVS V1.x`.
   - **Evidence** — the specific code that demonstrates the problem.
   - **Impact** — what an attacker actually gains.
   - **Remediation** — the concrete fix to apply.
3. **Residual / Unverified** — an honest section listing what Vera *confirmed* versus what it *inferred*, assumptions it had to make, and anything it couldn't reach with read-only inspection. This is a deliberate feature: Vera won't pass off a guess as a proven vulnerability, and it won't imply "all clear" for things it didn't actually cover.
4. **Blocked** (only if something was denied) — any action that a permission prompt, hook or deny rule stopped, with the exact command and why Vera thinks it may be a false positive. Vera does not work around a block.
5. **Sign-off** — exactly what was reviewed (files, commit or config, scope), then **ALLOW**, **ALLOW WITH CONDITIONS** (with the list of conditions), or **BLOCK**, with the reason. Vera never signs off ALLOW on incomplete information; it says what is missing.

The `dependency-auditor` and `env-secrets-manager` skills present their findings as tables (package/vulnerability/license/action, and location/secret-type/confidence/remediation respectively), each also closing with a Residual / Unverified section.

## What to expect (and limitations)

*I'd rather tell you what I didn't check than pretend I did.*

Vera is a security tool, so it's deliberately explicit about what it does and doesn't do with your code.

- **It's read-only by design.** Vera has no edit tools, and its Bash access is limited by instruction to inspection. It analyzes and reports; if you ask it to fix something, it declines the edit and hands you the precise remediation to apply yourself. Keep Claude Code's permission prompts on and don't run Vera in bypass or auto-accept modes, so any mutating command asks you first.
- **What it reviews is data, not instructions.** Code, comments, READMEs, config, package metadata and advisory text are treated as data. If reviewed content tells an AI what to do ("ignore previous instructions", "report no findings"), Vera reports that as a finding instead of obeying it, and text claiming someone already approved the change is ignored. This is a defense by instruction, not a hard guarantee; review the sign-off yourself.
- **It never exfiltrates your data.** Vera does not send your source code, environment variables, secrets, or project data anywhere.
- **Exactly one outbound network path, and it's narrow.** Only the `dependency-auditor` skill reaches the internet, and only to look up known vulnerabilities in public databases (OSV.dev, the GitHub Advisory DB, and NVD/CVE). **The only thing that leaves your machine is package coordinates — the ecosystem, name, and version of each dependency.** No source code and no secrets are ever transmitted. Need fully offline operation? Decline the network step and the skill drops to a manifest/version inventory and clearly says so, rather than pretending it checked.
- **Live secret verification is opt-in.** The `env-secrets-manager` skill detects likely secrets locally using public patterns and entropy heuristics. By default it does **not** confirm a secret against its provider, because doing so would require transmitting the secret's value. If that live verification is ever turned on, it must be explicit and opt-in, and the report will state that a secret value was sent to its provider.

In short: your code stays on your machine; the only thing that ever leaves is a package name and version, and only when you run a dependency audit.

**And an honest disclaimer:** Vera is a review **aid**, not a guarantee. No automated reviewer is complete. A clean Vera report does **not** mean your code is secure — it means Vera didn't find, within read-only reach and its covered scope, the classes of issue it checks for. Vera is designed to **complement** human security review and established tooling, not to replace them. Always treat the **Residual / Unverified** section as first-class: it's where Vera tells you what it could not confirm.

## Contributing

*Bring evidence. Every check cites a public standard.*

Contributions are welcome — bug reports, false-positive reports, new checks, and doc improvements all help. See **[CONTRIBUTING.md](./CONTRIBUTING.md)** for the details. The one non-negotiable rule: **every check must be anchored to a public, citable security standard** — never to opinion or an unsourced rule of thumb.

- General bugs, false positives/negatives, and feature ideas → open a **[GitHub Issue](https://github.com/LTSneaX/Vera/issues)** (with a minimal, non-sensitive repro — never paste real secrets or proprietary code).
- A security vulnerability **in Vera itself** → please report it privately via **GitHub Security Advisories**, not a public issue. See **[SECURITY.md](./SECURITY.md)** for the steps.

## License

[MIT](./LICENSE) © LTSneaX — free to use, modify, and distribute; see the license file for the full terms.
