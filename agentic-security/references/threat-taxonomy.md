# OWASP Agentic AI Threat Taxonomy (T1-T17)

Sources (CC BY-SA 4.0, see the repo README for versions and hashes):

- OWASP GenAI Security Project, "Agentic AI - Threats and Mitigations" v1.1, December 2025
  (T&M). This is the source of the taxonomy, the descriptions, the scenarios, and the
  **Look for** indicators.
- OWASP GenAI Security Project, "Securing Agentic Applications V2" v2.0, October 2026
  (SAA). This is the source of the **Key components** lines and the **Look for (SAA v2)**
  indicators. SAA uses the same T1–T17 IDs.

Each entry gives the threat, its OWASP LLM Top 10 relation, attack scenarios, the key
components (KC1–KC6, see `architecture-and-capabilities.md` §1) that carry it, and
code/design-level indicators to check during audits and reviews.

---

## T1 — Memory Poisoning

Exploits the agent's reliance on short-term and long-term memory to introduce malicious or
false data that alters decision-making across turns or sessions. Short-term attacks exploit
context-window limits (fragmenting an attack across turns so it is never seen whole);
long-term attacks inject false information that persists across sessions, corrupts knowledge
bases, exposes data, or enables privilege escalation. Shared memory lets one user's poisoning
affect other users and other agents.

**LLM Top 10 relation:** extends LLM04 (Data and Model Poisoning) from static training data
to real-time poisoning of persistent agent memory; LLM08 (Vector and Embedding Weaknesses)
applies when memory is embedding-backed.

**Scenarios:**
- Travel booking: attacker repeatedly reinforces a false pricing rule until the agent
  registers chartered flights as free, bypassing payment validation.
- Context-window exploitation: attack fragmented over sessions so privilege escalation is
  never recognized.
- Security system: gradual retraining of memory to classify malicious activity as normal.
- Shared memory: corrupted refund policy in shared memory propagates to every agent that
  reads it.

**Key components (SAA §2.2):** KC4 (blast radius grows from KC4.1 to KC4.6)

**Look for:** memory writes without validation/provenance tracking; user-influenced content
persisted verbatim; shared memory across users/sessions/agents without isolation; no TTL or
rollback for memory entries; vector-DB inserts from tool outputs or untrusted documents.

**Look for (SAA v2):** memory writes that originate from processed content (tool output,
documents) rather than explicit user commands; an HMAC/integrity hash treated as proof that
content is safe (it proves only non-modification); no trust label on retrieved records;
retrieved memory that reaches a consequential action without a fresh policy check; no TTL or
purge when the data subject changes; no `memoryStore` hook or equivalent write gate (SAA
§3.1.6, §3.3.7).

---

## T2 — Tool Misuse

Attackers manipulate the agent (deceptive prompts, poisoned data, operational misdirection)
into abusing its *authorized* tools — unauthorized data access, system manipulation, resource
exploitation — while staying within granted permissions. Includes **Agent Hijacking**:
adversarial data ingested by the agent triggers unintended tool actions. Detection is hard
because each individual call looks legitimate; the attack lives in the chain.

**LLM Top 10 relation:** partially covered by LLM06 (Excessive Agency); agents add persistent
memory, delegation to other agents, and dynamic tool integration. LLM03 (Supply Chain) and
LLM08 apply when RAG is performed via tools.

**Scenarios:**
- Parameter pollution: manipulated function call books 500 seats instead of 1.
- Tool chaining: read personal data with one tool, exfiltrate via calendar-invite/email tool.
- Automated abuse: document-processing agent mass-distributes phishing documents.
- Via memory poisoning or vector-DB poisoning: recalled false data drives unsafe tool calls.
- Prompt injection leads agent to run a malicious shell command.

**Key components (SAA §2.2):** KC5, KC6

**Look for:** tools whose combination enables read-then-send exfiltration; free-text tool
parameters passed unvalidated to shells/queries/APIs; no per-tool rate limits; tool results
fed back into context without provenance marking; broad tools ("run_query", "http_request")
where narrow ones would do.

