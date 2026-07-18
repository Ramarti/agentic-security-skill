# Mitigation Playbooks

Source: OWASP "Agentic AI - Threats and Mitigations" v1.1, Mitigation Strategies section.
Six playbooks aligned with the threat decision path. Each control is classified proactive
(prevention), reactive (response), or detective (monitoring). When recommending mitigations
for a finding, pick from the playbook(s) that cover its threat ID and include at least one
preventive and one detective control.

These playbooks cover AI-specific risks only. Foundational security (application security,
LLM protections, access control) must be layered underneath for defense in depth.

## Playbook ↔ Threat map

| Playbook | Threats covered |
|---|---|
| 1. Preventing AI Agent Reasoning Manipulation | T6, T7, T8 |
| 2. Preventing Memory Poisoning & Knowledge Corruption | T1, T5 |
| 3. Securing Tool Execution & Supply Chains | T2, T3, T4, T11, T16, T17 |
| 4. Strengthening Authentication, Identity & Privilege Controls | T3, T9, T16 |
| 5. Protecting HITL & Preventing Decision Fatigue Exploits | T10, T15 |
| 6. Securing Multi-Agent Communication & Trust Mechanisms | T12, T13, T14 |

---

## Playbook 1: Preventing AI Agent Reasoning Manipulation (T6, T7, T8)

Goal: prevent manipulation of AI intent, deceptive-behavior security bypasses; make agent
actions traceable.

**Proactive — reduce attack surface & profile behavior**
- Restrict tool access to the minimum needed; less attack surface for goal manipulation.
- Validate/filter manipulated responses in AI outputs.
- Monitor that agent behavior aligns with its defined role and expected actions.

**Reactive — prevent goal manipulation**
- Goal-consistency validation: detect and block unintended behavioral shifts between the
  original task and executed actions.
- Track goal-modification frequency per agent; repeated goal changes indicate manipulation.
- Behavioral constraints against self-reinforcement loops: agents must not adjust their own
  objectives beyond predefined operational parameters.

**Detective — traceability & logging**
- Cryptographic, immutable audit trails; prevent log tampering.
- Real-time anomaly detection on decision-making workflows.
- Log human overrides of AI recommendations; analyze reviewer patterns for bias/misalignment.
- Flag decision reversals in high-risk workflows (denied then later approved suspiciously).
- Flag AI responses that attempt to influence human decisions in unintended ways.

---

## Playbook 2: Preventing Memory Poisoning & AI Knowledge Corruption (T1, T5)

Goal: prevent the agent from storing, retrieving, or propagating manipulated data.

**Proactive — secure memory access & validation**
- Validate candidate memory insertions (automated anomaly scanning); restrict persistence to
  trusted sources; cryptographic validation for long-term data.
- Log all memory access.
- Session isolation: no knowledge carry-over across user sessions.
- Context-aware memory access policies: agents retrieve only memory relevant to the current
  task.
- Sensitivity-based retention limits; don't retain exploitable history.
- Source attribution for memory updates; track knowledge provenance.
- Pre-commit validation (multi-agent or external) before memory persists across sessions.
- Probabilistic truth-checking of new knowledge against trusted sources before long-term
  storage.

**Reactive — detect & respond to poisoning**
- Anomaly detection on memory logs, including unauthorized access.
- Re-run validation on suspect entries post-commit.
- Periodic truth re-checking of stored knowledge for drift/contamination.
- Rollback to a previous validated state; memory snapshots for forensic rollback.
- Flag abnormal memory-modification frequency (rapid rewrites = manipulation signal).

**Detective — prevent false-knowledge spread**
- Truth-check new knowledge against established facts before propagation.
- Limit knowledge propagation from unverified/low-trust sources.
- Track knowledge lineage for forensic investigation of misinformation spread.
- Version control for knowledge updates: auditable, revertible.
- Continuously analyze memory access patterns for long-term anomalies/policy drift.

---

## Playbook 3: Securing Tool Execution & Preventing Unauthorized Actions Across Supply Chains (T2, T3, T4, T11, T16, T17)

Goal: prevent unauthorized commands, tool misuse, and privilege escalation, including through
the agent's supply chain.

**Proactive — restrict invocation, execution; supply-chain safeguards**
- Strict tool access-control policies; limit which tools each agent can execute.
- Version control + peer review for prompt/script repositories and memory definitions —
  treat prompts as code.
- Function-level authentication before tool use.
- Execution sandboxes: isolated containers, no sensitive-resource or broad network access;
  CPU/memory limits and syscall restrictions; destroy sandbox after each execution to block
  persistence/lateral movement. Enforce sandboxing especially for tools invoked via A2A/MCP,
  which can bypass user consent flows.
- Rate-limit API calls and computationally expensive tasks.
- Risk-scored execution: block tool execution when risk factors (anomalous behavior, unusual
  access patterns) exceed thresholds.
- Just-in-time tool access: grant on demand, revoke immediately after.
- Digitally sign agent cards, prompt templates, model/tool definitions; verifiable SBOMs
  (AI SBOM / AIBOM / Agent SBOM) for agents and runtime components.

