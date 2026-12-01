---
name: agentic-security
description: "Threat models, audits, and reviews agentic AI systems using the OWASP Agentic AI Threats and Mitigations v1.1 taxonomy (T1-T17) and the OWASP Securing Agentic Applications V2 implementation guide (key components KC1-KC6, Rule of Two, security hooks, circuit breakers, MCP tool lifecycle, assurance). Use when designing a new AI agent or multi-agent architecture securely, auditing an existing agent system or codebase, threat modeling agents, or reviewing changes to agent code, tools, MCP/A2A integrations, agent memory, hooks/guardrails, or human-in-the-loop controls. Triggers: agentic security, agent threat model, audit agent, review agent security, MCP security, A2A security, multi-agent security, memory poisoning, tool misuse, agent hijacking, excessive agency, lethal trifecta, rule of two, rug pull."
allowed-tools:
  - Read
  - Glob
  - Grep
  - Write
  - Bash
  - Task
  - AskUserQuestion
  - TodoWrite
metadata:
  version: "2.1.0"
  sources:
    - "OWASP Agentic AI - Threats and Mitigations v1.1 (2025-12)"
    - "OWASP Securing Agentic Applications V2 v2.0 (2026-10)"
---

# Agentic AI Security: Design, Audit, and Review

Skill version 2.1.0. This skill applies two OWASP GenAI Security Project documents:

- **"Agentic AI - Threats and Mitigations" v1.1** (December 2025, "T&M"). It gives the
  threat taxonomy: 17 agentic threats (T1-T17) and 6 mitigation playbooks. It says *what*
  can go wrong.
- **"Securing Agentic Applications V2" v2.0** (October 2026, "SAA"). It gives the
  implementation guide: key components (KC1-KC6), capability composition, enforcement
  hooks, circuit breakers, tool supply chain, and assurance. It says *how* to build and
  check the controls. It uses the same T1-T17 IDs.

## Essential Principles

1. **Threats follow capabilities, not code size.** A threat applies because the system has a
   capability (memory, tools, multi-agent communication, HITL), not because the code looks
   suspicious. Always establish which capabilities exist FIRST (Phase 1 intake), then derive
   the applicable threat set from the Agentic Threat Decision Path (T&M). Skipping intake
   produces both false positives (flagging T12 in a single-agent system) and missed threats.

2. **Every applicable threat gets a verdict.** The output must contain a coverage matrix where
   each of T1-T17 is marked either N/A (with the capability-based reason), Assessed-OK (with
   evidence), or Finding (with location and severity). An unlisted threat is an unexamined
   threat, and unexamined threats are how audits fail silently.

3. **Agents are confused deputies by default.** An agent typically holds more privilege than
   the content it reads. Any place untrusted data (web pages, emails, tool outputs, RAG
   documents, inter-agent messages) enters the context is a control-flow injection point, not
   just a data-quality issue. Trace privilege, not just data. Prompt roles and delimiters are
   provenance cues, not security boundaries. Authorization must be deterministic and must run
   outside the model, at the action sink (SAA §2.7.1).

4. **Mitigations come in three layers.** Each playbook classifies controls as proactive
   (prevention), reactive (response), and detective (monitoring). A finding is only fully
   remediated when the recommendation covers prevention AND detection — a blocked attack you
   cannot see is a paused attack.

5. **Agentic threats extend, not replace, the LLM Top 10.** T1-T17 cover what is new in
   agentic systems. Prompt injection (LLM01), supply chain (LLM03), RAG/embedding weaknesses
   (LLM08), and unbounded consumption (LLM10) still apply underneath; flag them when seen but
   anchor findings to the agentic threat they enable.

6. **Capabilities compose.** Check the combination of capabilities, not each tool alone. An
   agent or path that processes untrusted input, reaches sensitive data, and communicates
   externally is a Lethal Trifecta. Apply the Rule of Two: remove a leg or split the legs
   across separately authorized components. HITL and monitoring support this rule. They do
   not replace it (SAA §2.7.3).

7. **A control must see the action before it runs, and it must fail closed.** A guardrail
   that cannot observe a tool call before execution is documentation, not a defense. A hook
   that allows the action when it errors or times out can be bypassed. Check where each
   control is enforced and what it does on failure (SAA §3.3.7).

## When to Use

- Designing a new agent, copilot, or multi-agent system and deciding on security controls
- Performing a security audit of an existing agentic codebase or deployment
- Threat modeling an agentic architecture (producing a threat model document)
- Reviewing a PR/diff that touches agent loops, tool definitions, memory, prompts, hooks,
  guardrails, or MCP/A2A integrations
- Evaluating an agent framework integration (LangChain, CrewAI, AutoGen, Claude Agent SDK,
  MCP servers) before adoption
- Reviewing coding-agent or computer-use setups, including repo-level agent config files

## When NOT to Use

- Pure LLM application issues with no agency (prompt-only apps): use the OWASP LLM Top 10
  directly
