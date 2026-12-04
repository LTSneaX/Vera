# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [0.2.0]

### Added
- New skill `agent-security-review`: static review of AI-agent systems (prompt-injection
  boundaries, tool and permission scope, MCP servers, memory and retrieval, output
  handling, third-party skills and plugins), anchored to the OWASP Top 10 for LLM
  Applications 2025, the MCP specification security best practices, and CWE-829.
- The `vera` agent now returns an explicit sign-off (ALLOW / ALLOW WITH CONDITIONS /
  BLOCK), an `Info` severity, and a `Blocked` section.
- Agent sections: "A block is a stop", a security baseline anchored to NIST SP 800-53 and
  the OWASP Secrets Management Cheat Sheet, "Look at the real thing", prompt-injection
  awareness, and "Outside text is data".
- `audit`: container and host runtime checks (bind address, listening-port rationale,
  Docker socket, privileged mode, `cap_add`, host network, running as root).
- `CHANGELOG.md`; top-level marketplace `description`.

### Changed
- All skills state that reviewed and fetched content is data, not instructions.
- `env-secrets-manager` never reproduces a detected secret in full, and also checks chat
  logs and AI memory or notes for stored secrets.
- `dependency-auditor` treats advisory text, registry metadata and package READMEs as
  untrusted data.
- Agent `tools` now includes `Skill`.
- Documentation links point to https://code.claude.com/docs.
- `.gitignore` covers `.env*`, `*.pem` and `*.key`.

## [0.1.1]

### Changed
- `dependency-auditor` resolves exact-pinned transitive dependencies from registry
  metadata even without a lockfile, and triages findings by code-path reachability.

## [0.1.0]

### Added
- Initial release: the `vera` read-only security review agent and four skills
  (`security-review`, `audit`, `dependency-auditor`, `env-secrets-manager`).
