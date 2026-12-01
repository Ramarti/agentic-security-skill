# agentic-security — a Claude Code skill for securing agentic AI systems

A [Claude Code](https://claude.com/claude-code) skill to **design, audit, and review
agentic AI systems**. It uses two OWASP GenAI Security Project documents:

- [Agentic AI – Threats and Mitigations](https://genai.owasp.org/resource/agentic-ai-threats-and-mitigations/)
  v1.1 (December 2025): the threat taxonomy (T1–T17) and the mitigation playbooks.
- [Securing Agentic Applications V2](https://genai.owasp.org/resource/securing-agentic-applications-v2/)
  v2.0 (October 2026): the implementation guide (key components, capability composition,
  enforcement hooks, circuit breakers, tool supply chain, assurance).

Current skill version: **2.1.0**. See [CHANGELOG.md](CHANGELOG.md).

The skill encodes the 17 agentic threats (T1–T17), the agentic threat decision path,
the 6 mitigation playbooks, and the SAA implementation controls as a workflow with three
routes:

| Route | Use for | Deliverable |
|---|---|---|
| **Design** | New or redesigned agentic systems | Threat model, testable security requirements, assurance scope |
| **Audit** | Existing agent codebases/deployments | Audit report with findings, severities, and remediation order |
| **Review** | PRs, diffs, or single components (tools, MCP servers, memory, prompts, hooks) | Review verdict with scoped findings and revalidation triggers |

Every deliverable includes these items:

- A **coverage matrix**: each of the 17 threats gets an explicit verdict (N/A with a
  capability-based reason, Assessed-OK with evidence, or a Finding).
- A **key-component map** (KC1–KC6).
- A **Rule-of-Two table**: which agents combine untrusted input, sensitive data, and
  external communication.
- A **hook-coverage table** (design and audit): which control gates each consequential
  action, and whether it fails closed.

## Installation

Copy the `agentic-security/` directory into your skills folder:

```sh
# Project skill (this repo only)
cp -R agentic-security /path/to/your/repo/.claude/skills/

# Personal skill (all projects)
cp -R agentic-security ~/.claude/skills/
```

To install a specific version, check out its tag first (for example `git checkout v2.0.0`).

Then invoke it with `/agentic-security`, or let it trigger automatically on requests like
"threat model this agent", "audit this MCP integration", or "review this tool change".

## Structure

```
agentic-security/
├── SKILL.md                              # Intake, routing, Q1–Q6 profile, KC map, Rule of Two, severity
├── references/
│   ├── threat-taxonomy.md                # T1–T17: scenarios, key components, indicators (T&M + SAA)
│   ├── mitigation-playbooks.md           # 6 playbooks + SAA implementation pointers
│   ├── architecture-and-capabilities.md  # KC1–KC6, identity/delegation, Rule of Two, KC6 controls (SAA §2, §4, §5)
│   ├── runtime-controls.md               # Validation gates, hooks, circuit breakers, MCP lifecycle (SAA §3, §6, §8, §9)
│   ├── assurance.md                      # Assurance scope, revalidation triggers, behavioral tests (SAA §7)
│   └── report-templates.md               # Threat model, audit report, and review output templates
└── workflows/
    ├── design.md                         # Secure-by-design process for new systems
    ├── audit.md                          # Full audit of an existing codebase
    └── review.md                         # Targeted change/PR review
sources/
├── OWASP-Agentic-AI-Threats-and-Mitigations-v1.1-2025-12.pdf
├── OWASP-Securing-Agentic-Applications-v2.0-2026-10.pdf
└── SHA256SUMS
```

## The 17 threats

T1 Memory Poisoning · T2 Tool Misuse · T3 Privilege Compromise · T4 Resource Overload ·
T5 Cascading Hallucination Attacks · T6 Intent Breaking & Goal Manipulation ·
T7 Misaligned & Deceptive Behaviors · T8 Repudiation & Untraceability ·
T9 Identity Spoofing & Impersonation · T10 Overwhelming Human-in-the-Loop ·
T11 Unexpected RCE and Code Attacks · T12 Agent Communication Poisoning ·
T13 Rogue Agents in Multi-Agent Systems · T14 Human Attacks on Multi-Agent Systems ·
T15 Human Manipulation · T16 Insecure Inter-Agent Protocol Abuse (MCP/A2A) ·
T17 Supply Chain Compromise

SAA V2 uses the same T1–T17 IDs. It adds no new threat IDs.

## Sources

The `sources/` directory keeps a copy of each source PDF. Verify the copies with:

```sh
cd sources && shasum -a 256 -c SHA256SUMS
```

| Document | Version | Published | Resource page | Local copy | SHA-256 | Retrieved | Used by |
|---|---|---|---|---|---|---|---|
| Agentic AI – Threats and Mitigations | 1.1 | 2025-12 | [genai.owasp.org](https://genai.owasp.org/resource/agentic-ai-threats-and-mitigations/) | `sources/OWASP-Agentic-AI-Threats-and-Mitigations-v1.1-2025-12.pdf` (53 pp) | `65e3bd59f99c411b055c6caf2bac96ab361dff8c010e4bef532a593ce10345ff` | 2026-12-01 | `threat-taxonomy.md`, `mitigation-playbooks.md`, `SKILL.md` (Q1–Q6, severity) |
| Securing Agentic Applications V2 | 2.0 | 2026-10 (page dated 2026-11-10) | [genai.owasp.org](https://genai.owasp.org/resource/securing-agentic-applications-v2/) | `sources/OWASP-Securing-Agentic-Applications-v2.0-2026-10.pdf` (106 pp) | `e88b904f8b50a5dfeede6c181e42dd69c49748dc7caeb6d80d75750703454ecf` | 2026-11-25 | `architecture-and-capabilities.md`, `runtime-controls.md`, `assurance.md`, SAA lines in `threat-taxonomy.md` and `mitigation-playbooks.md`, workflows |

Note on T&M v1.1: the OWASP download needs a browser form, so a script cannot fetch it.
The resource page still shows the v1.0 publication date (2025-02-17). The PDF cover says
Version 1.1, December 2025.

Known defects in SAA V2 v2.0 (the skill cites the correct sections):

- §3.3.7 refers to "6.4.6 Skill hardening". The document has no §6.4.6.
- §6.4.2 refers to the provenance record as "6.4.0". The correct section is §6.4.1.
- §2.2 maps key components to T1–T15 only. The skill maps T16 and T17 itself and marks
  that mapping as its own.

### Attribution

This skill is an adaptation of the two documents above:

> **OWASP GenAI Security Project — Agentic Security Initiative, "Agentic AI – Threats and
> Mitigations", Version 1.1, December 2025.**
> https://genai.owasp.org/resource/agentic-ai-threats-and-mitigations/

> **OWASP GenAI Security Project, "Securing Agentic Applications V2: A Builder & Defender's
> Guide", Version 2.0, October 2026.**
> https://genai.owasp.org/resource/securing-agentic-applications-v2/

The taxonomy, attack scenarios, mitigation playbooks, key-component model, and
implementation controls come from those documents. These parts were added for use as a
Claude Code skill: the workflow structure, the code-level indicators, the severity scale and
its SAA rules, the report templates, and the T16/T17 key-component mapping. Statements
derived from SAA cite their section as `SAA §x.y`. OWASP does not endorse this adaptation.

## Versioning

The skill uses [Semantic Versioning](https://semver.org/). The version is in the
`metadata.version` field of `agentic-security/SKILL.md`, in this README, and in a git tag
(`vX.Y.Z`) on the release commit.

| Change | Bump |
|---|---|
| A new source document or source version; a change to the deliverable format, workflow phases, or severity scale | Major |
| New indicators, controls, rationalizations, or reference content that keeps the output format | Minor |
| Fixes to wording, citations, typos, or links | Patch |

Each release has an entry in [CHANGELOG.md](CHANGELOG.md). The entry lists the source
documents and versions that the release is based on. When you update a source PDF, update
`sources/SHA256SUMS` and the Sources table in the same commit.

## License

Like the source documents, this work is licensed under
[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/). See [LICENSE](LICENSE).
The PDFs in `sources/` are unmodified copies of the OWASP documents, which are also
CC BY-SA 4.0.
