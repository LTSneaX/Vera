# Contributing to Vera

Thanks for your interest in improving Vera. Whether you're reporting a false positive, proposing a new security check, or sharpening the docs, contributions are welcome. This guide keeps the process short and the bar clear.

## The core principle: anchor everything to a public standard

Vera's entire value is that **every finding is traceable to a public, citable security standard** — never to opinion or an unsourced rule of thumb. This applies to every contribution:

- **All skill content must be anchored** to a public standard: an OWASP Top 10 category, an OWASP Top 10 for LLM Applications risk, an MCP specification security requirement, a CWE ID, an OWASP ASVS requirement, a NIST SP 800-115 / 800-53 reference, a CIS Benchmark item, an OWASP WSTG test, or a public advisory source (OSV.dev, GHSA, NVD, SPDX).
- **No proprietary, vendor-locked, or unsourced rule sets.** If a check can't be tied to a publicly documented, citable source, it doesn't belong in a skill. Detection patterns must be common-knowledge formats (as in the public gitleaks/trufflehog methodology), not licensed rule packs.
- If you can't anchor a check, propose it as an **observation**, not a finding — and say so.

A pull request that adds a check without a standard reference will be asked to add one before it can be merged.

## Ways to contribute

### File an issue

Use GitHub Issues for bug reports, false positives / false negatives, documentation fixes, and feature ideas. Helpful reports include:

- What you ran (which skill or how you invoked the `vera` subagent) and against what kind of code/config.
- What Vera reported versus what you expected.
- For a false positive/negative: a minimal, **non-sensitive** snippet that reproduces it. Never paste real secrets or proprietary code into an issue.

> Do **not** use public issues to report a security vulnerability *in Vera itself*. See [SECURITY.md](./SECURITY.md) for private disclosure.

### Propose a new skill check

When suggesting a new check for an existing skill (or a new skill entirely), include:

1. **The weakness or control** the check targets.
2. **The public standard it anchors to** (with a link) — this is required.
3. **The signal** — what pattern, configuration, or condition indicates the issue, and how to keep false positives low.
4. **The remediation** — the concrete, correct fix a maintainer can act on.
5. **Read-only compliance** — confirm the check needs no mutating action. Vera never edits, installs, or attacks; checks that would require it are out of scope.

## Testing a skill locally

You don't need the marketplace to test changes. Copy the built files into your Claude Code config directory and exercise them:

- Copy `plugins/vera/agents/vera.md` → `~/.claude/agents/`
- Copy each changed skill directory `plugins/vera/skills/<name>/` → `~/.claude/skills/<name>/`
- Restart or reload Claude Code so the changes are picked up.
- Run the affected skill (e.g. `/security-review`) or invoke the `vera` subagent against a small test repository — ideally one with a known planted weakness — and confirm the finding is produced, correctly rated, and correctly anchored.

Verify your change against both a **true positive** (the weakness is present and gets flagged with the right standard reference) and a **true negative** (clean code is not flagged).

## Pull request expectations

- **Scope**: keep PRs focused — one skill, one concern where possible.
- **Anchors**: every new or changed check cites its public standard.
- **Read-only**: nothing you add causes Vera to modify files, install packages, mutate state, or send data anywhere beyond the already-documented, transparent dependency lookups.
- **Docs**: if behavior changes, update the relevant `SKILL.md` description and, if user-facing, the README.
- **Tone and output**: match the existing style — severity-rated findings with `file:line` evidence, a standard reference, a clear impact, and a concrete remediation, closing with a Residual / Unverified section.
- **Description**: explain what changed and why, and how you tested it.

## Code of conduct

Be respectful and constructive. Assume good faith, keep discussion technical, and remember that people reporting issues are helping make the project better.
