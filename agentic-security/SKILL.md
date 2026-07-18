---
name: agentic-security
description: "Threat models, audits, and reviews agentic AI systems using the OWASP Agentic AI Threats and Mitigations v1.1 taxonomy (T1-T17). Use when designing a new AI agent or multi-agent architecture securely, auditing an existing agent system or codebase, threat modeling agents, or reviewing changes to agent code, tools, MCP/A2A integrations, agent memory, or human-in-the-loop controls. Triggers: agentic security, agent threat model, audit agent, review agent security, MCP security, A2A security, multi-agent security, memory poisoning, tool misuse, agent hijacking, excessive agency."
allowed-tools:
  - Read
  - Glob
  - Grep
  - Write
  - Bash
  - Task
  - AskUserQuestion
  - TodoWrite
---

# Agentic AI Security: Design, Audit, and Review

Apply the OWASP GenAI Security Project's "Agentic AI - Threats and Mitigations" v1.1
(December 2025) to design secure agentic systems, audit existing ones, and review changes.
The taxonomy defines 17 agentic threats (T1-T17) and 6 mitigation playbooks.

## Essential Principles

1. **Threats follow capabilities, not code size.** A threat applies because the system has a
   capability (memory, tools, multi-agent communication, HITL), not because the code looks
   suspicious. Always establish which capabilities exist FIRST (Phase 1 intake), then derive
   the applicable threat set from the Threat Applicability Decision Path. Skipping intake
   produces both false positives (flagging T12 in a single-agent system) and missed threats.

2. **Every applicable threat gets a verdict.** The output must contain a coverage matrix where
   each of T1-T17 is marked either N/A (with the capability-based reason), Assessed-OK (with
   evidence), or Finding (with location and severity). An unlisted threat is an unexamined
   threat, and unexamined threats are how audits fail silently.

3. **Agents are confused deputies by default.** An agent typically holds more privilege than
   the content it reads. Any place untrusted data (web pages, emails, tool outputs, RAG
   documents, inter-agent messages) enters the context is a control-flow injection point, not
   just a data-quality issue. Trace privilege, not just data.

4. **Mitigations come in three layers.** Each playbook classifies controls as proactive
   (prevention), reactive (response), and detective (monitoring). A finding is only fully
   remediated when the recommendation covers prevention AND detection — a blocked attack you
   cannot see is a paused attack.

5. **Agentic threats extend, not replace, the LLM Top 10.** T1-T17 cover what is new in
   agentic systems. Prompt injection (LLM01), supply chain (LLM03), RAG/embedding weaknesses
   (LLM08), and unbounded consumption (LLM10) still apply underneath; flag them when seen but
   anchor findings to the agentic threat they enable.

## When to Use

- Designing a new agent, copilot, or multi-agent system and deciding on security controls
- Performing a security audit of an existing agentic codebase or deployment
- Threat modeling an agentic architecture (producing a threat model document)
- Reviewing a PR/diff that touches agent loops, tool definitions, memory, prompts, or
  MCP/A2A integrations
- Evaluating an agent framework integration (LangChain, CrewAI, AutoGen, Claude Agent SDK,
  MCP servers) before adoption

## When NOT to Use

- Pure LLM application issues with no agency (prompt-only apps): use the OWASP LLM Top 10
  directly
- Generic web/API security with no AI component: use `/security-review` or standard OWASP
  Top 10 practice
- Static-analysis vulnerability hunting in non-agent code: use the `semgrep` or `codeql`
  skills
- Supply-chain health of ordinary dependencies: use the `supply-chain-risk-auditor` skill
  (do use this skill for agent-specific supply chain: prompts, tool metadata, MCP servers)

## Phase 1: Intake (shared by all routes)

Entry: user has asked to design, audit, threat model, or review an agentic system.

1. Identify the route:

| User intent | Route | Workflow file |
|---|---|---|
| "design", "architect", "build securely", threat model a spec/greenfield system | Design | `{baseDir}/workflows/design.md` |
| "audit", "assess", threat model an existing system/codebase | Audit | `{baseDir}/workflows/audit.md` |
| "review this PR/diff/change", specific component or integration | Review | `{baseDir}/workflows/review.md` |

   Default: if the request is ambiguous but a codebase exists, take the Audit route; if only
   an idea/spec exists, take the Design route.

2. Build the capability profile. Answer the six decision-path questions — from the spec
   (Design) or from the code (Audit/Review; use Glob/Grep to confirm, do not assume):

| # | Question | If YES, these threats apply |
|---|---|---|
| Q1 | Does the agent independently plan/reason toward goals? | T6 Intent Breaking & Goal Manipulation, T7 Misaligned & Deceptive Behaviors, T8 Repudiation & Untraceability |
| Q2 | Does it rely on stored memory (short/long-term, vector DB, shared)? | T1 Memory Poisoning, T5 Cascading Hallucination Attacks |
| Q3 | Does it execute actions via tools, code execution, or external integrations? | T2 Tool Misuse, T3 Privilege Compromise, T4 Resource Overload, T11 Unexpected RCE, T16 Insecure Inter-Agent Protocol Abuse (MCP/A2A), T17 Supply Chain Compromise |
| Q4 | Does it rely on authentication/identity for users, tools, or services? | T3 Privilege Compromise, T9 Identity Spoofing & Impersonation, T16 |
| Q5 | Do humans oversee, approve, or consume its outputs? | T10 Overwhelming Human-in-the-Loop, T15 Human Manipulation |
| Q6 | Do multiple agents interact? | T12 Agent Communication Poisoning, T13 Rogue Agents, T14 Human Attacks on Multi-Agent Systems |

   Nearly every LLM agent answers YES to Q1; Q1 threats are almost never N/A.

