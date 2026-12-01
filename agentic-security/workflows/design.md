# Workflow: Secure-by-Design for Agentic Systems

Path convention: a bare reference file name (for example `runtime-controls.md` §4) means
`{baseDir}/references/<name>`. A `§n` after a skill file name is a section number in that file.

Produce a threat model document and testable security requirements for a new (or
substantially redesigned) agentic system, before or during implementation.

Freedom calibration: Phases 1-2 are high-freedom (elicit and understand), Phases 3-5 are
medium-freedom (apply taxonomy with judgment), Phase 6 is low-freedom (exact template and
matrix).

## Phase 1: Elicit the architecture

Entry: Design route chosen in SKILL.md Phase 1; capability profile drafted.

1. Gather what exists: specs, diagrams, ADRs, early code. Use Glob/Read if a repo exists.
2. Map the system onto the OWASP reference architecture. For each element, record
   presence/absence and specifics:
   - Application & entry points (who/what can talk to the agent)
   - Agent(s): execution loop, planning strategy (ReAct, reflection, subgoal decomposition),
     orchestration style (hardcoded → workflow-constrained → fully conversational; more
     conversational = more T6 exposure)
   - LLM model(s): local/remote, who controls them
   - Tools & services: for EACH tool — capability, privilege level, data it can read, side
     effects it can cause, whether parameters are model-controlled
   - Memory: short-term, long-term, vector DB, RAG sources; shared across sessions/users/
     agents?
   - Protocols: MCP servers (whose?), A2A, custom inter-agent channels
   - Human touchpoints: approvals, notifications, output consumption
3. Tag each element with its key-component code from
   `{baseDir}/references/architecture-and-capabilities.md` §1 (for example KC2.2, KC4.4,
   KC6.1.2). For each KC6 capability, choose the limited form unless the task needs the
   extensive form. Record the reason when you choose the extensive form.
4. Record the identity model (`architecture-and-capabilities.md` §5): the four identity
   layers, the grant type for each external call, and the delegation chain with its depth.
5. If material questions are unanswerable from artifacts, use AskUserQuestion — batch them
   (one call, up to 4 questions). Priority questions: autonomy level, tool side effects,
   memory persistence, multi-agent plans.

Exit: architecture map complete with KC codes; every Q1-Q6 answer justified by a mapped
element.

## Phase 2: Identify trust boundaries

Entry: Phase 1 architecture map complete.

1. List every channel where untrusted or semi-trusted content enters agent context:
   user input, web content, email/documents, RAG corpus, tool outputs, inter-agent
   messages, loaded prompt templates and tool descriptions.
2. For each channel, note the privilege the agent wields when processing it. Any gap
   (untrusted input → higher-privilege action available) is a confused-deputy boundary and
   must appear in the threat analysis (T2/T3/T6).
3. List every output channel a compromised agent could use: messages to users (T15),
   emails/invites/links (T2 exfiltration), writes to memory (T1), messages to other agents
   (T12), code execution (T11).
4. Assign each input channel a trust label and an ingestion path. External content goes
   through a separate, lower-trust path. Delimiters alone do not count
   (`architecture-and-capabilities.md` §4).
5. Apply the Rule-of-Two gate (`architecture-and-capabilities.md` §6). For each agent, mark
   the three legs. For each agent with all three legs, choose one:
   - Remove a leg.
   - Split the legs across separately authorized components with hard egress and
     information-flow boundaries.
   - Keep the trifecta as a documented exception. The exception needs layered deterministic
     enforcement, tested egress controls, and a named risk owner. HITL or monitoring cannot
     be the only control.

Exit: written trust-boundary list, each entry tagged with candidate TIDs and a trust label;
Rule-of-Two table with a decision for each trifecta.

## Phase 3: Enumerate threats and design controls

Entry: trust-boundary list written, each entry tagged with candidate TIDs.

1. Take the applicable threat set from the capability profile. For each threat, read its
   entry in `{baseDir}/references/threat-taxonomy.md` and write:
   - the concrete risk in THIS system (adapt a scenario from the taxonomy to the actual
     tools/memory/agents identified — generic restatements are not acceptable; the worked
     examples at the end of `threat-taxonomy.md` show the expected level of detail)
   - the design decision(s) that mitigate it, selected from the matching playbook in
     `{baseDir}/references/mitigation-playbooks.md`, covering at least preventive + detective
   - residual risk after those controls