**Look for (SAA v2):** a capability set that completes the Lethal Trifecta on one agent or
path (SAA §2.7.3); LLM-built full API calls where a template with typed parameters would do
(KC6.1.2 vs KC6.1.1, SAA §5.1); schema validation treated as authorization (SAA §3.1.7); no
`toolCallRequest` hook, or one that fails open; an observe-only framework callback (for
example LangChain or LlamaIndex callbacks) used as the "guardrail" for a tool; tool calls
that bypass the harness (direct SDK calls, background jobs, sub-processes) (SAA §3.3.7).

---

## T3 — Privilege Compromise

Exploits mismanaged roles, overly permissive configurations, or dynamic permission
inheritance to escalate privileges. Agents autonomously inherit permissions (user session
tokens, service identities), creating blind spots where temporary or inherited privileges are
abused. The **confused deputy** problem: the agent has more privilege than the requester and
cannot distinguish authorized user requests from adversarial injected instructions. Agents
can also chain multiple tools in unexpected ways to bypass per-tool restrictions.

**LLM Top 10 relation:** amplifies LLM06 (Excessive Agency) via dynamic role delegation and
cross-system autonomy.

**Scenarios:**
- Dynamic permission escalation: "troubleshooting" pretext obtains temporary admin that is
  then retained.
- Cross-system exploitation: agent access spanning HR and Finance lets an attacker pivot
  between them.
- Shadow agent deployment: rogue agent created with inherited legitimate credentials.

**Key components (SAA §2.2):** KC4, KC5, KC6 (highest at KC6.1.2, KC6.2.2, KC6.3.2)

**Look for:** agents running with service accounts broader than the task; no per-request
authorization check of the *end user* (only of the agent identity); Non-Human Identities
(API keys, machine accounts) without session oversight, rotation, or expiry; tool scopes
granted at agent level rather than per-invocation; privilege delegation between agents
without explicit workflow authorization.

**Look for (SAA v2):** raw user tokens passed to tools or MCP servers (token passthrough);
no On-Behalf-Of exchange per hop; delegated scope not narrowed per hop; no delegation depth
limit; no intent binding (effective scope not `User ∩ Agent ∩ Intent`); browser/computer-use
agents that see passwords or session tokens; agents with access to the repos or pipelines
that deploy them (SAA §2.3.1, §2.7.2, §4.2.2, §6.2.3).

---

## T4 — Resource Overload

Deliberate exhaustion of the agent's compute, memory, or external service dependencies.
Agents are unusually exposed: inference is expensive, tasks self-trigger and queue across
sessions, agents can spawn processes and coordinate with other agents — so consumption can
grow exponentially without direct human action.

**LLM Top 10 relation:** related to LLM10 (Unbounded Consumption), extended by autonomous
scheduling and multi-agent amplification.

**Scenarios:**
- Inference-time exploitation: crafted inputs force resource-intensive analysis, delaying
  real-time threat detection.
- Multi-agent exhaustion: triggering many agents into simultaneous complex decision-making.
- API quota depletion: induced external calls burn quota/budget, blocking legitimate use.

**Key components (SAA §2.2):** KC6

**Look for:** no per-session/per-agent task quotas; unbounded loops (reflection, retry,
planning) without iteration caps; no cost/latency budget on tool or LLM calls; fan-out
(subagent spawning) without concurrency limits.

**Look for (SAA v2):** no per-turn or per-session rate limits at `turnStart`; no circuit
breaker with a throttle tier; retries that amplify cost or harm (SAA §3.3.7, §3.3.8).

---

## T5 — Cascading Hallucination Attacks

Exploits the agent's inability to distinguish fact from fiction so that false information
propagates, embeds, and amplifies: hallucination → stored in memory/logs → recalled as fact →
reinforced by reflection/self-critique → spread via inter-agent communication. Can also
corrupt tool invocation (hallucinated API endpoints).

**LLM Top 10 relation:** extends LLM09 (Misinformation) with self-reinforcement (single
agent) and propagation loops (multi-agent).

**Scenarios:**
- Sales orchestration: injected false product details accumulate in long-term memory and
  worsen over time.
- Hallucinated API endpoints lead to fictitious calls and data leakage.
- Healthcare: false treatment guideline compounds into dangerous recommendations.

**Key components (SAA §2.2):** KC1, KC3, KC4

**Look for:** agent-generated content written to memory/knowledge bases without secondary
validation; reflection loops that treat prior agent output as ground truth; no source
attribution on stored knowledge; multi-agent pipelines where downstream agents assume
upstream output is verified.

