# Workflow: Review a Change or Component

Path convention: a bare reference file name (for example `runtime-controls.md` §4) means
`{baseDir}/references/<name>`. A `§n` after a skill file name is a section number in that file.

Targeted agentic-security review of a PR, diff, or single component (a new tool, an MCP
server integration, a memory layer, a prompt change). Faster than a full audit: scope the
threat surface to what the change touches, but verify the change's *interaction* with the
existing system, not the diff in isolation.

Scoping rules for this route (they override the SKILL.md Phase 1 defaults):

- Build the KC map, the Rule-of-Two table, and the hook-coverage table only for the agents
  and action paths that the change touches.
- Use one todo per in-scope TID. Skip the per-cluster todos.

## Phase 1: Scope the change

Entry: Review route chosen; the diff/component identified (via Bash `git diff` / `gh pr
diff`, or user-provided paths).

1. Read the full change plus the immediate context it plugs into (the tool registry it
   registers with, the loop that will call it, the memory it writes).
2. Classify what the change touches and derive the threat surface:

| Change touches | Threat surface to review |
|---|---|
| New/modified tool or function schema | T2, T3, T11 (+T16 if exposed via MCP/A2A) |
| Prompt / system prompt / tool description | T6, T15, T17 |
| Memory, RAG corpus, vector store, checkpoints | T1, T5 |
| Auth, credentials, token handling, roles | T3, T9 |
| Loop control, planning, reflection, retries | T4, T6, T7 |
| Logging, tracing, audit | T8 |
| Inter-agent messaging, orchestration, delegation | T12, T13, T14, T16 |
| Approval flows, notifications, user-facing output | T10, T15 |
| Dependencies, MCP servers, plugins, model version | T17 |
| Hooks, guardrails, callbacks, middleware, kill switches | T2, T6, T8 (+ the threat each control targets) |
| Repo-level agent config (`CLAUDE.md`, `AGENTS.md`, `.cursorrules`, `mcp.json`, agent settings files) | T17, T6 |
| Tool definitions, catalog manifests, agent cards, skill manifests, effect annotations | T16, T17 |
| Delegation, token exchange, OAuth/consent flows | T3, T9, T16 |

   Tag each touched element with its KC code
   (`{baseDir}/references/architecture-and-capabilities.md` §1).

3. Note explicitly which capabilities the change does NOT touch — these become the
   "Unaffected" line in the output.

Exit: threat surface list (TIDs + why) written.

## Phase 2: Review against the surface

Entry: surface list exists.

1. For each in-scope TID, apply its "Look for" indicators from
   `{baseDir}/references/threat-taxonomy.md` to the changed code AND to the composition question:
   does this change, combined with existing tools/memory/privileges, create a new path?
   The classic miss: a harmless read-only tool added to an agent that already has a send
   tool = new T2 exfiltration chain.
2. Mandatory checks regardless of surface:
   - Does the change introduce a new point where untrusted content enters the context? If
     yes, T6 is in scope even if the table above didn't select it.
   - Does the change add/modify anything a human will trust and act on? If yes, T15.
   - Are new actions logged with attribution? If not, note under T8 (Medium by default).
   - Does the change complete a Lethal Trifecta on any agent or path? Re-run the Rule-of-Two
     check for each agent the change touches
     (`{baseDir}/references/architecture-and-capabilities.md` §6). A new
     trifecta with no split or deterministic egress control is at least High.
   - Is each new consequential action gated by a hook that runs before it and fails closed
     (`{baseDir}/references/runtime-controls.md` §4)? A new path that bypasses the hooks is
     a finding. Framework callbacks that only observe (for example LangChain, LlamaIndex
     callbacks) are not gates, even when a comment calls them a guardrail.
3. Check for security-regression: does the diff remove/weaken an existing control
   (validation, approval gate, sandbox flag, scope restriction, hook, pin, approval TTL)?
   Any weakening is a finding even if the PR description justifies it. A hook changed from
   fail-closed to fail-open is a weakening.
4. Draft findings in the finding format (`{baseDir}/references/report-templates.md`),
   severity per SKILL.md scale, mitigation citing the playbook
   (`{baseDir}/references/mitigation-playbooks.md`).

Exit: each in-scope TID has a verdict.

## Phase 3: Report

Entry: each in-scope TID has a verdict.

1. Produce the compact "Review findings" output from `{baseDir}/references/report-templates.md`:
   verdict first (approve / approve with comments / changes requested), findings, scoped
   coverage matrix with the Unaffected line.
   Verdict rule: any Critical or High finding → changes requested; Medium only → approve
   with comments; none → approve.
2. List the revalidation triggers that the change fires. Use the numbered list in
   `{baseDir}/references/assurance.md` §5 and cite each trigger by its number. A changed
   tool name, description, or docstring counts as trigger 4 (instructions change) and,
   for MCP tools, trigger 8 or 9. For each trigger, name the scope elements, tests, or
   red-team scenarios to replay.
3. Run SKILL.md Phase 3 checks, scoped to this change: no blanks among in-scope TIDs; N/A
   reasons are capability-based; a Rule-of-Two verdict for each agent the change touches;
   a hook-coverage row for each action path the change adds or modifies.
4. Reply with the findings inline (no file output unless the user asks).

Exit: verdict delivered with complete scoped matrix.
