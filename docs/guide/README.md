# Plan software with Planning Mode

Use [Planning Mode](../../skills/planning-mode/SKILL.md) to explore a product, make design decisions, and prepare work for implementation. Start in the code repository with pstack-planning and pstack-codex available. Bring the goal, existing artifacts, and the point where this session should stop.

This tutorial follows a POS receipt recovery change. A cashier completes a sale, the printer responds, and the connection drops before the POS shows confirmation. The team needs to decide what the cashier should see on reconnect.

```mermaid
flowchart LR
    A["Goal or existing artifact"] --> B{"Is the requested scope settled?"}
    B -->|"Product questions remain"| C["Explore a Product"]
    C -->|"Resume later"| D["Wayfinder map"]
    D --> C
    C -->|"A scope is settled and a plan is requested"| E["Plan Delivery"]
    B -->|"Yes, and a plan is requested"| E
    E --> F["Spec, plan, or tickets as requested"]
```

## Start with a useful prompt

A good prompt gives the agent four things.

| Include | Receipt recovery example |
| --- | --- |
| Goal | Help the cashier recover the sale's receipt after reconnecting. |
| Artifact or evidence | Current workflow docs, a disconnect capture, existing issues. |
| Constraints | Preserve completed sales and account for uncertain printer state. |
| Stopping point and proof | Return the first unresolved decision with evidence, then wait for an answer. |

```text
Use $pstack-planning:planning-mode to explore receipt recovery after a POS
connection drops. Read the current workflow docs and existing receipt issues,
and use the disconnect capture I supplied. Help me decide what the cashier
should see on reconnect. Preserve completed sales and identify what we can
actually know about printer state. Start with the first decision and its
evidence. Keep this session's drafts in chat.
```

Planning Mode chooses the [Explore a product](../../skills/planning-mode/playbooks/explore-a-product.md) playbook. It reads the existing material, identifies the decisions that affect the outcome, and asks the next useful question. You can answer in ordinary language. Include a reason or example when it changes the decision.

For example, you might choose to recover the original receipt when confirmation exists and show an explicit pending state while confirmation is uncertain. The agent must check what the current system can establish before treating that behavior as settled.

## Think across sessions

When several questions need time, [Wayfinder](../../skills/wayfinder/SKILL.md) maintains the destination, resolved decisions, open questions, and evidence in a map. The receipt effort might have separate questions about confirmation ownership, pending status, and reprinting permissions.

To keep that map in your tracker, ask for publication explicitly. If the repository has no tracker configuration, [set it up](../../skills/setup-planning-tracker/SKILL.md) when you decide to publish. Read an existing `docs/agents/planning-tracker.md` before choosing a tracker.

```text
Use $pstack-planning:planning-mode. Publish our receipt recovery map and its
current decision issues in the configured tracker. Include the decisions
and evidence from this conversation, the open printer-state question, and
the next useful investigation. Return the map URL so I can resume later.
```

On the next day, use the map URL as the starting artifact.

```text
Use $pstack-planning:planning-mode to resume the receipt recovery map at
<map URL>. Read its linked decisions and evidence. Work on the pending-state
question, check whether new evidence changes earlier decisions, and return
a proposed resolution in chat with the next open question.
```

The agent chooses procedures that answer the current question. [Shape Work](https://github.com/sash-codes0/pstack-codex/blob/main/skills/shape-work/SKILL.md) can help settle an open product choice. [Reframe](https://github.com/sash-codes0/pstack-codex/blob/main/skills/reframe/SKILL.md) can surface domain and expert vocabulary, including terms from neighboring fields, that changes how you frame the problem, and [Sharpen](https://github.com/sash-codes0/pstack-codex/blob/main/skills/sharpen/SKILL.md) can improve the inquiry and its evidence target with concrete methods and checks. An experiment can use [Prototype](https://github.com/sash-codes0/pstack-codex/blob/main/skills/engineering-mode/playbooks/prototype.md) in scratch space. Use [Maintain Glossary](../../skills/maintain-glossary/SKILL.md) when agreed terms such as “confirmed receipt” need a stable definition. These procedures serve the decision at hand.

## Hand off a settled scope

You can plan delivery for receipt recovery once its behavior, boundaries, and acceptance evidence are settled. Other questions, such as a future manager reprint workflow, can remain open in the map if they do not block this scope.

```text
Use $pstack-planning:planning-mode to plan delivery of the settled receipt
recovery scope in <map URL>. Include confirmed receipt recovery and the
pending display. Leave manager reprinting with its open decision issue.
Draft the product spec, execution plan, and implementation tickets in chat.
Show the behavior and verification for each slice, and stop after the handoff.
```

The [Plan delivery](../../skills/planning-mode/playbooks/plan-delivery.md) playbook carries those decisions into a product spec and asks [Plan Work](https://github.com/sash-codes0/pstack-codex/blob/main/skills/plan-work/SKILL.md) for a separate execution plan. [Architect](https://github.com/sash-codes0/pstack-codex/blob/main/skills/architect/SKILL.md) handles design choices about ownership and contracts, using [Arena](https://github.com/sash-codes0/pstack-codex/blob/main/skills/arena/SKILL.md) when comparison warrants it. [Sequence Implementation](https://github.com/sash-codes0/pstack-codex/blob/5b4a544d685392a62efcab000b861b6199bf7c3e/skills/sequence-implementation/SKILL.md) orders increments with observable behavior and proof.

For this example, one slice might recover a confirmed receipt on reconnect. Its proof interrupts the connection, reconnects after confirmation, and checks that the original receipt appears. Another slice might expose the pending state and verify its available actions while confirmation remains uncertain. The plan must account for what the printer can report.

When you want tracker records, explicitly request publication of the settled handoff. [To Spec](../../skills/to-spec/SKILL.md) publishes the product spec, and [To Tickets](../../skills/to-tickets/SKILL.md) publishes the implementation issues from the plan. The spec and execution plan link to each other, and each ticket links to both. Implementation can then start from a ticket with its accepted scope and checks.

## Continue from the artifact you have

| Starting point | Next page |
| --- | --- |
| You want to inspect each delivery artifact | [Plan one change](./plan-one-change.md) |
| You need to choose a planning or investigation route | [Choose the right route](./choose-the-right-route.md) |
| You already have a map, spec, plan, or implementation issue | [Resume from a tracker issue](./resume-from-a-tracker-issue.md) |
