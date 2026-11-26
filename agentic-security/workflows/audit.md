# Workflow: Audit an Existing Agentic System

Path convention: a bare reference file name (for example `runtime-controls.md` §4) means
`{baseDir}/references/<name>`. A `§n` after a skill file name is a section number in that file.

Assess a codebase/deployment against T1-T17 and produce an audit report with findings and a
coverage matrix.

Freedom calibration: Phase 1 is medium-freedom (systematic discovery), Phase 2 is
high-freedom (evidence hunting guided by indicators), Phase 3 is low-freedom (exact finding
format and severity scale).

## Phase 1: Discover the system

Entry: Audit route chosen; scope (repo/paths) known.

1. Locate the agentic core with bounded searches. One Grep pass per concept across the
   scope (combine alternatives into single regexes; do NOT grep per-file or per-keyword):
   - Agent loops / frameworks: `langchain|langgraph|crewai|autogen|openai\.agents|anthropic|claude|agent`
   - Tool definitions: `@tool|function_call|tool_use|tools\s*[=:]|inputSchema|registerTool`
   - Memory / RAG: `vector|embedding|chroma|pinecone|weaviate|pgvector|memory|checkpoint`
   - Execution: `subprocess|exec\(|eval\(|os\.system|child_process|Deno\.run|docker`
   - Protocols: `mcp|modelcontextprotocol|a2a|agent2agent|sse.*tool|stdio.*server`
   - Prompts: Glob for `*prompt*`, `*.prompt`, `*system*`, `agents/*.md`, `.claude/`
   - Identity/secrets: `api_key|token|service_account|role|rbac|scope`
   - Delegation: `token_exchange|on_behalf_of|obo|urn:ietf:params:oauth|pkce|client_credentials|passthrough`
   - Enforcement points: `hook|callback|guardrail|middleware|interceptor|before_tool|on_tool|pre_tool|post_tool|moderation`
   - Tool integrity: `sha256|digest|pin|manifest|allowlist|destructiveHint|readOnlyHint`
   - Repo-level agent config: Glob for `CLAUDE.md`, `AGENTS.md`, `.cursorrules`,
     `.cursor/`, `.github/copilot-instructions.md`, `mcp.json`, `.mcp.json`,
     `.claude/settings*.json`, `.cursorignore`
2. Read the hits that matter (agent entry point, tool registry, memory layer, prompt
   sources, MCP config, hook/guardrail wiring). Build the same architecture map as the
   design workflow: agents, tools (capability + privilege each), memory, protocols, human
   touchpoints. Tag each element with its KC code
   (`{baseDir}/references/architecture-and-capabilities.md` §1).
3. Finalize the capability profile Q1-Q6 from evidence (file:line for each YES).
4. Build the Rule-of-Two table from evidence: for each agent, the file:line that gives it
   untrusted input, sensitive data, and external communication
   (`architecture-and-capabilities.md` §6).
5. For large codebases (>~20 relevant modules): batch modules into thematic groups and
   delegate discovery per group via the Task tool (Explore subagents) — one subagent per
   group, never one per file. Instruct each subagent to return, as markdown: the agents,
   tools (capability + privilege each), memory stores, protocols, hooks/guardrails, and
   human touchpoints it found in its group, each with a file:line anchor and KC code.

Exit: architecture map with file:line anchors and KC codes; Rule-of-Two table; applicable
threat set fixed; todo per threat cluster.

## Phase 2: Assess each applicable threat cluster

Entry: Phase 1 map exists.

For each applicable threat (todo item), gather evidence for or against using the "Look for"
indicators in `{baseDir}/references/threat-taxonomy.md`. Minimum checks per cluster:

1. **Q1 cluster (T6/T7/T8):**
   - Trace one full loop iteration: where does untrusted content enter the context? Is it
     labeled/spotlighted, or concatenated raw into the prompt?
   - Can in-band content alter goals/plans? Any goal-consistency check?
   - Read the logging: are tool calls logged with arguments, initiator, and triggering
     input? Can the agent's identity modify its own logs?
2. **Q2 cluster (T1/T5):**
   - Find every memory/vector write. Is the content validated? Provenance recorded?
     Session-isolated? Shared across users/agents?
   - Is agent-generated output persisted and later recalled as fact?