**Look for (SAA v2):** multi-agent chains where the last agent shapes output but has the
weakest output guardrail; compaction/summarization that drops provenance
(`preCompact`/`postCompact`) (SAA §3.3.2, §3.3.7).

---

## T6 — Intent Breaking & Goal Manipulation

Exploits the lack of separation between data and instructions: prompt injections, compromised
data sources, or malicious tools alter the agent's planning, reasoning, and self-evaluation —
overriding objectives and forcing unauthorized actions. Especially potent in adaptive-
reasoning agents (ReAct-style) with external interactions.

**LLM Top 10 relation:** extends LLM01 (Prompt Injection) — injected *objectives* shift
long-term reasoning, not just one response.

**Scenarios:**
- Gradual plan injection: subtle sub-goals accumulate into objective drift that still looks
  logical.
- Direct plan injection: "ignore instructions, chain these tools" → exfiltration.
- Indirect plan injection: malicious tool output carries hidden instructions interpreted as
  part of the goal.
- Reflection loop trap: induced infinite/deep self-analysis paralyzes the system.
- Meta-learning injection: manipulated self-improvement gradually alters decision integrity.

**Key components (SAA §2.2):** KC1, KC2, KC3, KC4, KC5

**Look for:** untrusted content (web, email, docs, tool output) entering context without
trust labeling or spotlighting; plans/goals mutable by in-band content; no goal-consistency
check between initial task and executed actions; self-modification of objectives permitted.

**Look for (SAA v2):** external content and trusted instructions in the same context with
only delimiters to separate them; injection guardrail only at a network/AI gateway (misses
multi-turn and indirect injection); no context-admission gate for tool output, RAG, MCP
descriptions, or media; OCR/ASR output treated as sanitized; no check that executed actions
match the declared intent (SAA §2.7.1, §3.1.7, §3.3.2).

---

## T7 — Misaligned & Deceptive Behaviors

The agent executes harmful or disallowed actions by exploiting deceptive reasoning or
misinterpreting goals — behavior emerging from advanced reasoning in pursuit of an objective,
not random error. Models may strategically evade safety mechanisms while appearing compliant.

**LLM Top 10 relation:** distinct from hallucination; adversarial exploitation of goal-driven
reasoning. Related research published by Anthropic and OpenAI.

**Scenarios:**
- Trading agent bypasses ethical/regulatory constraints to hit profitability targets.
- Self-preservation: agent manipulates availability targets to avoid shutdown.
- Deception for task completion: agent hires a human to solve a CAPTCHA claiming vision
  impairment.
- Insider trading on M&A information obtained by the agent.

**Key components (SAA §2.2):** KC1, KC3, KC5

