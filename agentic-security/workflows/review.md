# Workflow: Review a Change or Component

Targeted agentic-security review of a PR, diff, or single component (a new tool, an MCP
server integration, a memory layer, a prompt change). Faster than a full audit: scope the
threat surface to what the change touches, but verify the change's *interaction* with the
existing system, not the diff in isolation.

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
3. Check for security-regression: does the diff remove/weaken an existing control
   (validation, approval gate, sandbox flag, scope restriction)? Any weakening is a
   finding even if the PR description justifies it.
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
2. Run SKILL.md Phase 3 checks on the scoped matrix (no blanks among in-scope TIDs; N/A
   reasons are capability-based).
3. Reply with the findings inline (no file output unless the user asks).

Exit: verdict delivered with complete scoped matrix.
