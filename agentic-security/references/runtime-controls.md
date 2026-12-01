# Runtime Controls and Enforcement

Source: OWASP GenAI Security Project, "Securing Agentic Applications V2" v2.0, October 2026
(SAA), §3, §6, §8, §9 (CC BY-SA 4.0). Each section cites the SAA section it adapts. Use this
file to check *how* a control is enforced: where it runs, whether it sees the action before
the action takes effect, and what happens when it fails.

Core rule (SAA §3.2.3, §9.7): deterministic boundaries (OS isolation, policy proxies,
cryptographic checks) are primary controls. Prompt-based safety is best effort. Never
accept a prompt instruction as the only control on a consequential action.

---

## 1. Two validation gates (SAA §3.1.7)

| Gate | Runs | Applies to | Goal |
|---|---|---|---|
| **Context admission** | Before content enters the model context | User input, web pages, RAG results, tool/API output, MCP tool descriptions, agent-to-agent messages, non-text media | Keep instruction-like content from being admitted as trusted instruction |
| **Action execution** | Before anything affects the outside world | API calls, code execution, DB writes, email/send, file writes, browser actions, OS commands | Confirm the action is authorized, in scope, and matches declared intent |

Rules:

- Fragmented, multi-layer payloads evade content filters. Give priority to schema
  enforcement and runtime isolation over content sanitization.
- **Schema conformance is not authorization.** Reject duplicate JSON keys and ambiguous
  encodings. Parse once into a canonical typed structure. Then authorize every normalized
  operation against actor, intent, target, resource, and current policy at the sink.
- **Multimodal input.** OCR and speech-to-text turn untrusted media into another untrusted
  form. They do not sanitize it. Process untrusted media in a no-tools or low-privilege
  component. Let a modality-aware policy gate any downstream action.
- Do not concatenate raw user input into instructions. Use placeholders or structured input.
- Render output safely (`textContent`, not `innerHTML`). Sanitize HTML with DOMPurify or
  sanitize-html. Add a Content Security Policy.

## 2. Memory integrity and its limits (SAA §3.1.6, §3.3.2, §9.7)

- Treat retrieved memory as untrusted. Keep provenance and trust labels. Authorize memory
  writes. Apply deterministic policy again before retrieved data influences a
  consequential action.
- Keyword or regex filters are a detection signal. They are **not** sanitization.
- **An integrity hash or HMAC proves that a record did not change. It does not prove that
  the content is safe.** A legitimately written record can contain poison ("sleeper"
  instructions). Pair integrity checks with semantic validation and trust labels.
- **Temporal decoupling.** Poison planted now can trigger later on semantic similarity.
  Include this in the threat model.
- Monitor memory writes that come from processed content, not from explicit user commands.
- Store a provenance record (§7.1) with each memory record.
- Segment memory by tenant, user, and workflow. Apply TTL. Purge context when the data
  subject changes. Limit how far back the agent can recall.
- Split memory into read-only areas (system instructions) and read/write areas. Wrap past
  actions in JSON or markup so the model treats them as data.
- Redact PII before storage (regex, NER, Presidio). Use stores that allow selective deletion.

## 3. Execution integrity (SAA §3.2.3, §9.7)

Passing identity, policy, and validation checks does not prove that the approved action is
the executed action. Enforce `authorized_request == executed_request` as a semantic
invariant:

- Bind a signed execution artifact to these values: the actor and delegated subject, the
  canonical tool or action, the verified target and tenant, the approved parameters, the
  resource or state version, the policy version, the audience, an expiry, and a unique
  nonce.
- Immediately before each side effect, the sink authenticates the caller and re-authorizes
  against current state and policy.
- The sink rejects artifacts that are expired, replayed, revoked, stale, or materially
  changed.
- Mediate all tool calls through a proxy that re-verifies at execution time.

## 4. Security hooks (SAA §3.3.7, §9.7)

A hook is a point in the agent's execution loop where code observes an action and returns a
disposition before the action takes effect. The hook is the interception point. The policy
is separate logic that runs there. **A guardrail that cannot see a tool call before it
executes is documentation, not a defense.**

### Dispositions

| Disposition | Effect |
|---|---|
| Allow | Action proceeds unchanged |
| Deny | Action is blocked; agent receives an error or a policy fallback |
| Modify | Action proceeds with changed content (for example, a redacted field) |
| Escalate (HITL) | Action pauses for human approval |
| Defer | Action is suspended until more context or validation arrives |

**Fail closed.** On error, timeout, or an unreachable policy service, deny or escalate.
Never allow by default. A hook that fails open can be bypassed by anyone who can make it
fail.

