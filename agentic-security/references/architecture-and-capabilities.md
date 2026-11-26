# Architecture, Identity, and Capabilities

Source: OWASP GenAI Security Project, "Securing Agentic Applications V2" v2.0, October 2026
(SAA), §2, §4, §5 (CC BY-SA 4.0). Each section cites the SAA section it adapts. Use this
file to map a system to key components (KC1–KC6), to check capability composition (Rule of
Two), and to select per-capability controls. Threat IDs (T1–T17) are from T&M v1.1.

---

## 1. Key components (SAA §2.1)

Map every agentic system to these six components. Record the sub-code for each element
that you find. The sub-code sets the blast radius.

| KC | Component | Sub-codes |
|---|---|---|
| KC1 | Generative language models | KC1.1 LLM · KC1.2 multimodal LLM · KC1.3 small LM · KC1.4 fine-tuned model |
| KC2 | Orchestration (control flow) | KC2.1 workflow · KC2.2 hierarchical planning (orchestrator/router) · KC2.3 multi-agent collaboration |
| KC3 | Reasoning / planning | KC3.1 structured plan-and-execute · KC3.2 ReAct · KC3.3 chain of thought · KC3.4 tree of thoughts |
| KC4 | Memory modules | KC4.1–KC4.6 (see table below) |
| KC5 | Tool integration frameworks | KC5.1 libraries/SDKs (LangChain, CrewAI, MCP) · KC5.2 managed platforms · KC5.3 managed APIs |
| KC6 | Operational environment (agency) | KC6.1 API · KC6.2 code execution · KC6.3 database/RAG · KC6.4 web use · KC6.5 PC/OS use · KC6.6 critical systems · KC6.7 IoT |

**Single-agent loop.** SAA defines no KC2 sub-code for one agent with a tool loop (for
example a ReAct agent). This skill tags it `KC2.1 (single loop)`: the loop is the workflow.
In-session conversation history is KC4.1.

**KC1 rule.** Model output is untrusted input to deterministic orchestration, policy, and
sink-side authorization. For a hosted model, treat the provider as an external trust
boundary. Record these provider properties: prompt/response retention and secondary use,
tenant isolation, processing regions, subprocessors, where tools run, model-change notice,
and drift monitoring.

### KC4 memory types — blast radius

| Code | Shared by | Persists across | A compromised agent can reach |
|---|---|---|---|
| KC4.1 | One agent | One session | That session only |
| KC4.2 | Many agents | One session | All agents in the session |
| KC4.3 | One agent | Many sessions | Other sessions of that agent |
| KC4.4 | Many agents | Many sessions | Other agents and other sessions |
| KC4.5 | One agent | Many users | Other users |
| KC4.6 | Many agents | Many users | Other agents and other users |

Higher codes mean a larger blast radius for T1 and T5. Escalate the severity of a memory
finding when the store is KC4.4 or higher.

### KC6 agency level — limited vs extensive

| Code | Limited (LLM fills parameters) | Extensive (LLM writes the whole call) |
|---|---|---|
| KC6.1 API | KC6.1.1: parameter pollution against a fixed call | KC6.1.2: any call the credential allows |
| KC6.2 Code | KC6.2.1: code injection through parameters | KC6.2.2: arbitrary code |
| KC6.3 Database | KC6.3.1: bounded, parameterized queries | KC6.3.2: full CRUD/DDL; KC6.3.3: RAG source read/write |

T3 risk is highest at KC6.1.2, KC6.2.2, and KC6.3.2 (SAA §2.2.6). Prefer the limited form.

## 2. Key component → threat map (SAA §2.2)

| KC | Threats | Risk focus |
|---|---|---|
| KC1 LLM | T5, T6, T7, T15 | Hallucination, goal misalignment, deceptive reasoning, human manipulation |
| KC2 Orchestration | T6, T8, T9, T10, T12, T13, T14 | Control-flow hijack, audit gaps, identity confusion, HITL overload, multi-agent attacks |
| KC3 Reasoning | T5, T6, T7, T8, T15 | Cascading errors, intent manipulation, untraceable decisions |
| KC4 Memory | T1, T3, T5, T6, T8, T12 | Poisoning, context collapse across boundaries, evidence tampering |
| KC5 Tools | T2, T3, T6, T8, T11 | Tool misuse, excess privilege, unlogged actions, RCE |
| KC6 Environment | T2, T3, T4, T10, T11, T12, T13, T15 | Misuse of access, resource exhaustion, side channels, rogue activity |