3. Record the profile as a todo list: one todo per applicable threat cluster, plus one for
   the final coverage matrix.

Exit: route chosen, capability profile written down, applicable threat set (subset of
T1-T17) enumerated with N/A reasons for the excluded ones.

## Phase 2: Execute the route

Entry: Phase 1 complete.

1. Read the workflow file for the chosen route and follow it exactly, phase by phase.
2. While working, look up threat details (descriptions, attack scenarios, LLM Top 10
   mappings) in `{baseDir}/references/threat-taxonomy.md` and control recommendations in
   `{baseDir}/references/mitigation-playbooks.md`. Cite threats by ID (e.g., "T2 Tool
   Misuse") in all outputs.

Exit: the route's deliverable exists (design doc / audit report / review findings).

## Phase 3: Verify coverage

Entry: route deliverable drafted.

1. Check the coverage matrix: all 17 threats present, each marked N/A / Assessed-OK /
   Finding, no blanks. (Review route exception: the matrix is scoped to threats whose
   surface the change touches, plus an explicit "Unaffected" line for the rest.)
2. For each N/A, confirm the justification is capability-based ("single agent, no
   inter-agent communication"), not effort-based ("didn't get to it").
3. For each Finding, confirm it has: threat ID, concrete location or design element,
   severity, failure scenario, and a mitigation citing the relevant playbook.
4. Re-check the two most commonly missed surfaces: T15 Human Manipulation (agent output is
   rendered to humans who trust it — links, instructions, summaries) and T8 Repudiation
   (are agent actions logged well enough to reconstruct an incident?).

Exit: deliverable passes all four checks.

## Severity classification (use exactly this scale)

| Severity | Criteria |
|---|---|
| Critical | Untrusted input can trigger unauthorized actions with real-world effect (data exfiltration, funds movement, destructive tool call) without human approval |
| High | Untrusted input can corrupt agent state/goals/memory persistently, or bypass an existing approval/identity control |
| Medium | Weakness requires privileged position or user interaction, or is detection/traceability failure (T8) enabling other attacks to go unnoticed |
| Low | Defense-in-depth gap with no direct path to impact; hardening recommendation |

## Rationalizations to Reject

| Rationalization | Why it's wrong |
|---|---|
| "The system prompt tells the agent not to do that" | Prompts are guidance, not a security boundary. Injected content routinely overrides them. Controls must live outside the model (tool allowlists, sandboxes, approval gates). |
| "The tool API already validates inputs" | T2/T3 attacks stay within granted permissions — agents chain individually-valid calls into invalid outcomes. Check what the *combination* of tools permits. |
| "There's a human in the loop, so it's fine" | HITL is itself an attack surface (T10 flooding, T15 manipulation). Verify the human can actually evaluate what they approve, at the volume they receive it. |
| "It's read-only, no harm possible" | Read + any output channel (message, link rendering, calendar invite, commit) = exfiltration path. T2's canonical scenario is read-then-send. |
| "The MCP server / framework is popular, so it's vetted" | T17: agent supply chain (prompts, tool metadata, MCP servers) is newer and less audited than package registries. Popularity is not provenance. |
| "We log everything already" | T8 requires logs that attribute *agent decisions* (which tool, why, triggered by what input), are tamper-resistant, and survive the agent itself being compromised. |

## Reference Index

| File | Content |
|---|---|
| `{baseDir}/references/threat-taxonomy.md` | Full T1-T17 taxonomy: descriptions, attack scenarios, code-level indicators, LLM Top 10 mappings |
| `{baseDir}/references/mitigation-playbooks.md` | 6 mitigation playbooks with proactive/reactive/detective controls, mapped to threats |
| `{baseDir}/references/report-templates.md` | Output templates: threat model document, audit report, review findings, coverage matrix |

| Workflow | Purpose |
|---|---|
| `{baseDir}/workflows/design.md` | Secure-by-design process for new agentic systems |
| `{baseDir}/workflows/audit.md` | Full audit of an existing agentic system/codebase |
| `{baseDir}/workflows/review.md` | Targeted review of a change, PR, or single component |

## Success Criteria

- [ ] Capability profile (Q1-Q6) established before any threat claims
- [ ] Coverage matrix covers all of T1-T17 with no blanks
- [ ] Every finding cites a threat ID, location, severity, failure scenario, and mitigation
- [ ] Every mitigation recommendation includes both a preventive and a detective control
- [ ] N/A verdicts are justified by absent capabilities, not skipped work
- [ ] Deliverable uses the matching template from report-templates.md
