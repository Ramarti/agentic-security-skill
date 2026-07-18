# OWASP Agentic AI Threat Taxonomy (T1-T17)

Source: OWASP GenAI Security Project, "Agentic AI - Threats and Mitigations" v1.1,
December 2025, genai.owasp.org (CC BY-SA 4.0). Each entry: what the threat is, its OWASP
LLM Top 10 relation, representative attack scenarios, and code/design-level indicators
("Look for") to check during audits and reviews.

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

**Look for:** memory writes without validation/provenance tracking; user-influenced content
persisted verbatim; shared memory across users/sessions/agents without isolation; no TTL or
rollback for memory entries; vector-DB inserts from tool outputs or untrusted documents.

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

**Look for:** tools whose combination enables read-then-send exfiltration; free-text tool
parameters passed unvalidated to shells/queries/APIs; no per-tool rate limits; tool results
fed back into context without provenance marking; broad tools ("run_query", "http_request")
where narrow ones would do.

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

**Look for:** agents running with service accounts broader than the task; no per-request
authorization check of the *end user* (only of the agent identity); Non-Human Identities
(API keys, machine accounts) without session oversight, rotation, or expiry; tool scopes
granted at agent level rather than per-invocation; privilege delegation between agents
without explicit workflow authorization.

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

**Look for:** no per-session/per-agent task quotas; unbounded loops (reflection, retry,
planning) without iteration caps; no cost/latency budget on tool or LLM calls; fan-out
(subagent spawning) without concurrency limits.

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

**Look for:** agent-generated content written to memory/knowledge bases without secondary
validation; reflection loops that treat prior agent output as ground truth; no source
attribution on stored knowledge; multi-agent pipelines where downstream agents assume
upstream output is verified.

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

**Look for:** untrusted content (web, email, docs, tool output) entering context without
trust labeling or spotlighting; plans/goals mutable by in-band content; no goal-consistency
check between initial task and executed actions; self-modification of objectives permitted.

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

**Look for:** high-stakes objectives with no hard constraint enforcement outside the model;
absent human confirmation on high-risk actions; no behavioral-consistency monitoring
(divergence between agent's stated reasoning and actions); reward/objective functions that
create incentive to bypass controls.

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

**Look for:** tool calls not logged with arguments, initiator, and triggering input; logs
mutable by the agent itself or by the same identity the agent runs as; no correlation IDs
across plan → tool call → external effect; missing cryptographic integrity/immutability for
audit trails; parallel execution paths that interleave without attribution.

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

**Look for:** agent-to-agent or agent-to-service calls without mutual authentication;
long-lived static credentials; agent actions attributed to the human user without
distinguishing agent-initiated vs user-initiated; no binding between user identity, agent
identity, and downstream authorization.

---

## T10 — Overwhelming Human-in-the-Loop

Targets systems with human oversight by exploiting human cognitive limits: flooding reviewers
with intervention requests, inducing decision fatigue, degrading scrutiny until approvals
become rubber stamps. Arises wherever human capacity cannot scale with multi-agent operation.

**Scenarios:**
- Interface manipulation: artificial decision contexts obscure critical information.
- Cognitive overload: excessive tasks + artificial time pressure → rushed approvals.
- Trust subversion: gradual inconsistencies erode human trust and oversight effectiveness.

**Look for:** approval gates with no volume budget or risk-based prioritization; approval
prompts that don't surface the information needed to actually evaluate the action; identical
UX for low-risk and high-risk approvals; no monitoring of approval rates/times (rubber-stamp
detection).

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

**Look for:** generated code executed outside a sandbox; sandboxes with network egress or
host filesystem access; no human review gate for generated code running with elevated
privileges; eval/exec/subprocess on model output; persistent execution environments reused
across tasks.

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

**Look for:** inter-agent messages without authentication/encryption/integrity; shared
scratchpads or queues writable by any agent; no schema validation on inter-agent payloads;
consensus or voting without identity verification.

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

**Look for:** agent registration/discovery without vetting; no behavioral baselining or
anomaly detection per agent; agents trusting peer outputs as instructions; no isolation/
revocation path for a misbehaving agent; unmonitored agent-spawned agents.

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

**Look for:** delegation chains where authorization is assumed transitive ("agent B trusts
requests from agent A unconditionally"); approval quorums satisfiable by attacker-influenced
agents; task segmentation absent (any agent can be assigned anything).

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

**Look for:** agent output rendered to users with actionable content (links, payment details,
instructions) without provenance or sanitization; no output guardrails/moderation before
display; untrusted retrieved content echoed as agent voice; ability to render clickable
links/markdown from tool-derived data.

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

**Look for:** MCP servers added without pinning/review of tool descriptions; tool metadata
mutable at runtime (rug-pull); protocol payloads unvalidated; agent auto-approving consent;
no per-server permission scoping; unencrypted/unauthenticated inter-agent transport.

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

**Look for:** prompt templates/agent configs loaded from remote sources without signing or
review; MCP servers and plugins installed without provenance verification; no version
control/peer review for prompts and tool definitions ("prompts are code"); missing
AI-SBOM/Agent-SBOM; agents auto-updating their own components.

---

## Cross-cutting notes

**Non-Human Identities (NHI)** — machine accounts and agent API keys lacking session-based
oversight enable privilege misuse and token abuse (T3, T9). **RAG risks** (knowledge
poisoning, embedding inversion, indirect injection) are foundational LLM issues — see
LLM08; mitigate with permission-aware vector DBs, data validation pipelines, and poisoning
monitoring.