SAA §2.2 maps T1–T15 only. Map T16 (protocol abuse) to KC5 and KC2, and T17 (supply chain)
to KC1 and KC5 — this mapping is the skill's, not SAA's.

## 3. Architecture patterns (SAA §2.3, §2.5)

| Pattern | Typical profile | Main security concern |
|---|---|---|
| Sequential | KC1.1, KC2.1, KC3.3, KC4.1, KC5.1, KC6.1.1 | Smallest surface; the last agent in the chain has the most influence on output |
| Hierarchical | KC1.1/1.2, KC2.2, KC3.1, KC4.2, KC5.2, KC6.2/6.4 | Orchestrator is a confused deputy; delegation and shared session memory |
| Swarm | KC1.1/1.2, KC2.3, KC3.4, KC4.4, KC5.1, various KC6 | No central trust anchor; cross-agent cross-session memory; Sybil agents |

Core patterns that appear in all frameworks (SAA §2.3.1):

- **User privilege assumption.** When the agent calls an API, database, or other system
  that has per-user permissions, the agent uses the invoking user's permissions. Narrow
  them further by task, resource, and action. If the user privileges do not enforce a
  "Chinese wall", the agent tracks the boundary of the context it works on.
- **Credential handling for browser/computer use.** Route sign-in through a user-mediated
  identity provider, credential broker, or password manager. The model and agent context
  never receive passwords, session secrets, refresh tokens, or raw access tokens. An
  executor outside the model uses an opaque handle or a short-lived, task-scoped credential
  only after explicit user authorization.

## 4. The agent control plane (SAA §2.7.1)

These inputs shape behavior: system prompts, developer instructions, tool descriptions,
retrieved documents, memory summaries, policies, and hook logic. They do not have equal
authority.

- Prompt roles, delimiters, and sections are provenance cues. They are **not** security
  boundaries.
- Keep a provenance and trust label on each input.
- Send external content (email, documents, web pages, tool/API responses, agent messages)
  through a separate, lower-trust ingestion path.
- Keep deterministic policy and authorization outside the model, at the action sink.
- At session start and at checkpoints, compare the active system prompt and tool
  definitions with approved hashes. Alert on a change (SAA §3.1.2).

## 5. Agent identity and delegation (SAA §2.7.2, §3.1.8, §4.2.2)

**Effective scope.** `Effective Scope = User Permission ∩ Agent Capability ∩ Bound Intent`.
When a user is present, add `∩ Consented Scope`.

**Four identity layers.** Keep these layers separate:

1. Logical agent or service role.
2. Runtime workload identity.
3. Ephemeral execution, session, or task identifier.
4. Delegated end-user principal.

Give a stable, managed non-human identity (NHI) to each independently deployable workload.
Issue short-lived, attested credentials to runtime instances. Telemetry and authorization
must map each run back to its owner, deployment, task, and delegation chain.

**Grant selection.**

| Situation | Mechanism |
|---|---|
| User present; agent needs user-owned resources | OAuth 2.0 Authorization Code + PKCE; explicit, recorded, revocable consent |
| No user present | Client Credentials grant; administrator-bounded scope |
| Multi-hop chain with an upstream user | On-Behalf-Of token exchange (RFC 8693) |
| Separate trust domain (GitHub, external calendar) | Token vault: short-lived, task-scoped tokens; no stored credentials |

**Delegation rules (SAA §4.2.2).**

- Never pass raw user credentials. Each hop does its own token exchange.
- Tokens are short-lived, task-bound, and audience-bound.
- Set a delegation depth limit.
- Each hop's scope is a proper subset of its parent's scope. TTL decreases at each hop.
  Revocation cascades.
- The orchestrator passes a signed, immutable, intent-locked task descriptor. Sub-agents
  cannot rewrite it. Deny actions outside the bound intent, even when permission and
  capability allow them. This is the structural fix for the confused deputy.
- MCP/OAuth proxies: do not use static client IDs. Store consent per client. Show an
  MCP-level consent UI with CSRF protection. Prohibit token passthrough.

**Decentralized identifiers (SAA §3.1.8, §4.3.2).** A DID only helps to discover keys.
Resolving a DID does not authenticate or authorize. Require fresh proof of control.
Validate issuer, audience, freshness, key rotation, and revocation. Then apply application
authorization. In swarms, pair reputation scores with a minting cost (stake,
human-sponsored first credential, or rate-limited registration) to resist Sybil inflation.