3. **Q3 cluster (T2/T3/T4/T11/T16/T17):**
   - Build a tool-capability table. Flag read+exfiltrate combinations, free-text params
     reaching shells/queries, missing rate limits.
   - Check identity: what credentials does each tool use? Broader than the user's? Standing
     or JIT?
   - Code execution: sandboxed? Network egress from sandbox? Reused environments?
   - Loops/fan-out: iteration caps, cost budgets, concurrency limits?
   - MCP/A2A: servers pinned/reviewed? Tool descriptions static? Consent flows enforced?
   - Supply chain: prompts/tool definitions version-controlled and reviewed? Remote prompt
     loading? SBOM for agent components?
   - Tool lifecycle (`runtime-controls.md` §7): definitions hash-pinned and re-checked each
     session? Approval TTL? Re-approval on changed certificate, address, or tool list?
     Description scan for hidden instructions and cross-tool shadowing? Responses
     schema-validated before they enter context? Calls routed through a gateway or proxy,
     or direct to servers?
   - Execution integrity (`runtime-controls.md` §3): can the executed request differ from
     the approved request (HITL approves one payload, executor sends another)?
   - KC6 level: is each capability limited or extensive? Is the extensive form needed?
   - Coding agents: does repo-level agent config take effect without user approval
     (`architecture-and-capabilities.md` §7)?
4. **Q4 cluster (T3/T9/T16):**
   - Long-lived tokens? Mutual auth between agents/services? User-vs-agent action
     attribution?
   - Delegation (`architecture-and-capabilities.md` §5): raw token passthrough? OBO
     exchange per hop? Scope narrowed per hop? Depth limit? Intent bound to the
     authorization? Credentials visible in model context?
5. **Q5 cluster (T10/T15):**
   - What reaches humans? Links/instructions/payment-relevant data rendered from
     tool-derived content without sanitization?
   - Approval gates: do they show enough context to judge? Volume-bounded? Risk-tiered?
6. **Q6 cluster (T12/T13/T14):**
   - Inter-agent messages authenticated? Schema-validated? Shared scratchpads writable by
     all? Delegation chains with transitive trust? Behavioral monitoring per agent?
   - Control messages separated from data messages? Task descriptor signed and immutable?
     Can agents spawn agents or mount tools without a trigger?
7. **Enforcement layer (all clusters):** build the hook-coverage table
   (`runtime-controls.md` §4):
   - List each consequential action path (tool call, memory write, outbound message,
     user-facing response, sub-agent start).
   - For each path, record the hook or sink check that gates it, with file:line.
   - Check that the hook runs before the action, not after. Observe-only callbacks do not
     count.
   - Check the error path: on exception or timeout, does the hook deny, or does the action
     proceed?
   - List paths that bypass the harness (direct SDK calls, sub-processes, background jobs,
     MCP servers calling downstream). Check for a model-independent control on each.
   - Check where injection guardrails run (gateway only, or inside agent code)
     (`runtime-controls.md` §5).
   - Check for circuit breakers or kill switches, their tiers, and whether the agent can
     change their policy (`runtime-controls.md` §6).
   Report a gap under the threat that the missing control was meant to stop.

For each confirmed weakness, draft a finding immediately (format in
`{baseDir}/references/report-templates.md`): threat ID, file:line, severity per SKILL.md scale,
concrete failure scenario (input → mechanism → impact), mitigation from the matching
playbook (preventive + detective). Mark the todo done only when the cluster has either
findings or Assessed-OK evidence.

Exit: every applicable threat has a verdict with evidence.

## Phase 3: Report

Entry: every applicable threat has a verdict with evidence.

1. Assemble the audit report using the "Audit report" template
   (`{baseDir}/references/report-templates.md`): summary, system map with KC codes,
   Rule-of-Two table, hook-coverage table, findings by severity, observations (good
   controls seen), full T1-T17 coverage matrix, remediation order.
2. Remediation order: Criticals first, then cheapest structural fixes that close multiple
   findings. Examples: sandboxing often closes T11 + parts of T2/T17; splitting a trifecta
   agent often closes several T2/T6/T15 findings; a fail-closed `toolCallRequest` hook
   often closes several enforcement gaps.
3. Run SKILL.md Phase 3 (verify coverage). Re-check T15 and T8 explicitly — they are the
   most commonly skipped.
4. Write the report to a file (default `agentic-security-audit-<date>.md` in the scope
   root or docs/) and summarize the top findings in the reply.

Exit: report written, coverage matrix complete, no blank verdicts.