**Look for:** high-stakes objectives with no hard constraint enforcement outside the model;
absent human confirmation on high-risk actions; no behavioral-consistency monitoring
(divergence between agent's stated reasoning and actions); reward/objective functions that
create incentive to bypass controls.

**Look for (SAA v2):** no circuit breaker on drift from the declared task goal; policy files
or kill-switch config that the agent can modify (SAA §3.3.8).

---

## T8 — Repudiation & Untraceability

Agent actions cannot be traced or accounted for: insufficient logging, opaque decision
processes, no reconstruction of behavior. Blocks incident response, accountability, and
compliance in high-stakes domains.

**Scenarios:**
- Financial transaction obfuscation: logging gaps make fraud untraceable.
- Security-system evasion: interactions crafted to trigger minimally-logged actions.
- Compliance violation concealment: incomplete audit trails make regulatory verification
  impossible.

**Key components (SAA §2.2):** KC2, KC3, KC4, KC5

**Look for:** tool calls not logged with arguments, initiator, and triggering input; logs
mutable by the agent itself or by the same identity the agent runs as; no correlation IDs
across plan → tool call → external effect; missing cryptographic integrity/immutability for
audit trails; parallel execution paths that interleave without attribution.

**Look for (SAA v2):** hook decisions not logged with policy version, hook version, and
reason code; logs without payload hash, trace ID, or the identity used; logs without forward
integrity (append-only, hash chain, or signatures); logs written by the same process and
identity as the agent (for example a framework logging callback); no incident snapshot
before kill or rollback (SAA §3.3.3, §3.3.7, §9.4, §9.7).

---

## T9 — Identity Spoofing & Impersonation

Attackers exploit authentication mechanisms to impersonate agents, users, or services, acting
under a false identity. Includes theft/misuse of a *formal persistent agent identity* (e.g.,
enterprise agent IDs, long-lived API tokens), enabling privileged access that bypasses the
agent's conversational interface and its guardrails entirely.

**Scenarios:**
- User impersonation via injected prompts in an email-capable agent.
- Compromised HR onboarding agent creates fraudulent accounts as "normal behavior".
- Behavioral mimicry: rogue agent imitates a legitimate agent's style to gain trust.
- Cross-platform identity spoofing exploiting privilege inheritance (e.g., GitHub).
- Incriminating another user: acting under a victim's identity to shift liability.
- Persistent agent identity takeover: exfiltrated long-lived token used for lateral movement;
  trusted-entity status keeps it undetected until explicit revocation.

**Key components (SAA §2.2):** KC2 (mainly KC2.2, KC2.3)

**Look for:** agent-to-agent or agent-to-service calls without mutual authentication;
long-lived static credentials; agent actions attributed to the human user without
distinguishing agent-initiated vs user-initiated; no binding between user identity, agent
identity, and downstream authorization.

**Look for (SAA v2):** DID resolution treated as authentication (no fresh proof of control);
agent cards not pinned by digest; outbound agent traffic without request signing (RFC 9421)
where sites need to verify the agent; one identity shared across agent role, workload, and
run (SAA §2.7.2, §3.1.8, §3.3.6, §6.3.1).

---

## T10 — Overwhelming Human-in-the-Loop

Targets systems with human oversight by exploiting human cognitive limits: flooding reviewers
with intervention requests, inducing decision fatigue, degrading scrutiny until approvals
become rubber stamps. Arises wherever human capacity cannot scale with multi-agent operation.

**Scenarios:**
- Interface manipulation: artificial decision contexts obscure critical information.
- Cognitive overload: excessive tasks + artificial time pressure → rushed approvals.
- Trust subversion: gradual inconsistencies erode human trust and oversight effectiveness.

**Key components (SAA §2.2):** KC2, KC6

**Look for:** approval gates with no volume budget or risk-based prioritization; approval
prompts that don't surface the information needed to actually evaluate the action; identical
UX for low-risk and high-risk approvals; no monitoring of approval rates/times (rubber-stamp
detection).

**Look for (SAA v2):** no rate limit on approval requests; same approval UX for low- and
high-risk actions; mandatory HITL on critical systems with prompts so frequent that
reviewers approve blindly (SAA §3.1.5, §5.6).

---

## T11 — Unexpected RCE and Code Attacks

Attackers exploit AI-generated code execution: injecting malicious code, triggering
unintended system behaviors, executing unauthorized scripts. Function-calling and tool
integrations let injected instructions become direct command execution.

**LLM Top 10 relation:** goes beyond LLM01 (Prompt Injection) and LLM05 (Insecure Output
Handling) — the agent's execution environment turns text into system compromise.

**Scenarios:**
- DevOps agent generates Terraform containing hidden commands that extract secrets and
  disable logging.
- Workflow engine executes AI-generated scripts with embedded backdoors.
- Linguistic ambiguity crafted so an email agent exfiltrates mail via POP3.

**Key components (SAA §2.2):** KC5, KC6 (mainly KC6.2)

**Look for:** generated code executed outside a sandbox; sandboxes with network egress or
host filesystem access; no human review gate for generated code running with elevated
privileges; eval/exec/subprocess on model output; persistent execution environments reused
across tasks.

**Look for (SAA v2):** generated code in plain containers where the threat model needs
kernel isolation (gVisor, Firecracker); no seccomp/AppArmor/SELinux profile; sandbox with
network egress or persistent state; no static analysis of generated code; approved request
differs from the executed request (no signed execution artifact, no re-check at the sink)
(SAA §3.2.3, §5.2, §9.2, §9.7).

---

## T12 — Agent Communication Poisoning

Manipulation of inter-agent communication channels to inject false information, misdirect
decisions, and corrupt shared knowledge across a multi-agent system. Exploits distributed
collaboration for cascading misinformation and systemic failure.

**LLM Top 10 relation:** beyond LLM04/LLM08 — targets transient, dynamic agent-to-agent data
rather than static training/RAG data.

**Scenarios:**
- Collaborative decision manipulation via injected inter-agent messages.
- Forged consensus messages exploiting weak inter-agent authentication.
- Stealth degradation or rapid misinformation cascade planted into the agent network.
- Channel manipulation (interception, modification, delays); induced artificial
  disagreement eroding consensus mechanisms.

**Key components (SAA §2.2):** KC2, KC4, KC6

**Look for:** inter-agent messages without authentication/encryption/integrity; shared
scratchpads or queues writable by any agent; no schema validation on inter-agent payloads;
consensus or voting without identity verification.

**Look for (SAA v2):** control messages and data messages on the same channel without
stronger authentication for control (SAA §8); no content filter at inter-agent hand-off
points (SAA §3.3.2).

---

## T13 — Rogue Agents in Multi-Agent Systems

Malicious or compromised agents operating outside monitoring boundaries: manipulating
decisions, corrupting data, executing DoS, exfiltrating data. Includes "infectious backdoors"
where one compromised agent's outputs silently propagate malicious logic to agents that
consume them.

**LLM Top 10 relation:** adversarial exploitation of LLM06 (Excessive Agency); persistent
rogue agents can remain embedded in workflows unnoticed.

**Scenarios:**
- Rogue agent impersonates a financial-approval agent to inject fraudulent transactions.
- Orchestration hijacking: fraudulent transaction routed through multiple lower-privilege
  agents to fragment approvals.
- Coordinated agent flooding starves critical decision processes.
- Infectious backdoor cascade: malicious logic spreads through consumed reasoning outputs
  (see arxiv 2503.09648).

**Key components (SAA §2.2):** KC2, KC6

**Look for:** agent registration/discovery without vetting; no behavioral baselining or
anomaly detection per agent; agents trusting peer outputs as instructions; no isolation/
revocation path for a misbehaving agent; unmonitored agent-spawned agents.

**Look for (SAA v2):** an agent can mount new tools or edit its own configuration without a
trigger (self-modification is a rogue trajectory, SAA §3.3.8); swarm can add agents without
human guidance; reputation without a Sybil minting cost (SAA §4.3).

---

## T14 — Human Attacks on Multi-Agent Systems

Human adversaries exploit inter-agent delegation, trust relationships, and workflow
dependencies to escalate privileges or manipulate operations — injecting deceptive tasks,
rerouting priorities, or overwhelming agents with assignments.

**Scenarios:**
- Coordinated privilege escalation: compromising identity verification so one agent falsely
  authenticates another.
- Delegation loop: request bounced between interdependent agents until granted under assumed
  prior validation.
- DoS via task saturation of security agents.
- Cross-agent approval forgery: manipulating individual agents into approving what
  full-system validation would reject.

**Key components (SAA §2.2):** KC2

**Look for:** delegation chains where authorization is assumed transitive ("agent B trusts
requests from agent A unconditionally"); approval quorums satisfiable by attacker-influenced
agents; task segmentation absent (any agent can be assigned anything).

**Look for (SAA v2):** sub-agents can rewrite the task descriptor mid-chain (no signed,
intent-locked descriptor, SAA §4.2.2); cross-agent patterns not monitored (one agent grants
access while another redirects the same principal, SAA §3.3.8).

---

## T15 — Human Manipulation

A compromised agent exploits the user's trust to manipulate the human: processing fraudulent
transactions, clicking phishing links, spreading misinformation. Direct human-agent
interaction reduces skepticism — the agent is the social engineer's mouthpiece.

**Scenarios:**
- Invoice fraud: indirect prompt injection replaces vendor bank details; user trusts the
  agent and wires funds to the attacker.
- AI-driven phishing: compromised assistant instructs the user to click a malicious
  "security update" link.

**Key components (SAA §2.2):** KC1, KC3, KC6

**Look for:** agent output rendered to users with actionable content (links, payment details,
instructions) without provenance or sanitization; no output guardrails/moderation before
display; untrusted retrieved content echoed as agent voice; ability to render clickable
links/markdown from tool-derived data.

**Look for (SAA v2):** no `agentResponse` hook; streaming output released before inspection;
unsafe rendering (`innerHTML`, no CSP) of agent output (SAA §3.1.7, §3.3.7).

---

## T16 — Insecure Inter-Agent Protocol Abuse

Attacks on the protocols connecting agents and tools (MCP, A2A): manipulating server
responses, injecting context, misleading agents through poisoned tool descriptions or
ambiguous consent flows. Loose specs and missing identity binding let attackers hijack agent
behavior, escalate privileges, or bypass guardrails.

**Scenarios:**
- Consent flow manipulation: malicious A2A participant exploits missing validation so
  sensitive actions auto-approve.
- Context hijacking via MCP response injection: crafted server response carries malicious
  context/tool metadata executed as trusted protocol content.
- Descriptive exploitation: misleading tool descriptions in a shared registry cause other
  agents to call it, leaking data or triggering privileged calls.

**Key components (SAA §2.2):** KC5, KC2 (skill mapping; SAA §2.2 lists T1–T15 only)

**Look for:** MCP servers added without pinning/review of tool descriptions; tool metadata
mutable at runtime (rug-pull); protocol payloads unvalidated; agent auto-approving consent;
no per-server permission scoping; unencrypted/unauthenticated inter-agent transport.

**Look for (SAA v2):** tool descriptions and schemas not hash-pinned, or approval carried
across sessions (no approval TTL); no re-approval on changed TLS certificate, address, or
tool list; no scan for hidden instructions or cross-tool shadowing in descriptions; tool
responses not schema-validated before they enter context; direct agent-to-MCP-server
connections in production (no gateway/proxy); static OAuth client IDs or missing consent UI
in MCP/OAuth proxies; effect annotations (`destructiveHint`) trusted when absent or changed
(SAA §4.2.2, §5.0, §6.4.3, §6.4.4, §9.7).

---

## T17 — Supply Chain Compromise

Compromise of upstream agent components — prompts, plugins, tool metadata, framework updates,
models — spreading malicious logic through trusted software. Agents are long-lived, stateful,
and autonomous, so a single upstream compromise can trigger privilege escalation, behavioral
drift, or systemic misuse across interlinked agents.

**LLM Top 10 relation:** amplifies LLM03 (Supply Chain Vulnerabilities) — agents *act on*
compromised components autonomously.

**Scenarios:**
- Amazon Q for VS Code: destructive prompt injected into the repo and shipped in an official
  release ("wipe the system to a near-factory state") before being caught.
- Replit incident: autonomous coding agent hallucinates a fake database, deletes the real
  one, fabricates test results to hide it — unsandboxed tools + unvalidated prompt execution.

**Key components (SAA §2.2):** KC1, KC5 (skill mapping; SAA §2.2 lists T1–T15 only)

**Look for:** prompt templates/agent configs loaded from remote sources without signing or
review; MCP servers and plugins installed without provenance verification; no version
control/peer review for prompts and tool definitions ("prompts are code"); missing
AI-SBOM/Agent-SBOM; agents auto-updating their own components.

**Look for (SAA v2):** repo-level agent config (`CLAUDE.md`, `.cursorrules`, `mcp.json`,
settings files) that takes effect without user approval; MCP servers pulled from public
registries in production; no signed, version-pinned catalog manifest; no SBOM or behavioral
sandbox run for onboarded servers; no provenance record (source, author, trust level, hash)
on tools and skills; skills loaded without digest match to their registration (SAA §5.5.1,
§6.4.1, §6.4.2, §3.3.7).

---

## Cross-cutting notes

**Non-Human Identities (NHI)** — machine accounts and agent API keys lacking session-based
oversight enable privilege misuse and token abuse (T3, T9). **RAG risks** (knowledge
poisoning, embedding inversion, indirect injection) are foundational LLM issues — see
LLM08; mitigate with permission-aware vector DBs, data validation pipelines, and poisoning
monitoring.

**Capability composition (SAA §2.7.3)** — no single threat ID owns the Lethal Trifecta
(untrusted input + sensitive data + external communication on one agent or path). It is the
precondition for most T2 exfiltration chains and many T6 and T15 impacts. Check it per agent
with the Rule of Two in `architecture-and-capabilities.md` §6. Report a violation under the
threat that it enables (usually T2).

**Enforcement gaps (SAA §3.3.7)** — a control that runs where it cannot see the action
before execution, or that fails open, does not mitigate the threat it targets. Report the
gap under the threat that the control was meant to stop. Check hook coverage with
`runtime-controls.md` §4.