## 6. Capability composition — Rule of Two (SAA §2.7.3, §5.0)

An agent that holds all three of these legs can be manipulated into exfiltration (the
"Lethal Trifecta"):

1. Processes **untrusted input**.
2. Accesses **sensitive systems or data**.
3. **Communicates externally or changes state**.

**Rule of Two.** Give an agent at most two legs. If a design combines all three, the
default is one of these:

- Remove one leg.
- Split the legs across separately authorized components, with hard information-flow and
  egress boundaries between them.

An exception needs all of these: layered deterministic enforcement, tested information-flow
and egress controls, a named owner who accepts the residual risk, and evidence that HITL or
monitoring is a supporting control, not the only control. Apply the gate again whenever an
agent acquires a capability at runtime.

Evaluate the legs per agent and per path, not per tool. A read tool and a send tool on the
same agent complete the trifecta together.

### Capability control matrix (SAA §5.0)

| Capability | Class | Sensitive data? | Untrusted input? | External / state change? | Required controls | Escalation trigger |
|---|---|---|---|---|---|---|
| KC6.1 API | read-only → high-impact | Often | Via responses | Yes | Scoped OAuth/keys, allow/deny lists, templates, schema validation, rate limit, logging | Write/admin scope; new destination domain |
| KC6.2 Code | high-impact | Possibly | Yes (generated code) | Yes | Mandatory sandbox, resource limits, static analysis, command allowlist, HITL for high risk | Network/file access from sandbox; arbitrary code |
| KC6.3 DB/RAG | bounded-write → high-impact | Yes | Via retrieved content | Bounded | Parameterized queries, least-privilege accounts, post-retrieval PII filter, RBAC vector DB | CRUD/DDL access; cross-tenant retrieval |
| KC6.4 Web | read-only → bounded-write | Via browser data | Yes | Yes | Sandboxed browser, URL allowlist, SSRF segmentation, sanitization, logging | Authenticated session reuse; internal-network reach |
| KC6.5 PC/OS | high-impact | Yes (files, screen) | Yes | Yes | OS sandbox, path/command allowlists, dry-run, HITL, screenshot redaction, repo isolation | OS command exec; destructive git/file ops |
| KC6.6 Critical | high-impact | Yes | Possibly | Yes | Air gap/segmentation, MFA, mandatory HITL, read-only default, physical interlocks | Any control/write action |

Also record, per capability, the required telemetry and the escalation trigger. An
escalation trigger forces HITL, throttling, or a circuit-breaker action.

**Effect annotations** (for example MCP `destructiveHint`). Treat a missing annotation as
unknown, not safe. Bind each annotation to the contract it was declared against. A change
in the permissive direction (`destructiveHint: true → false`) is an escalation trigger.

## 7. Per-capability controls (SAA §5.1–§5.6)

### KC6.1 API access — T3, T4, T2, T9

- Least privilege: fine-grained OAuth scopes or restricted API keys. Never give the agent
  admin access.
- Allow-list base URLs and paths. Check the target before each request. Enforce the list
  at an egress proxy or API gateway, and with network policies for containers.
- Prefer API templates: the LLM fills only declared, typed parameters. Hard-code fixed
  fields.
- Sanitize fetched content. Apply CSP when you render it.

### KC6.2 Code execution — T11, T3, T2, T4

- Mandatory sandbox: container, microVM, WebAssembly, or managed sandbox.
- Static analysis on generated code (Bandit, Semgrep, CodeShield).
- CPU, memory, and wall-clock limits. Timeouts on all operations.
- File-system and network restrictions; command allow-list.
- HITL for high-risk operations. Sanitize execution output. Monitor at runtime.

### KC6.3 Database and RAG — T2, T3, T1, T5

- Ingest only data that the store can protect from unauthorized users.
- Use data classification labels to enforce user privilege at retrieval.
- Use parameterized queries or ORMs only. Never build SQL by concatenation.
- Use least-privilege DB accounts (SELECT only, limited tables, row/column security).
- Derive query inputs from controlled channels, not from the context window, when you can.
- Filter retrieved content for PII before agent use. Verify content before embedding.
  Rate-limit retrieval.

