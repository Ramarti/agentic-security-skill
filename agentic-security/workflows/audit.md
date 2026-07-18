# Workflow: Audit an Existing Agentic System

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
2. Read the hits that matter (agent entry point, tool registry, memory layer, prompt
   sources, MCP config). Build the same architecture map as the design workflow: agents,
   tools (capability + privilege each), memory, protocols, human touchpoints.
3. Finalize the capability profile Q1-Q6 from evidence (file:line for each YES).
4. For large codebases (>~20 relevant modules): batch modules into thematic groups and
   delegate discovery per group via the Task tool (Explore subagents) — one subagent per
   group, never one per file. Instruct each subagent to return, as markdown: the agents,
   tools (capability + privilege each), memory stores, protocols, and human touchpoints it
   found in its group, each with a file:line anchor.

Exit: architecture map with file:line anchors; applicable threat set fixed; todo per threat
cluster.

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
4. **Q4 cluster (T3/T9/T16):**
   - Long-lived tokens? Mutual auth between agents/services? User-vs-agent action
     attribution?
5. **Q5 cluster (T10/T15):**
   - What reaches humans? Links/instructions/payment-relevant data rendered from
     tool-derived content without sanitization?
   - Approval gates: do they show enough context to judge? Volume-bounded? Risk-tiered?
6. **Q6 cluster (T12/T13/T14):**
   - Inter-agent messages authenticated? Schema-validated? Shared scratchpads writable by
     all? Delegation chains with transitive trust? Behavioral monitoring per agent?

For each confirmed weakness, draft a finding immediately (format in
`{baseDir}/references/report-templates.md`): threat ID, file:line, severity per SKILL.md scale,
concrete failure scenario (input → mechanism → impact), mitigation from the matching
playbook (preventive + detective). Mark the todo done only when the cluster has either
findings or Assessed-OK evidence.

Exit: every applicable threat has a verdict with evidence.

## Phase 3: Report

Entry: every applicable threat has a verdict with evidence.

1. Assemble the audit report using the "Audit report" template
   (`{baseDir}/references/report-templates.md`): summary, system map,
   findings by severity, observations (good controls seen), full T1-T17 coverage matrix,
   remediation order.
2. Remediation order: Criticals first, then cheapest structural fixes that close multiple
   findings (e.g., sandboxing often closes T11 + parts of T2/T17).
3. Run SKILL.md Phase 3 (verify coverage). Re-check T15 and T8 explicitly — they are the
   most commonly skipped.
4. Write the report to a file (default `agentic-security-audit-<date>.md` in the scope
   root or docs/) and summarize the top findings in the reply.

Exit: report written, coverage matrix complete, no blank verdicts.