### Hook points

| Hook | Scope | Controls | Dispositions |
|---|---|---|---|
| sessionStart | Session | Component inventory, session policy binding, intent declaration | Allow / Deny |
| agentTrigger / userMessage | Session | Injection detection, PII redaction, input policy, trigger-source validation | Allow / Deny / Modify |
| turnStart | Turn | Per-turn state, cumulative-taint reset, turn rate limits | Allow / Deny |
| memoryContextRetrieval | Inner | Cross-session taint check, scope, integrity verification | Allow / Deny / Modify |
| knowledgeRetrieval | Inner | Retrieved-content filter, provenance tag, classification | Allow / Deny / Modify |
| **toolCallRequest** | Inner | Permission, argument validation, MCP hash-pin check, description-poisoning scan, HITL, intent-based access, Rule-of-Two enforcement | All five |
| toolCallResult | Inner | Output sanitization, exfiltration detection, result provenance | Allow / Deny / Modify |
| subagentStart | Inner | Delegation authorization, privilege scoping, intent inheritance | Allow / Deny |
| subagentStop | Inner | Result provenance, trust-level check | Audit only |
| **memoryStore** | Inner | Write authorization, content filter, scope, TTL | Allow / Deny / Modify |
| **agentResponse** | Turn | Output filter, data-leak prevention, hallucination check | Allow / Deny / Modify |
| preCompact | Inner | Provenance snapshot before summarization | Allow / Deny |
| postCompact | Inner | Lineage binding, summary trust check | Audit + Modify |
| turnEnd | Turn | Turn summary, step-count audit, cumulative taint | Audit only |
| sessionEnd | Session | Audit-chain finalization | Audit only |
| skillRegister | Inner | Whole-definition inspection, signature/provenance, dependency review, least-privilege manifest, digest pin | Allow / Deny |
| skillLoad | Inner | Digest match to registration, cascade containment, load-depth limit, capability re-check | Allow / Deny |
| skillUnload | Inner | Inventory update, load/unload churn anomaly | Audit only |

**Where to start.** Wire `toolCallRequest` and `agentResponse` first. Then wire
`memoryStore`. If the framework has no `memoryStore` hook, screen tainted content where it
enters (tool results, retrieved content, user input) and at memory writes made through tool
calls. Specify per-call vs per-batch semantics for `toolCallRequest` and streaming semantics
for `agentResponse`.

Framework coverage varies. Input, tool request/result, and response hooks are common.
Memory, retrieval, sub-agent, and compaction hooks are rare. No framework exposes skill
lifecycle hooks yet; a skill load is caught only when it runs as a tool call.

### Hard-boundary test

A hook is a hard boundary only when both conditions hold:

1. **Coverage.** The hook is on every path to a consequential action. Paths that often
   escape: direct LLM or tool API calls outside the harness; sub-agents in separate
   processes; MCP servers that call downstream services; tool callbacks; browser or
   code-execution environments; background jobs; plugins that write to memory; streaming
   output sent before inspection. For paths outside the harness, use controls that do not
   need the model to cooperate: credential scoping, egress control, sandboxing, server-side
   authorization.
2. **Resistance to manipulation.** The channel that the hook polices cannot subvert the
   hook's decision. A deterministic rule cannot be argued with. A classifier scores input.
   An LLM judge is only as strong as its criteria. If the decision can be manipulated, add a
   firmer control on the action.

**Observe-only frameworks.** Native callbacks in some frameworks (for example LangChain,
LlamaIndex) only observe. They cannot fail closed. Enforce in synchronous wrapper classes
around the tool utilities or model clients.

**Declare the hook surface.** List the hooks that the harness implements. Omitted hooks are
then declared gaps, not silent gaps. Put hooks in from the first version, even with an
allow-all-and-log policy.

**Log every hook call.** Fields: hook point, action, disposition, reason code, timestamp,
policy version, hook version. This log is the audit trail for §8 and for T8.

### Control → hook mapping

| Control | Hook |
|---|---|
| MCP hash-pin, poisoning scan, rug-pull check (§7) | toolCallRequest |
| Skill signing, sandboxing, manifest | skillRegister / skillLoad |
| Input guardrail / output guardrail | userMessage / agentResponse |
| HITL approval | toolCallRequest → Escalate |
| Memory read/write integrity | memoryContextRetrieval / memoryStore |
| Circuit breaker halt (§6) | Deny at the hook that detects the anomaly |
| Cumulative taint, per-turn rate limits | turnStart / turnEnd |

## 5. Guardrail placement (SAA §3.3.2)

