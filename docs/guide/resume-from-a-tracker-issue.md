# Resume from a tracker issue

Open a session in the code repository and give [Planning Mode](../../skills/planning-mode/SKILL.md) the artifact URL, the outcome you need, and where to stop. Read `docs/agents/planning-tracker.md` for the selected tracker. If access fails, establish that limitation before treating a record as missing. The [tutorial](./README.md) shows how these artifacts develop over several sessions.

## Continue a product decision

```text
Use $pstack-planning:planning-mode. Resume receipt recovery from <map URL>
and <decision URL>. Read their evidence and decide whether the pending
state gives the cashier enough information to continue safely. Draft the
resolution, its effects on the map, and the next open question in chat.
```

[Wayfinder](../../skills/wayfinder/SKILL.md) carries the map and its decisions across sessions. Check that the result records evidence, uncertainty, the decision, and any questions that depend on it. Request tracker updates explicitly when you want to persist the resolution.

## Plan delivery of an accepted scope

```text
Use $pstack-planning:planning-mode. Read the accepted receipt recovery spec
at <spec URL> and its linked map. Plan delivery of confirmed receipt recovery
and pending display. Leave the independent manager reprinting question in
the map. Draft the execution plan in chat with ownership, failures, slices,
and verification. Stop after the plan.
```

The [Plan delivery](../../skills/planning-mode/playbooks/plan-delivery.md) playbook carries forward the settled behavior. Supply an existing plan URL when one exists so the session can reuse its decisions and update the affected scope.

## Complete an implementation handoff

```text
Use $pstack-planning:planning-mode. Read <plan URL>, its linked spec, and the
existing implementation tickets. Draft the missing tickets, reuse tickets
that already cover a slice, and identify gaps in ownership or acceptance
checks. Keep the proposed updates in chat.
```

Check that each ticket defines its current work, related deferred work, proof, and actual blockers. Use [To Tickets](../../skills/to-tickets/SKILL.md) with an explicit publication request when the plan is settled and you want tracker issues. Every published ticket links directly to the spec and execution plan.

## Implement one ticket

```text
Use $pstack-codex:engineering-mode to implement <ticket URL>. Read its linked
spec and execution plan, preserve its scope, and verify behavior through
the acceptance checks. Stop after local verification.
```

This starts the companion [Engineering Mode](https://github.com/sash-codes0/pstack-codex/blob/main/skills/engineering-mode/SKILL.md) implementation workflow. If you request PR delivery, link the PR to the ticket and include accessible verification evidence. Keep any required production check open until production evidence exists.