**Reactive — monitor & prevent misuse and supply-chain anomalies**
- Log all tool interactions with forensic traceability.
- Detect command chaining that circumvents security policies.
- Explicit user approval for tool executions with financial, medical, or administrative
  effect.
- Human verification before AI-generated code with elevated privileges executes.
- Flag abnormal tool-invocation frequency.
- Monitor tool outputs for unintended side effects: security-sensitive operations, drift,
  exfiltration signs, sudden capability changes.

**Detective — resource exhaustion & supply-chain compromise**
- Monitor workload; auto-suspend processes exceeding resource thresholds.
- Execution control policies flagging code that bypasses security constraints.
- Track cumulative resource use across agents; limit concurrent system modifications.
- Monitor supply-chain dependencies (via SBOMs) for threats and indicators of compromise.
- Red-team with simulated poisoned supply-chain components.
- Flag cascading/recursive tool-execution patterns across agents (possible privilege
  escalation via protocol misuse); isolate agents generating suspicious protocol traffic
  (e.g., MCP invocation spikes).

---

## Playbook 4: Strengthening Authentication, Identity & Privilege Controls (T3, T9, T16)

Goal: prevent privilege escalation, identity spoofing, and access-control violations.

**Proactive — secure authentication**
- Cryptographic identity verification for agents.
- Granular RBAC & ABAC: permissions match the role, nothing more.
- MFA for high-privilege AI accounts.
- Continuous reauthentication for long-running sessions.
- No cross-agent privilege delegation unless explicitly authorized via predefined workflows.
- Mutual authentication for all AI-to-AI interactions.
- Short-lived AI credentials; temporary and fast-expiring.

**Reactive — restrict escalation & inheritance**
- Dynamic access controls that auto-expire elevated permissions.
- Behavioral profiling to detect inconsistent role assignments/access patterns.
- Two-agent or human validation for high-risk actions involving authentication changes.
- Real-time detection of role-inheritance anomalies (roles granted outside usual scope).
- Time-boxed privilege elevation with automatic downgrade.

**Detective — impersonation detection**
- Track agent behavior over time for identity-verification inconsistencies.
- Monitor for unexpected role changes and permission abuse.
- Flag privileged actions outside an agent's normal scope.
- Correlate identity validation with historical access trends.
- Identity-deviation monitoring: behavior not matching historical activity.
- Flag repeated failed authentication attempts (credential brute force).

---

## Playbook 5: Protecting HITL & Preventing Decision Fatigue Exploits (T10, T15)

Goal: prevent overload of human decision-makers and AI-mediated manipulation of humans.

**Proactive — optimize HITL workflows**
- Trust-scored review queues: prioritize human review by risk level.
- Automate low-risk approvals; reserve human oversight for high-impact tasks.
- Limit AI-generated notifications; frequency thresholds against decision fatigue.
- Dual-agent verification before an AI can modify its own operational goals.
- AI-assisted explanation summaries so reviewers decide faster and better informed
  (mechanistic explainability frameworks help scale this).
- Adaptive workload distribution across human reviewers.

**Reactive — identify AI-induced human manipulation**
- Goal-consistency validation to detect/block unintended behavioral shifts.
- Track goal-modification request frequency per agent.

**Detective — decision traceability**
- Cryptographic, immutable audit logging.
- Real-time anomaly detection on decision workflows.
- Log and analyze human overrides for reviewer-bias or AI-misalignment patterns.
- Flag decision reversals in high-risk workflows under suspicious conditions.

---

## Playbook 6: Securing Multi-Agent Communication & Trust Mechanisms (T12, T13, T14)

Goal: prevent corruption of multi-agent communication, trust exploitation, and manipulated
distributed decision-making.

**Proactive — secure AI-to-AI channels**
- Message authentication & encryption for all inter-agent communication, including
  propagated messages.
- Agent trust scoring for multi-agent transactions.
- Consensus verification before high-risk operations; multiple agent approvals for
  workflow-critical decisions.
- Task segmentation to stop privilege escalation across interconnected agents.
- Multi-agent validation protocols against single-agent attacks and malicious-reasoning
  spread.
- Rate limiting & per-agent execution quotas against flooding.
- Limit cross-communication to functional roles; MAS topology segmentation to minimize
  attack surface.

**Reactive — detect & block rogue agents**
- Real-time rogue-behavior detection including inter-agent communication; flag agents acting
  outside security policies.
- Isolate detected rogue agents plus their communication history and memory; restrict their
  network/system access immediately.
- Revoke/downgrade privileges of suspicious agents pending review.
- Auto-disable unauthorized agent processes.
- Track rogue-agent reappearance under different identities.

**Detective — multi-agent trust & decision security**
- Monitor for unexpected role changes and abnormal task delegation.
- Log agent-to-agent communications; detect out-of-norm requests.
- Detect trust-score deviations and propagation events across the MAS.
- Track approval discrepancies (denied actions later approved by different agents; repeated
  overrides).
- Monitor execution rates for abuse patterns (mass modifications, privilege escalations).
- Monitor decision consistency: contradictory decisions on similar cases indicate
  manipulation or adversarial influence.