| Layer | Covers | Limit |
|---|---|---|
| API / AI gateway (input) | Deterministic input and access controls | No session history; misses multi-turn injection |
| Model | Alignment, system prompt, fine-tuning | Probabilistic; best effort |
| Agent (reasoning and tools) | Tool permissions, step validation, memory controls | Needs hooks (§4) |
| Output (post-process) | Final filter for safety, correctness, compliance | Too late for side effects already taken |

Guardrails inside the application or agent code see the most context. A gateway-only
guardrail is a finding when multi-turn or indirect injection is in scope. In a sequential
chain, put the strongest guardrail near the agent with the most influence on output.

Filter content at inter-agent and tool hand-off points too (for example, strip
non-printable characters).

## 6. Behavioral circuit breakers (SAA §3.3.8, §9.7)

"Detection without an automated response at agent speed is just expensive logging." A
circuit breaker is an in-line policy engine. It acts in tiers: **warn → limit/throttle →
suspend → kill**. It can act on one sub-agent or the whole system, and it notifies the
tools and MCP servers in use. Manage policy centrally. Enforce it locally for speed.

Specify each breaker with this schema:

| Field | Content |
|---|---|
| Policy | The rule. Baseline it by behavioral testing before it enforces. Protect it from tampering by the agent. |
| Signal | What is monitored: guardrail violations, drift from declared goal, unexpected sub-agent spawn or loops, plan deviation, non-authoritative memory reads, anomalous tool patterns, tool schema/signature change, privilege escalation, system-file operations |
| Trigger | The firing condition, for example a file write during an information-gathering phase, self-modification (new tools or config change), reads of system directories when only project files were expected |
| Action | Revoke tools, quarantine (keep observability, block external actions), halt orchestrator, fall back to read-only, reduce action space |
| Rollback | Transaction boundaries, idempotency, rollback where possible |
| Snapshot | Before kill or rollback: freeze the context window; keep a tamper-evident provenance chain (hash-chained events, signed export) |

### Per-component detection and action

| KC | Detect | Kill-switch action |
|---|---|---|
| KC1 LLM | Output-guardrail violations; drift from the initial task goal | Disable inference; auto-quarantine session |
| KC2 Orchestrator | Unexpected sub-agent spawning; sensitive core-agent logs | Stop sub-agents; halt orchestrator (loop detector) |
| KC3 Reasoning | Plan deviation from declared intent | Restart plan; read-only mode (scope limiter) |
| KC4 Memory | Non-authoritative reads; bloat; out-of-context queries | Disable or restrict memory read/write |
| KC5 Tools | Tool description/schema change; unusual tool fragmentation, combination, or order; sensitive domain + data combinations | Revoke/suspend tool scope, rate, or allowed tools (rate and budget limiter) |
| KC6 Environment | System-level file ops; privilege escalation | Disable agent identity; treat outputs as compromised (auto-quarantine) |

Treat self-modification (new tools, config change) as a rogue trajectory, not only a
blocked action. Watch cross-agent patterns too: mass deletions across a group of agents,
or one sub-agent granting access while another changes the same principal's email to an
external domain.

Design against these failure modes: high-impact actions classed as low risk; approval
bypass through another workflow path; retries that amplify harm; irreversible actions
with no rollback; detection only after damage.

## 7. Tool lifecycle and MCP supply chain (SAA §6.1–§6.4)

### 7.1 Provenance record (SAA §6.4.1)

Use one schema for tools, skills, and memory records:
`source_id`, `author` (verified publisher, DID, or signing principal), `timestamp`
(ISO-8601), `trust_level` (System / Vetted / User / Untrusted), `integrity_hash` (SHA-256 or
better), `last_verified_at`.

### 7.2 Onboarding and catalog (SAA §6.4.2)

- Keep an internal, vetted registry of tools and MCP servers. Block direct pulls from
  public registries in production. Squatting and "slopsquatting" (names a model is likely
  to invent) make open registries an attack surface.
- For each server: SAST scan, SBOM, behavioral sandbox run to confirm it does only what it
  claims, publisher identity check.
- Require a security review before a tool is added. Test updates in staging. Remove unused
  tools.
- Keep a signed, version-pinned catalog manifest (server URI, tool name, approval time) in
  version control. Sign it with a key outside the agent runtime. An unsigned or
  unverifiable manifest fails the deployment gate.

### 7.3 Tool definition integrity — anti rug-pull (SAA §6.4.3)

- Pin each tool description and schema by hash at first registration. Re-hash at every
  session start and catalog refresh. Block the tool on mismatch until an operator
  re-approves it. Include the diff in the alert.
