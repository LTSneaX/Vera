---
name: audit
description: >-
  Run a structured, phased security audit of a codebase, service, or system
  configuration following NIST SP 800-115, CIS Benchmarks, NIST SP 800-53 Rev5
  control families, and the OWASP Web Security Testing Guide. Use for a broad
  posture assessment (rather than a single pull-request review) — hardening,
  configuration baselines, and control coverage across authn, logging, network,
  and data handling. Produces a phased report with evidence and control references.
allowed-tools: Read, Grep, Glob, Bash
---

# Security Audit

A methodical posture audit that goes wider than a code review: it assesses whether
the right controls exist, are configured correctly, and are verifiable. Read-only —
inspect and document; never modify the target or run intrusive/mutating actions.

## Standards Anchors

- NIST SP 800-115 (Technical Guide to Information Security Testing and Assessment)
  — https://csrc.nist.gov/pubs/sp/800/115/final
- CIS Benchmarks — https://www.cisecurity.org/cis-benchmarks
- NIST SP 800-53 Rev5 (Security and Privacy Controls) —
  https://csrc.nist.gov/pubs/sp/800/53/r5/final
- OWASP Web Security Testing Guide (WSTG) —
  https://owasp.org/www-project-web-security-testing-guide/

## Phased Method (NIST SP 800-115)

Run the audit in four phases. Keep evidence for every claim.

### Phase 1 — Planning
- Define scope and boundaries: what repos, services, config files, and hosts are in
  and out of scope. Read-only inspection only; no live attack traffic.
- Identify the applicable baselines: which CIS Benchmark(s) map to the stack (Linux
  distro, Docker/Kubernetes, cloud provider, web server, database), and which
  NIST SP 800-53 control families are in play.
- State assumptions and the assurance level expected (baseline vs. defense-in-depth).

### Phase 2 — Discovery
Enumerate what exists, using `Glob`/`Grep` over the repo and read-only `Bash`
(e.g. listing files, printing versions, reading config — never changing state):
- **Components & topology** — services, containers, entry points, data stores,
  outbound integrations, exposed ports (from compose/manifests/IaC).
- **Configuration inventory** — web-server, container, orchestrator, cloud IaC
  (Terraform/CloudFormation), CI/CD pipelines, and app config/env files.
- **Identity & access surfaces** — auth mechanisms, role definitions, secrets
  references, service accounts.
- **Logging & monitoring surfaces** — what is logged, where, and whether sensitive
  data is present.

### Phase 3 — Analysis (map to controls)
Evaluate discovered configuration against the baselines. For each check record
PASS / FAIL / N/A with evidence and a control reference.

**CIS Benchmarks — two tiers:**
- **Level 1 (baseline)** — practical hardening that should not break functionality:
  disable unused services, enforce filesystem permissions, secure defaults, remove
  default/guest accounts, restrict SSH, patchable base images.
- **Level 2 (defense-in-depth)** — stricter controls for higher-sensitivity
  environments: mandatory access control, aggressive network segmentation, verbose
  audit logging, stricter cryptographic policy. Note where Level 2 is warranted.

**NIST SP 800-53 Rev5 control families — check coverage:**
- **AC (Access Control)** — least privilege, separation of duties, session control.
- **IA (Identification & Authentication)** — MFA, credential management, no shared accounts.
- **AU (Audit & Accountability)** — audit events, log protection, time sync, retention.
- **SC (System & Communications Protection)** — TLS, boundary protection, key management.
- **SI (System & Information Integrity)** — patching, input validation, monitoring.
- **CM (Configuration Management)** — baselines, least functionality, change control.
- **CP / IR** — backup/recovery and incident response readiness (note gaps).

**OWASP WSTG — for web-facing components,** walk the relevant test categories as a
checklist (configuration & deployment management, identity management,
authentication, authorization, session management, input validation, error
handling, cryptography, business logic, client-side). Mark each applicable test as
covered/gap; deep code-level injection/access-control work belongs to the
`security-review` skill — reference it rather than duplicating it here.

### Phase 4 — Reporting
Assemble findings by domain with severity and remediation, mapped to controls.

## Output

A phased audit report:

1. **Scope & Baselines** — what was audited, which CIS/800-53/WSTG references applied,
   assumptions and exclusions.
2. **Findings by domain** — Access Control, Authentication, Crypto/Transport, Logging
   & Monitoring, Configuration/Hardening, Network Exposure, Data Handling. Each finding:
   `severity | evidence (file:line or config location) | control ref (CIS item /
   800-53 family / WSTG test) | remediation`.
3. **Control coverage summary** — table of families/benchmarks checked with
   PASS/FAIL/N/A counts.
4. **Residual / Unverified** — items needing runtime, environment, or privileged
   access to confirm; assumptions made; anything out of read-only reach. Do not
   claim a control is satisfied without evidence.
