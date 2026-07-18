---
name: dependency-auditor
description: >-
  Audit third-party dependencies for known vulnerabilities and license risk by
  parsing manifests and lockfiles, then querying live vulnerability databases.
  Use when reviewing dependencies before a merge or release, or when assessing
  supply-chain risk. TRANSPARENCY NOTICE: this skill makes live outbound network
  calls to OSV.dev, the GitHub Advisory DB, and NVD/CVE to look up CVE/GHSA data
  by package name and version. Only package coordinates are sent — never source
  code or secrets. Produces a table of package, version, CVE/GHSA, CVSS, license,
  and recommended action.
allowed-tools: Read, Grep, Glob, Bash
---

# Dependency Auditor

Live, transparent third-party dependency review. It identifies declared
dependencies, checks them against public vulnerability databases in real time, and
flags license risk. Read-only with respect to the project — it never edits
manifests or installs packages.

## Transparency — what leaves the machine

This skill is **live**. To resolve known vulnerabilities it makes outbound HTTPS
requests to public services:
- **OSV.dev** — batch/single vulnerability lookup by ecosystem + package + version.
- **GitHub Advisory DB (GHSA)** — cross-reference advisories and affected ranges.
- **NVD / CVE** — CVE records and CVSS scoring.

**Only package coordinates (ecosystem, name, version) are transmitted.** No source
code, no environment variables, no secrets, and no proprietary project data are
ever sent. If offline operation is required, the operator can decline the network
step and the skill degrades to a manifest/version inventory with no live CVE data —
and it must say so in the report rather than implying it checked.

## Standards & Sources

- OSV.dev — https://osv.dev/
- NVD (National Vulnerability Database) — https://nvd.nist.gov/general
- CVE Program — https://www.cve.org/about/overview
- SPDX License List — https://spdx.org/licenses/

## Method

### 1. Discover dependencies (per ecosystem)
Use `Glob`/`Grep` to find manifests and lockfiles; prefer lockfiles for exact
resolved versions:
- **npm / Node** — `package.json`, `package-lock.json`, `yarn.lock`, `pnpm-lock.yaml`
- **Python** — `requirements*.txt`, `Pipfile.lock`, `poetry.lock`, `pyproject.toml`
- **Go** — `go.mod`, `go.sum`
- **Rust** — `Cargo.toml`, `Cargo.lock`
- **Java** — `pom.xml`, `build.gradle`, `gradle.lockfile`
- **Ruby** — `Gemfile.lock`; **PHP** — `composer.lock`

Record ecosystem, package name, and exact resolved version. Distinguish direct from
transitive dependencies where the lockfile allows.

### 2. Query vulnerabilities (live)
For each package+version, query OSV.dev (its API accepts an ecosystem + name +
version and returns matching advisories). Then cross-reference:
- Map returned advisory IDs to **GHSA** and **CVE** identifiers.
- Retrieve **CVSS** vectors/scores (prefer CVSS v3.1/v4.0) from NVD or the advisory.
- Note the **affected version range** and the **fixed version**, so remediation is
  actionable (upgrade target), not just "vulnerable."
Native tooling, when present and read-only, can assist discovery (e.g. `npm audit`,
`pip-audit`, `osv-scanner`, `govulncheck`) — but treat their output as input to be
verified against the databases above, and never let them modify the lockfile.

### 3. Check licenses
Read declared licenses from manifest metadata and map each to its **SPDX
identifier**. Classify risk relative to the consuming project:
- **Permissive** (MIT, BSD-2/3-Clause, Apache-2.0, ISC) — generally low friction.
- **Weak copyleft** (LGPL, MPL-2.0, EPL) — obligations scoped to the modified files/library.
- **Strong copyleft** (GPL-2.0/3.0, AGPL-3.0) — can impose source-disclosure
  obligations on the combined work; flag for AGPL especially in network services.
- **Unknown / missing / non-SPDX / dual** — flag for manual legal review; never
  assume permissive.
Note incompatibilities (e.g. GPL-only code pulled into an MIT-licensed project).

### 4. Rate and recommend
Assign severity from CVSS and exploitability context (is the vulnerable code path
reachable? is there a fix available?). Recommend the concrete action: upgrade to the
fixed version, replace the package, apply a documented mitigation, or accept with a
noted rationale.

## Output

A table, plus notes:

| Package | Version | Advisory (CVE/GHSA) | CVSS | SPDX License | Action |
|---|---|---|---|---|---|
| example-lib | 1.2.3 | CVE-2025-xxxxx / GHSA-xxxx | 9.8 (Critical) | MIT | Upgrade to 1.2.5 |

Follow with:
- **License summary** — counts by class; any copyleft/unknown flagged for review.
- **Residual / Unverified** — packages OSV had no data for (absence of a record is
  not proof of safety), version ranges that could not be pinned, transitive depth not
  fully resolved, and whether the live lookup ran or was skipped (offline). State
  clearly what was and was not checked.