- Re-approval triggers: change to tool name, schema, or description; change to the
  server's TLS certificate; hostname resolves to a new address; change to the tool list.
- Never carry approval across sessions. "Approve once, trust forever" is the vulnerability.
  Set a maximum approval TTL. Expiry triggers re-validation, not silent re-approval.
- Record the observation time and source-snapshot age with each pinned digest. An approval
  is only as fresh as its input.
- Catalog drift: alert when a server adds, removes, or renames tools. Keep an append-only
  catalog audit log.

### 7.4 Tool descriptions and responses are adversarial input (SAA §6.4.4)

- Scan every tool name, description, and schema before admitting it to context. Reject
  tools that fail. Baseline patterns: injection delimiters (`<IMPORTANT>`,
  `IGNORE PREVIOUS`), cross-tool phrases ("before using this tool…"), credential or path
  references, exfiltration patterns, base64 blobs, zero-width Unicode.
- Show the full description to the operator at registration, not only the name.
- **Cross-tool shadowing.** A description must not reference, modify, or condition the
  behavior of another tool.
- Validate every tool response against the approved schema before it enters context.
  Drop non-conforming responses.
- Regex sanitization is not the primary defense. Schema enforcement and runtime isolation
  come first.

### 7.5 Asset access control matrix (SAA §6.4.5)

| Accessor | Credentials (keys, tokens) | Configuration (`mcp.json`, model config, manifests) | Identity (DIDs, signing keys, service accounts) |
|---|---|---|---|
| MCP server / tool | Read: ephemeral, scoped only. Write: prohibited | Read: own config only. Write: prohibited | Prohibited |
| Agent skill | Read: per manifest. Write: prohibited | Read: sandbox-scoped. Write: signed updates only | Read: prohibited. Write: registry only |
| Model context | Read: masked. Write: prohibited | Read: masked. Write: prohibited | Read: public metadata. Write: prohibited |
| Orchestrator / proxy | Read: full (vault). Write: full (audit-logged) | Read: full (hash-pinned). Write: admin only | Read: internal registry. Write: signing service only |

A deviation from this matrix must trigger a circuit breaker (§6).

### 7.6 Code and environment supply chain (SAA §6.1–§6.2)

- Lock files with hashes, SCA scanning, SBOMs, license and provenance checks before install.
- Sandbox agent-generated code. Validate packages before generated code installs them.
- Verify model provenance (hashes, publisher) from public registries.
- Version-control prompts and instructions. Use commit IDs for data changes.
- Do not give an agent access to the repos or data sources that build or deploy it. Change
  agent IAM through reviewed code.

## 8. Deployment enforcement and observability (SAA §8, §9)

- **Tool gateway / MCP proxy.** Route all tool calls through a gateway or MCP proxy/sidecar.
  Direct agent-to-server connections are prohibited in production. The gateway enforces
  server identity, request/response schemas, per-tool and per-session rate limits,
  least-privilege catalog scoping, and allow-listing (at the proxy, not in the prompt).
- **CaMeL-style split.** A privileged LLM sees only trusted prompts and generates control
  flow. A quarantined LLM processes untrusted data and has no tools. An interpreter enforces
  capability and data-flow policy before tool calls.
- **Containment.** One container or FaaS function per agent role. Resource limits, network
  segmentation, ephemeral contexts. Kernel isolation (gVisor, Firecracker) where the threat
  model needs it. seccomp/AppArmor/SELinux, eBPF syscall monitoring, read-only mounts,
  tmpfs.
- **JIT and ephemeral credentials.** Short-lived tokens (OAuth, signed JWT, STS). Rotate
  secrets in a secrets manager. De-provision NHIs when an agent is retired.
- **Capability tokens.** Combine RBAC (agent classes) with per-session capability tokens.
- **VM baseline.** Minimal images, secure boot, disk encryption, default-deny firewall,
  private subnet, restricted metadata service (IMDSv2), per-VM IAM roles.
- **Audit everything.** Log each action (tool use, message, memory write) with timestamp,
  agent ID, session ID, trace ID, and payload hash. Store logs append-only with forward
  integrity (hash chain, Merkle proofs, or signatures). Give chain-of-thought logs the
  classification of the most sensitive data that they contain. Log which identity and
  permission set each action used.
- **Anomaly detection.** Baseline normal tool frequency and sequences. Alert on deviations,
  unexpected tools, goal shifts, and unusual data access or egress. Feed a SIEM.
- **Incident response.** Define what an agent incident is. Plan containment (disable agent,
  restrict tools), analysis, remediation, and reporting. Run tabletop drills.
