# Plan one change

Start with the [Planning Mode tutorial](./README.md). This page shows what to check in a receipt recovery handoff. Keep drafts in chat until you request tracker publication.

## Settle the product scope

```text
Use $pstack-planning:planning-mode. Read the receipt recovery map at <map URL>.
Settle the confirmed-receipt and pending-display behavior using its linked
evidence. Keep manager reprinting in its open decision issue. Draft the
product scope and acceptance checks in chat.
```

The [Explore a product](../../skills/planning-mode/playbooks/explore-a-product.md) playbook resolves the questions that affect this scope. Review the resulting behavior and its evidence. A suitable acceptance check might say that reconnecting after confirmation shows the original receipt, while reconnecting before confirmation shows a pending state. Any claim about duplicate printing needs evidence about the printer contract.

Record agreed terminology with [Maintain Glossary](../../skills/maintain-glossary/SKILL.md) when it helps future readers interpret the scope.

## Design and sequence delivery

```text
Use $pstack-planning:planning-mode to plan delivery of the settled receipt
recovery scope above. Draft a separate execution plan that identifies who
owns confirmation, how reconnect retrieves its state, and what each slice
lets a cashier do. Include failure cases and how each slice is verified.
Stop after the plan.
```

The [Plan delivery](../../skills/planning-mode/playbooks/plan-delivery.md) playbook carries forward the accepted product decisions. Check that the plan assigns confirmation ownership, describes state retrieval and failures, and explains how each slice can be exercised. [Architect](https://github.com/sash-codes0/pstack-codex/blob/main/skills/architect/SKILL.md) helps with design decisions, and [Sequence Implementation](https://github.com/sash-codes0/pstack-codex/blob/5b4a544d685392a62efcab000b861b6199bf7c3e/skills/sequence-implementation/SKILL.md) helps order delivery.

## Prepare the implementation handoff

```text
Use $pstack-planning:planning-mode. Draft implementation tickets from the
receipt recovery spec and execution plan above. For each ticket, state the
behavior delivered, related work owned by another ticket, dependencies,
and acceptance checks. Stop with drafts in chat.
```

The confirmed receipt ticket should let an implementer identify what appears after reconnect, what evidence establishes confirmation, and how to exercise that behavior. If pending display belongs to another ticket, both tickets should make that boundary clear.

Request publication when the handoff is ready. [To Spec](../../skills/to-spec/SKILL.md) publishes the settled product spec, and [To Tickets](../../skills/to-tickets/SKILL.md) publishes implementation tickets from the execution plan. The spec and plan link to each other, and every ticket links directly to both. A fresh session can then [resume from those records](./resume-from-a-tracker-issue.md).
