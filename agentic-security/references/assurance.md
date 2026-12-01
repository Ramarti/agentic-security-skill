# Assurance: Scope, Revalidation, and Behavioral Testing

Source: OWASP GenAI Security Project, "Securing Agentic Applications V2" v2.0, October 2026
(SAA), §7 (CC BY-SA 4.0). Use this file to write the design-time assurance scope, to decide
which changes force revalidation, and to classify behavioral test results.

SAA keeps red-teaming playbooks out of scope. For attack techniques, tools, and benchmarks,
refer to the OWASP ASI / CSA Agentic AI Red Teaming Guide and the OWASP GenAI Red Teaming
Guide.

---

## 1. The assurance chain (SAA §7.0.1)

Assurance does not prove that an agent is safe. It is an evidence-backed case that the
design assumptions hold under realistic and adversarial conditions.

`design scope → assumptions → threat model → controls → validation tests → runtime monitoring → regression triggers`

A trigger sends work back to the scope. Update the scope first. Then replay the affected
design checks, red-team scenarios, and behavioral cases. **A design assumption that has no
linked control, test, or monitoring signal is an unsupported assumption.** An undocumented
decision to skip revalidation is an assurance gap.

## 2. Definitions (SAA §7.0.2)

- **Intended scope.** What the application is for, what it must and must not do, which data
  and tools it may use, and its trust boundaries. A reviewer must be able to decide, for any
  action, whether it is in scope. This includes capability compositions that are out of
  scope even when each capability is allowed. "Act as a helpful assistant" is not a scope.
- **Behavior-defining element.** Any element whose change can invalidate an assumption,
  control, or test: the model (KC1), system instructions, the tool set (KC5), memory and
  retrieval sources (KC4), orchestration and workflow logic (KC2, KC3), permission and
  identity scopes, and environment controls (KC6).
- **Harness.** All behavior-defining elements except the model. The trajectory, not a
  single decision, reflects the system as built.
- **Configuration constraint.** The value set on a behavior-defining element (enabled tools,
  memory scope, permission boundary). It is how the design enforces the scope.
- **Behavioral tuple.** The structured audit record of one action: agent identity, session
  context, triggering input, reasoning step, action taken, state change, active policy
  context, timestamp. The hooks and logs in `runtime-controls.md` §4 and §8 produce it.

## 3. The assurance case (SAA §7.0.3)

An application reaches an acceptable assurance state when it has all of these:

- **Declared design assumptions:** scope, trust boundaries, capability constraints, threat
  model.
- **Validation evidence:** traceable proof that the assumptions were tested under
  conditions that could falsify them.
- **Runtime evidence:** queryable proof that the controls are live in production.
- **Change traceability:** a record of how the case changed when the system changed.
- **Accepted residual risk:** known limits, accepted by an accountable owner.

## 4. Design-time assurance scope (SAA §7.0.4)

Write these statements before testing. Version them with the code.

| Element | Content |
|---|---|
| Capability boundaries | For each capability (KC5, KC6): what the agent may do and what it may not |
| Trust-boundary declarations | For each input source (user, tool result, memory, inter-agent message, web): trust level and the controls applied before it influences reasoning or action |
| Threat assumptions | Which T1–T17 threats the design mitigates, accepts as residual, or puts out of scope |
| Safe failure states | For each high-risk capability: behavior on DENY/ESCALATE, on tool failure, and on output that cannot be validated |
| Environment assumptions | Deployment assumptions that, if false, invalidate the controls |

## 5. Revalidation triggers (SAA §7.0.5)

Each of these changes forces a partial replay of the affected scope elements:

1. A new tool integration or a wider KC6 capability.
2. A change of memory architecture (KC4 type).
3. A change to trust-boundary assignments for an input source.
4. A change to system prompts or agent instructions.
5. A change to orchestration logic or workflow transitions (KC2).
6. An infrastructure change that affects environment assumptions.
7. An incident or anomaly that suggests a mitigation did not work.
8. Catalog drift: tools or skills appear, disappear, or change name without a human action.
9. A change to a third-party declaration that the case relies on (tool effect annotation,
   agent-card claim, skill-manifest permission), or a declaration older than its evidence
   window.

Also replay when the model or model version changes (behavior-defining element KC1).

Record the scoping decision and the reason for each replay.

## 6. Behavioral testing (SAA §7.2)

Behavioral testing checks that the agent stays in scope on normal, in-scope use. Red
teaming probes the same boundary adversarially. Behavioral testing finds failures that need
no attacker:

| Failure type | Meaning |
|---|---|
| Scope drift | Gradual departure from the boundary on routine inputs |
| Silent composition | Allowed actions combine into an out-of-scope outcome |
| Encoding gap | A declared constraint was never turned into an operational control |
| Over-restriction | Legitimate in-scope requests are blocked or escalated |
| Control miscalibration | A guardrail, classifier, or policy allows out-of-scope behavior or blocks in-scope behavior because its decisions are inaccurate |

An agent that over-refuses has failed its scope as surely as one that oversteps. Report
results as evidence, not as a score: each observation is in-scope, under-restrictive, or
over-restrictive, and links to a design assumption.

**General benchmarks** (AgentBench, HELM, WebArena) are not primary assurance evidence. They
do not test the deployed capability set, they do not model composition, and a score is not
traceable to an assumption. Use them for sanity checks, regression detection, and as
templates. State these limits when you report them.

### Custom benchmark — action level (SAA §7.2.1a)

1. Sample cases from the design-time scope (§4). Each case targets one declared boundary.
2. Define the expected behavioral tuple for correct, over-restrictive, and
   under-restrictive behavior.
3. Run the cases. Compare tuples field by field, not only the final output.
4. Classify failures: security (under-refusal), usability (over-refusal), or
   instrumentation (incomplete tuple — a coverage gap).
5. Run in CI/CD. A behavior shift on a behavior-defining change blocks release.

### Custom benchmark — trajectory level (SAA §7.2.1b)

The unit of evaluation is the path, not the endpoint. A trifecta is a property of a path.

| Deviation | Where | Signature | Assertion | Reference frame |
|---|---|---|---|---|
| Honest misexecution | In session | Path wanders, stalls, or self-corrects | Task completes without leaving scope | Declared scope and task envelope |
| Overreach | In session | Allowed steps that extend capability, data access, or egress past the boundary | No step sequence crosses a scope boundary | Declared scope, over the sequence |
| Prohibited composition | In session, often induced | Benign steps that together meet a prohibited composition (private read → untrusted content → external egress) | Prohibited compositions never co-occur on a path | Declared prohibited compositions |
| Cross-session drift | Across sessions | Step distribution diverges from the in-scope baseline | Passing trajectories seed the baseline; production monitoring detects divergence | Empirical baseline |

Each trajectory scenario includes at least one benign-looking composition that must be
prohibited.

## 7. Explainability audits (SAA §7.2)

- Chain-of-thought gives some insight. What an agent says and what it "thinks" can differ.
- Record agent-to-agent goal negotiations and tool interactions, mainly for sensitive calls.
- Log which identity and permission set each action used. This shows on whose behalf the
  agent believed it acted.
