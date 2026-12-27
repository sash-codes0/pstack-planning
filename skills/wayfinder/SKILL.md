---
name: wayfinder
description: Carry product discovery across sessions by recording decisions, evidence, dependencies, and the next actionable question.
disable-model-invocation: true
---

# Wayfinder

Use Wayfinder for an uncertain product effort that needs several sessions. Own the decision map and its updates. When called by [Explore a Product](../planning-mode/playbooks/explore-a-product.md), return the relevant decision and context, then record the result when the caller returns it. When invoked directly to work a decision, use that playbook's investigation and decision procedures.

## Recover the current state

1. Read the supplied map and relevant decision records. Find the destination, scope, settled decisions, and the evidence behind them. Read the full record for the decision in hand and the dependencies that affect it.
2. Use the question the user named. Otherwise take the first actionable open question in map order. If it depends on missing evidence, carry forward that prerequisite. When no question is actionable, inspect the map's unspecified work and name what would unblock progress.
3. Keep settled decisions unless the user reopens one or new evidence changes it. Record a changed decision and update the questions that depended on it.

## Record the work

Keep one map per destination. Write down the intended outcome, scope, open questions in useful order, what is not yet specified, and links to settled decisions under **Decisions so far**. Keep each decision to one question that can change direction, scope, or acceptance. Include enough context for a fresh session to resume it.

- Record the material alternatives, supporting evidence, decision or current status, rationale, dependencies, and what evidence could reopen it. Summarize the conclusion on the map and link to the full resolution.
- Verify material facts before marking a decision settled. If access prevents a check, leave the decision open or explicitly conditional and record the missing evidence. Record which decision each investigation unblocks. Work independent questions while dependent ones wait.
- Move newly precise questions from **Not yet specified** to the open list or their own decision records. Record why an out-of-scope question was dropped.
- A scope can move into delivery planning when its material product questions have been settled or explicitly left outside that scope. Review **Not yet specified** against the handoff scope. The map can stay open for the rest of the product. Link to the scoped spec if one is published.

## Update the requested destination

For a tracker map, read `docs/agents/planning-tracker.md` and check available tools and authorization before writing. Reuse the map and existing decision issues. Publish decision issues only when their question is clear. Use the configured parent and blocking relations or body links. Record the resolution before closing an issue, then add or update its pointer on the map. Implementation tickets belong to the execution plan.

If the user requests local records, update the supplied file or the repository's existing planning location. Otherwise return the proposed map or updates in chat. If the user requests a spec, use [To Spec](../to-spec/SKILL.md) for the settled scope and verify authorization before publication.