2. Apply the non-negotiable design baseline (verify each is in the design; if rejected,
   record it as accepted residual risk with an owner):
   - Least-privilege, per-tool scoping; JIT credentials over standing access (Playbook 3/4)
   - Sandboxed execution for generated code, ephemeral per task (Playbook 3)
   - Human approval gate for actions with financial/medical/administrative/destructive
     effect — with volume budgeting so the gate survives scale (Playbook 5)
   - Session-isolated, provenance-tracked memory writes (Playbook 2)
   - Signed/reviewed prompts, tool definitions, and MCP server pins (Playbook 3)
   - Decision-attributable, tamper-resistant logging from day one (Playbook 1)
   - Mutual auth for any inter-agent channel, if multi-agent (Playbook 6)
   - A declared hook surface (`runtime-controls.md` §4). At minimum `toolCallRequest`,
     `agentResponse`, and `memoryStore` (if memory exists). Every hook fails closed. Use
     synchronous wrappers if the framework callbacks only observe.
   - Context-admission and action-execution gates; schema checks are not authorization
     (`runtime-controls.md` §1).
   - Execution integrity at each consequential sink: a signed execution artifact,
     re-authorization, and replay protection (`runtime-controls.md` §3).
   - All tool calls through a gateway or MCP proxy. Tool definitions hash-pinned, with an
     approval TTL and re-approval triggers (`runtime-controls.md` §7, §8).
   - On-Behalf-Of delegation with narrowing scope, a depth limit, and an intent-locked task
     descriptor, if any agent acts for a user (`architecture-and-capabilities.md` §5).
   - Credentials never in model context; token vault or credential broker
     (`architecture-and-capabilities.md` §3, §5).
   - At least one circuit breaker per high-impact capability, specified with the
     Policy/Signal/Trigger/Action/Rollback/Snapshot schema (`runtime-controls.md` §6).
   - For coding or computer-use agents: repo-level agent config is untrusted until a user
     approves it (`architecture-and-capabilities.md` §7).
3. Convert controls into numbered, testable security requirements ("SR-1: tool X requires
   human approval when parameter `amount` > 0", not "tools should be secure"). For each
   requirement, name the hook or sink that enforces it.

Exit: every applicable threat has risk + controls + residual risk; requirements list drafted.

## Phase 4: Adversarial self-check

Entry: every applicable threat has risk + controls + residual risk documented.

1. Walk three attack paths end-to-end as an attacker would, using the system's actual
   components (pick the three highest-value ones — usually an indirect-injection → tool
   chain (T2/T6), a memory persistence path (T1), and a human manipulation path (T15)).
2. For each path, confirm a designed control breaks the chain AND a detective control would
   surface the attempt. If either is missing, return to Phase 3 for that threat.
3. For each blocking control, confirm the hard-boundary test (`runtime-controls.md` §4):
   the control is on every path to the action, and the channel it polices cannot argue it
   out of its decision. If a path escapes the harness (sub-process, MCP server calling
   downstream), confirm a model-independent control (credential scope, egress rule,
   sandbox, server-side authorization) covers it.

Exit: three documented attack walks, each blocked and detectable.

## Phase 5: Assurance scope

Entry: Phase 4 attack walks documented.

1. Write the design-time assurance scope (`{baseDir}/references/assurance.md` §4):
   - Capability boundaries.
   - Trust-boundary declarations.
   - Threat assumptions (mitigated, accepted, or out of scope, per T1-T17).
   - Safe failure states.
   - Environment assumptions.
2. Link each assumption to a control, a test, or a monitoring signal. Mark an assumption
   with no link as unsupported.
3. List the revalidation triggers that apply to this system (`assurance.md` §5).
4. Name at least three behavioral test cases from the scope: one permitted capability, one
   prohibited composition, and one safe failure state (`assurance.md` §6).

Exit: assurance scope written; every assumption linked or marked unsupported.

## Phase 6: Produce the deliverable

Entry: Phase 5 assurance scope written.

1. Write the threat model using the "Threat model document" template in
   `{baseDir}/references/report-templates.md`, including the full T1-T17 coverage matrix.
2. Run SKILL.md Phase 3 (verify coverage).
3. Save as `threat-model-<system>.md` in the location the user prefers (ask only if no
   docs/ convention is visible).

Exit: document written and passing coverage verification.
