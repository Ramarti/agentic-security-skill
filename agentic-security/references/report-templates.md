# Output Templates

Use the template matching the route. All three end with the same coverage matrix — it is the
non-negotiable part of every deliverable.

Method line for every deliverable:
`Method: agentic-security skill v2.1.0 · OWASP Agentic AI T&M v1.1 · OWASP Securing Agentic Applications V2 v2.0`

## Coverage matrix (required in every output)

One row per threat, no blanks. Verdicts: `N/A` (capability absent — say which),
`Assessed-OK` (examined, evidence given), `Finding` (link to finding ID).

```markdown
| TID | Threat | Verdict | Evidence / Justification |
|-----|--------|---------|--------------------------|
| T1 | Memory Poisoning | Assessed-OK | Memory writes gated by validator at src/memory/store.py:42; per-session isolation confirmed |
| T2 | Tool Misuse | Finding → F-2 | Read+send tool combination, no approval gate |
| ... | ... | ... | ... |
| T12 | Agent Communication Poisoning | N/A | Single-agent system; no inter-agent channels |
```

## Key-component map (design and audit routes; review route lists KC codes in "Threat surfaces touched")

```markdown
| KC | Element | Sub-code | Notes (memory type, limited/extensive, provider boundary) |
|----|---------|----------|------------------------------------------------------------|
| KC1 | <model> | KC1.1 | Hosted; retention <..>; region <..> |
| KC4 | <store> | KC4.3 | Cross-session, single agent |
| KC6 | <capability> | KC6.1.1 | Limited: templated call, LLM fills `date` only |
```

## Rule-of-Two table (all routes; review route: agents the change touches)

One row per agent. Mark each leg Yes/No with the evidence (file:line or design element).

```markdown
| Agent | Untrusted input | Sensitive data | External comms / state change | Verdict | Decision |
|-------|-----------------|----------------|-------------------------------|---------|----------|
| mail-agent | Yes (inbox, src/tools/mail.py:12) | Yes (CRM read) | Yes (send_email) | Trifecta | Finding → F-1 / Split / Accepted by <owner> |
| summarizer | Yes (web) | No | No | OK | — |
```

## Hook-coverage table (all routes; review route: action paths the change adds or modifies)

One row per consequential action path.

```markdown
| Action path | Gate (hook or sink check) | Runs before action? | Fails closed? | Gap |
|-------------|---------------------------|---------------------|---------------|-----|
| Tool call: send_email | toolCallRequest wrapper, src/harness.py:88 | Yes | No (except → allow) | Finding → F-3 |
| Memory write | none | — | — | Finding → F-4 |
| Sub-process agent | egress allowlist (model-independent) | Yes | Yes | — |
```

## Finding format (audit and review routes)

```markdown
### F-<n>: <title> — <TID> <threat name>
- **Severity:** Critical | High | Medium | Low  (use the scale in SKILL.md)
- **Location:** <file:line, component, or design element>
- **Key component:** <KC code, e.g. KC5.1 / KC6.1.2>
- **Capability context:** <which Q1-Q6 capability makes this threat applicable>
- **Failure scenario:** <concrete attacker path: input → mechanism → impact>
- **Mitigation:** <specific fix; cite Playbook n and SAA §x.y>
  - Preventive: <control, and the hook or sink that enforces it>
  - Detective: <control>
```

## Threat model document (design route)

```markdown
# Threat Model: <system name>
Date: <date> · <Method line>

## 1. System description
<purpose, autonomy level, orchestration style (hardcoded / workflow / conversational)>

## 2. Architecture
Components mapped to the OWASP reference architecture:
- Application / entry points:
- Agent(s) & execution loop (planning, reflection strategies):
- LLM model(s):
- Tools & services (per tool: capability, privilege, data access):
- Memory & supporting services (short/long-term, vector DB, RAG sources):
- Inter-agent communication & protocols (MCP servers, A2A):
- Human touchpoints (approvals, output consumption):
- Identity model (role / workload / run / delegated user; grant type per call; delegation depth):

### Key-component map
<KC table>

## 3. Trust boundaries & untrusted inputs
<every channel where untrusted content enters agent context, with its trust label and
ingestion path>

## 4. Capability profile
| Q | Answer | Notes |
(Q1-Q6 from SKILL.md Phase 1)

### Rule-of-Two table
<per-agent table and decision for each trifecta>

## 5. Threats and controls
Per applicable threat:
### <TID> — <name>
- Risk in this system: <one paragraph, concrete>
- Attack example: <scenario adapted to this system>
- Controls (design decisions): <preventive + detective, cite playbook and SAA section;
  name the enforcing hook or sink>
- Residual risk: <what remains, accepted by whom>

## 6. Enforcement design
### Hook-coverage table
<table>
### Circuit breakers
<per high-impact capability: Policy / Signal / Trigger / Action / Rollback / Snapshot>

## 7. Security requirements summary
<numbered, testable requirements derived from sections 5-6; each names its enforcement
point>

## 8. Assurance scope & revalidation triggers
- Capability boundaries:
- Trust-boundary declarations:
- Threat assumptions (mitigated / accepted / out of scope):
- Safe failure states:
- Environment assumptions:
- Unsupported assumptions (no linked control, test, or monitor):
- Revalidation triggers that apply:
- Behavioral test cases (permitted capability, prohibited composition, safe failure):

## 9. Coverage matrix
<full T1-T17 matrix>
```

## Audit report (audit route)

```markdown
# Agentic Security Audit: <system name>
Date: <date> · Scope: <paths/components> · <Method line>

## Summary
<2-4 sentences: overall posture, count of findings by severity, most important theme>

## System map
<components found, mapped to reference architecture; capability profile Q1-Q6>

### Key-component map
<KC table>

### Rule-of-Two table
<per-agent table>

### Hook-coverage table
<per action path>

## Findings
<Finding format above, ordered by severity>

## Observations (non-findings)
<good controls observed, worth preserving; near-misses>

## Coverage matrix
<full T1-T17 matrix>

## Recommended remediation order
<numbered; quick wins vs structural fixes>
```

## Review findings (review route)

Compact — for PRs/diffs. Lead with verdict.

```markdown
## Agentic security review: <change description>
**Verdict:** <approve | approve with comments | changes requested>
<Method line>

**Threat surfaces touched by this change:** <TIDs, KC codes, and why>

### Findings
<Finding format, but Location = file:line in the diff>

### Rule of Two (scoped)
<Rule-of-Two table for each agent the change touches>

### Hook coverage (scoped)
<hook-coverage table for each action path the change adds or modifies; or "No action
paths changed">

### Revalidation triggers fired
<assurance.md §5 trigger number → what to replay; or "None">

### Coverage matrix (scoped)
Only threats whose surface the change touches, plus one line:
"Unaffected: T<x>, T<y>... (change does not touch <capability>)"
```