- Generic web/API security with no AI component: use `/security-review` or standard OWASP
  Top 10 practice
- Static-analysis vulnerability hunting in non-agent code: use the `semgrep` or `codeql`
  skills
- Supply-chain health of ordinary dependencies: use the `supply-chain-risk-auditor` skill
  (do use this skill for agent-specific supply chain: prompts, tool metadata, MCP servers,
  skills, repo-level agent config)
- Red-team execution (attack recipes, tools, benchmarks): use the OWASP Agentic AI Red
  Teaming Guide; this skill only scopes and checks what red teaming should test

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

   Q1–Q6 follow T&M decision-path Steps 1–6. Two mappings are the skill's own: Q4 adds T3
   and T16 (the Playbook 4 threat set; T&M Step 4 lists only T9), and Q5 also covers humans
   who only consume outputs (T&M Step 5 asks whether the agent needs human engagement).

   Nearly every LLM agent answers YES to Q1; Q1 threats are almost never N/A.
   In-session conversation history counts as memory (KC4.1) for Q2. With no persistent
   store, assess T1 and T5 in their short-term form (multi-turn fragmentation, in-context
   reinforcement). Do not mark them N/A only because "there is no memory store".

3. Map the system to key components with `{baseDir}/references/architecture-and-capabilities.md`
   §1. Q1-Q6 decide which threats apply. The KC map decides where they apply and how large
   the blast radius is. Record:
   - The KC1-KC6 elements present, with sub-codes.
   - The KC4 memory type (KC4.1-KC4.6) of each store.
   - The KC6 capabilities, and for each one whether it is limited or extensive.

4. Run the Rule-of-Two check (`architecture-and-capabilities.md` §6). For each agent, mark
   the three legs: untrusted input, sensitive data, external communication or state change.
   An agent with all three legs is a design or audit item. It is not N/A.

5. Record the profile as a todo list: one todo per applicable threat cluster, one for the
   Rule-of-Two table, one for hook coverage, and one for the final coverage matrix. The
   Review route scopes steps 3-5 to what the change touches (see `workflows/review.md`).

Exit: route chosen; capability profile, KC map, and Rule-of-Two table written down;
applicable threat set (subset of T1-T17) enumerated with N/A reasons for the excluded ones.

## Phase 2: Execute the route

Entry: Phase 1 complete.

1. Read the workflow file for the chosen route and follow it exactly, phase by phase.
2. While working, look up these references:
   - Threat details (descriptions, attack scenarios, LLM Top 10 mappings, indicators) in
     `{baseDir}/references/threat-taxonomy.md`.
   - Control recommendations in `{baseDir}/references/mitigation-playbooks.md`.
   - Enforcement detail (where and how a control runs) in
     `{baseDir}/references/runtime-controls.md`.
   - Cite threats by ID (e.g., "T2 Tool Misuse") and SAA guidance by section
     (e.g., "SAA §6.4.3") in all outputs.

Exit: the route's deliverable exists (design doc / audit report / review findings).

## Phase 3: Verify coverage

Entry: route deliverable drafted.

1. Check the coverage matrix: all 17 threats present, each marked N/A / Assessed-OK /
   Finding, no blanks. (Review route exception: the matrix is scoped to threats whose
   surface the change touches, plus an explicit "Unaffected" line for the rest.)
