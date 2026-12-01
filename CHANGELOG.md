# Changelog

All notable changes to the `agentic-security` skill are recorded here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/). The skill uses
[Semantic Versioning](https://semver.org/). See the README for the bump rules.

## [2.1.0] — 2026-12-01

Sources:

- OWASP "Agentic AI – Threats and Mitigations" v1.1 (2025-12)
- OWASP "Securing Agentic Applications V2" v2.0 (2026-10)

### Added

- `sources/` has the T&M v1.1 PDF. `SHA256SUMS` and the README Sources table include it.
- T&M scenarios that were missing: T4 memory cascade failure, T5 foreign-exchange
  misinformation, T7 goal-driven lethal decision, T7 restricted-material orders, T9 identity
  shifting across platforms.
- T&M mitigations as indicators: T1 memory-store authentication, T5 validation before
  critical decisions, T6 reflection bounds and an independent behavior auditor, T7 red-team
  and deception testing, T13 controlled hosting and red teaming, T17 build environments,
  pipeline authentication, and test/production separation (from the Replit incident).
- Playbook 1 proactive controls: bounded reflection and behavioral auditing (T&M T6).
- `threat-taxonomy.md`: worked examples from the T&M example threat models (enterprise
  copilot, smart-home cameras, RPA expense workflow) and a note on two T&M inconsistencies.
  The design workflow points to the worked examples.

### Changed

- The cross-agent recursive tool-execution detective control moved from Playbook 3 to
  Playbook 4, where T&M puts it.
- T9 uses the full T&M v1.1 name, "Identity Spoofing & Impersonation / Agent Identity
  Compromise", and names Microsoft Entra Agent ID as an example.
- SKILL.md uses the T&M name "Agentic Threat Decision Path". It marks T3 and T16 under Q4
  and the broader Q5 wording as skill additions, not T&M content.

## [2.0.0] — 2026-11-26

Sources:

- OWASP "Agentic AI – Threats and Mitigations" v1.1 (2025-12)
- OWASP "Securing Agentic Applications V2" v2.0 (2026-10) — new

### Added

- `references/architecture-and-capabilities.md`: key components KC1–KC6 with sub-codes,
  KC4 memory blast radius, KC6 limited vs extensive agency, KC → threat map, control plane,
  identity and delegation (effective scope, OBO, PKCE, depth limits, intent binding), Rule
  of Two with the capability control matrix, KC6.1–KC6.6 controls, coding and computer-use
  agent guardrails, architecture deltas, agent-card pinning.
- `references/runtime-controls.md`: context-admission and action-execution gates, memory
  integrity limits, execution integrity, 18 security hooks with 5 dispositions and the
  fail-closed rule, guardrail placement, circuit breakers, MCP tool lifecycle (provenance
  record, signed catalog, hash pinning, approval TTL, poisoning scan, asset access matrix),
  deployment enforcement.
- `references/assurance.md`: assurance chain and case, design-time scope, revalidation
  triggers, behavioral failure types, trajectory deviation types.
- Key-component line and "Look for (SAA v2)" indicators for each of T1–T17.
- "Implementation (SAA v2)" block for each mitigation playbook.
- SKILL.md principles 6 (capabilities compose) and 7 (controls must see the action first
  and fail closed); six new rationalizations; SAA severity rules.
- Workflows: KC mapping, Rule-of-Two gate, hook-coverage analysis, tool lifecycle and
  delegation checks, repo-level agent config checks; design Phase 5 (assurance scope);
  review lists the revalidation triggers that a change fires.
- Report templates: key-component map, Rule-of-Two table, hook-coverage table, circuit
  breaker section, assurance scope section, "Key component" field in findings.
- `sources/` with the SAA V2 PDF and `SHA256SUMS`; Sources table and versioning rules in
  the README; this changelog; `metadata.version` in SKILL.md.

### Changed

- Design workflow has six phases. The deliverable phase is now Phase 6.
- SKILL.md Phase 3 has six checks (adds Rule-of-Two and hook-coverage checks).
- The finding format requires a key component and the enforcement point of each control.
- Review route scopes the KC map, Rule-of-Two table, and hook-coverage table to what the
  change touches. The review template has scoped Rule-of-Two and hook-coverage sections and
  cites revalidation triggers by their number in `assurance.md` §5.
- Critical severity examples include attacker-written messages sent to third parties from a
  trusted identity. An observe-only callback counts as no gate. Its enforcement gap goes in
  the attack-path finding; its logging gap is a separate T8 finding.
- In-session conversation history counts as KC4.1 memory for Q2. A single agent loop is
  tagged `KC2.1 (single loop)`.

## [1.0.0] — 2026-07-18

Sources:

- OWASP "Agentic AI – Threats and Mitigations" v1.1 (2025-12)

### Added

- Initial skill: intake with the Q1–Q6 decision path, design/audit/review workflows,
  T1–T17 taxonomy with indicators, 6 mitigation playbooks, report templates, coverage
  matrix, severity scale.

[2.1.0]: https://github.com/Ramarti/agentic-security-skill/compare/v2.0.0...v2.1.0
[2.0.0]: https://github.com/Ramarti/agentic-security-skill/compare/v1.0.0...v2.0.0
[1.0.0]: https://github.com/Ramarti/agentic-security-skill/releases/tag/v1.0.0
