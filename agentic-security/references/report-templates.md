# Output Templates

Use the template matching the route. All three end with the same coverage matrix — it is the
non-negotiable part of every deliverable.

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

## Finding format (audit and review routes)

```markdown
### F-<n>: <title> — <TID> <threat name>
- **Severity:** Critical | High | Medium | Low  (use the scale in SKILL.md)
- **Location:** <file:line, component, or design element>
- **Capability context:** <which Q1-Q6 capability makes this threat applicable>
- **Failure scenario:** <concrete attacker path: input → mechanism → impact>
- **Mitigation:** <specific fix; cite Playbook n>
  - Preventive: <control>
  - Detective: <control>
```

## Threat model document (design route)

```markdown
# Threat Model: <system name>
Date: <date> · Method: OWASP Agentic AI Threats & Mitigations v1.1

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

## 3. Trust boundaries & untrusted inputs
<every channel where untrusted content enters agent context>

## 4. Capability profile
| Q | Answer | Notes |
(Q1-Q6 from SKILL.md Phase 1)

## 5. Threats and controls
Per applicable threat:
### <TID> — <name>
- Risk in this system: <one paragraph, concrete>
- Attack example: <scenario adapted to this system>
- Controls (design decisions): <preventive + detective, cite playbook>
- Residual risk: <what remains, accepted by whom>

## 6. Security requirements summary
<numbered, testable requirements derived from section 5>

## 7. Coverage matrix
<full T1-T17 matrix>
```

## Audit report (audit route)

```markdown
# Agentic Security Audit: <system name>
Date: <date> · Scope: <paths/components> · Method: OWASP Agentic AI T&M v1.1

## Summary
<2-4 sentences: overall posture, count of findings by severity, most important theme>

## System map
<components found, mapped to reference architecture; capability profile Q1-Q6>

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

**Threat surfaces touched by this change:** <TIDs and why>

### Findings
<Finding format, but Location = file:line in the diff>

### Coverage matrix (scoped)
Only threats whose surface the change touches, plus one line:
"Unaffected: T<x>, T<y>... (change does not touch <capability>)"
```