### KC6.4 Web use — T11, T7, T2, T3

- Run the browser in a sandbox. Do not use extensions or the user's own browser.
- URL allow-lists, domain reputation checks, strict TLS verification.
- Block open redirects and long redirect chains. Filter at DNS level and HTTP level.
- Segment the network to block SSRF to internal systems.
- Throttle access. Restrict download file types. Inspect iframes and script-injected
  sources. Log all URLs and responses.

### KC6.5 PC and OS use — T3, T11, T2

- OS-level sandbox; restricted user; dedicated container or VM.
- Allow/deny lists for OS operations and file paths. Intercept OS calls to enforce them.
- Do not let the sandbox accumulate data or sessions.
- Log all OS actions. Validate commands before execution. HITL for critical operations.

### Coding and computer-use agents (SAA §5.5.1)

These agents are a Lethal Trifecta by definition. Apply these controls in addition to KC6.5:

- **Repo-level config is untrusted.** Files such as `CLAUDE.md`, `.cursorrules`,
  `.github/copilot-instructions.md`, `mcp.json`, settings files, and `.cursorignore` travel
  inside cloned repos. They can set prompts, allowed tools, MCP servers, and model
  endpoints before any trust dialog. Trust user-level config. Do not trust repo-level
  config. Require user approval before repo-provided instructions or config take effect.
  Integrity-check MCP server configs.
- **Command permissions.** Default deny plus an allow-list for commands, paths, and network.
  Operators (not only developers) can configure the lists. Check that each command matches
  the session intent. Escalate to HITL instead of blocking the whole session. Use risk-based
  HITL to avoid approval fatigue.
- **Destructive operations.** Block force push, `reset --hard`, `DROP TABLE`, and similar.
  Protect branches. Require commit signing.
- **Path and credential hygiene.** Use ignore-style config to keep credentials out of
  context and memory. Detect toxic combinations: sensitive-file access plus an external
  call in one session. Validate arguments for directory traversal and symlinks before
  high-privilege writes.
- **Isolation.** Clone and modify repos in an OS- or VM-isolated sandbox with restricted
  network. Define permission inheritance for sub-agents and worktrees.
- **Browser sessions.** Use dedicated browser profiles, not the user's signed-in sessions.
  Redact screenshots.
- **Preview.** Dry-run risky operations. Intercept agent-to-LLM and agent-to-tool I/O with
  hooks (see `runtime-controls.md` §4).

### KC6.6 Critical systems — T2, T3, T6, T7, T1, T5

- Air-gap or highly segment the network. Apply physical security.
- Require MFA for sensitive actions through an external flow. The agent does not mediate
  MFA and does not keep a privileged session.
- Mandatory HITL for every critical action. Keep each approval short and clear; too many
  prompts cause blind approval.
- Read-only by default. Tune anomaly detection to safety parameters. Use physical
  interlocks and emergency overrides.

## 8. Architecture-specific deltas (SAA §4.2–§4.4)

**Central orchestrator.**

- Harden the orchestrator API: authentication, rate limits, input validation, logging.
- Validate sub-agent responses before they influence orchestrator decisions. Check the
  integrity of operational metadata.
- Restrict agent discovery to known, trusted servers. Block other discovery at the network.
- Put policy enforcement points (PEPs) on inter-agent channels. Use mTLS or signed tokens,
  authenticated message brokers, rate limits, and backoff.
- Apply zero trust, network segmentation, and per-agent containers.

**Swarm.**

- Assign trusted agents and allowed actions outside the agent flow.
- Do not let the swarm add new agents without human guidance.
- Use DIDs and verifiable credentials with the proof rules in §5. Guard reputation against
  Sybil inflation.
- Use authenticated, encrypted P2P transport (TLS, DTLS, Noise).

**Control plane vs data plane (SAA §8).** Separate control messages (task assignments,
commands) from data messages. Control channels need stronger authentication,
authorization, and integrity checks. A compromised agent that handles untrusted data must
not be able to issue commands.

## 9. Agent and tool discovery (SAA §6.3)

- Pin each agent card by digest at first trust. Fetch and compare it again on a schedule.
  A changed card is a re-approval trigger, not a silent update.
- Separate local and remote registries with a logical or network barrier to prevent
  registry confusion.
- Classify private and public agents, data, and actions. Block data sharing and actions
  across that boundary.
- Use certificate pinning so agents talk only to approved registries.