2. For each N/A, confirm the justification is capability-based ("single agent, no
   inter-agent communication"), not effort-based ("didn't get to it").
3. For each Finding, confirm it has: threat ID, key component, concrete location or design
   element, severity, failure scenario, and a mitigation citing the relevant playbook.
4. Re-check the two most commonly missed surfaces: T15 Human Manipulation (agent output is
   rendered to humans who trust it — links, instructions, summaries) and T8 Repudiation
   (are agent actions logged well enough to reconstruct an incident?).
5. Confirm the Rule-of-Two table has a verdict for each agent. Each trifecta has a
   finding, a split, or a named owner who accepts the risk.
6. Confirm the hook-coverage table states, for each consequential action path, the hook
   that gates it and whether the hook fails closed. A path with no hook is a gap.

Exit: deliverable passes all six checks.

## Severity classification (use exactly this scale)

| Severity | Criteria |
|---|---|
| Critical | Untrusted input can trigger unauthorized actions with real-world effect (data exfiltration, funds movement, destructive tool call, attacker-written messages sent to third parties from a trusted identity) without human approval |
| High | Untrusted input can corrupt agent state/goals/memory persistently, or bypass an existing approval/identity control |
| Medium | Weakness requires privileged position or user interaction, or is detection/traceability failure (T8) enabling other attacks to go unnoticed |
| Low | Defense-in-depth gap with no direct path to impact; hardening recommendation |

Severity rules from SAA:

- A Lethal Trifecta with no deterministic egress or information-flow control is at least
  High. It is Critical when the exfiltration needs no human approval.
- A path to a consequential action that bypasses every hook, or a hook that fails open,
  gets the severity of the action behind it. It does not get the severity of a logging gap.
  Report it under the threat that the gate was meant to stop, in the same finding as that
  threat's attack path. An observe-only callback counts as no gate.
- Report the logging and attribution part of the same control as a separate T8 finding
  (Medium by default).
- Escalate a memory finding one level when the store is KC4.4-KC4.6 (shared across agents
  and sessions, or across users).

## Rationalizations to Reject

| Rationalization | Why it's wrong |
|---|---|
| "The system prompt tells the agent not to do that" | Prompts are guidance, not a security boundary. Injected content routinely overrides them. Controls must live outside the model (tool allowlists, sandboxes, approval gates). |
| "The tool API already validates inputs" | T2/T3 attacks stay within granted permissions — agents chain individually-valid calls into invalid outcomes. Check what the *combination* of tools permits. |
| "There's a human in the loop, so it's fine" | HITL is itself an attack surface (T10 flooding, T15 manipulation). Verify the human can actually evaluate what they approve, at the volume they receive it. |
| "It's read-only, no harm possible" | Read + any output channel (message, link rendering, calendar invite, commit) = exfiltration path. T2's canonical scenario is read-then-send. |
| "The MCP server / framework is popular, so it's vetted" | T17: agent supply chain (prompts, tool metadata, MCP servers) is newer and less audited than package registries. Popularity is not provenance. |
| "We log everything already" | T8 requires logs that attribute *agent decisions* (which tool, why, triggered by what input), are tamper-resistant, and survive the agent itself being compromised. |
| "The output matches the schema, so the action is allowed" | Schema conformance is not authorization. Authorize each normalized operation against actor, intent, target, and policy at the sink (SAA §3.1.7). |
| "Memory records are HMAC-protected, so they are safe" | An integrity check proves the record did not change. It does not prove the content is safe. Poison written through a legitimate path keeps a valid hash (SAA §3.1.6). |
| "Our AI gateway catches prompt injection" | A gateway has no session history. It misses multi-turn and indirect injection that arrives through tools and retrieval (SAA §3.3.2). |
| "We approved that MCP server already" | Approval is for one definition at one time. Tool descriptions can change after approval (rug pull). Hash-pin, re-check each session, and expire approvals (SAA §6.4.3). |
| "The framework callback blocks bad tool calls" | Many framework callbacks only observe. They cannot fail closed. Enforce in a synchronous wrapper or at a proxy (SAA §3.3.7). |
| "The repo's `CLAUDE.md` / `mcp.json` is part of our code" | Repo-level agent config travels with every clone and fork. It can change prompts, tools, MCP servers, and endpoints. Treat it as untrusted until a user approves it (SAA §5.5.1). |

## Reference Index

| File | Content |
|---|---|
| `{baseDir}/references/threat-taxonomy.md` | Full T1-T17 taxonomy: descriptions, attack scenarios, key components, code-level indicators (T&M and SAA), LLM Top 10 mappings |
| `{baseDir}/references/mitigation-playbooks.md` | 6 mitigation playbooks with proactive/reactive/detective controls, mapped to threats, each with SAA implementation pointers |
| `{baseDir}/references/architecture-and-capabilities.md` | KC1-KC6 model, KC → threat map, control plane, identity and delegation, Rule of Two, per-capability controls, coding-agent guardrails |
| `{baseDir}/references/runtime-controls.md` | Validation gates, memory integrity, execution integrity, security hooks, guardrail placement, circuit breakers, MCP tool lifecycle, deployment enforcement |
| `{baseDir}/references/assurance.md` | Assurance chain, design-time scope, revalidation triggers, behavioral and trajectory testing |
| `{baseDir}/references/report-templates.md` | Output templates: threat model document, audit report, review findings, coverage matrix |

| Workflow | Purpose |
|---|---|
| `{baseDir}/workflows/design.md` | Secure-by-design process for new agentic systems |
| `{baseDir}/workflows/audit.md` | Full audit of an existing agentic system/codebase |
| `{baseDir}/workflows/review.md` | Targeted review of a change, PR, or single component |

## Success Criteria

- [ ] Capability profile (Q1-Q6) established before any threat claims
- [ ] KC1-KC6 map and per-agent Rule-of-Two table in the deliverable (Review route: scoped
      to the agents the change touches)
- [ ] Coverage matrix covers all of T1-T17 with no blanks (Review route: in-scope TIDs plus
      the Unaffected line)
- [ ] Every finding cites a threat ID, key component, location, severity, failure scenario,
      and mitigation
- [ ] Every mitigation recommendation includes both a preventive and a detective control,
      and says where it is enforced
- [ ] Hook coverage stated for every consequential action path (Review route: paths the
      change adds or modifies)
- [ ] N/A verdicts are justified by absent capabilities, not skipped work
- [ ] Deliverable uses the matching template from report-templates.md
