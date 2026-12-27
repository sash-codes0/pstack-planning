---
name: planning-mode
description: Route an explicitly requested planning session from a rough idea, decision map, spec, or plan to the requested planning outcome.
disable-model-invocation: true
---

# Planning Mode

Use when the user invokes Planning Mode. Own the planning outcome and its stopping point. A request may ask for a decision in chat, a durable discovery map, a product spec, an execution plan, or implementation tickets.

1. Restate the requested scope, outcome, and stopping point. Read any supplied map, spec, plan, or ticket and follow relevant links. Recover settled decisions, supporting evidence, and unresolved questions. Reopen a decision only when new evidence changes it or the user asks.
2. Route the requested scope using the table. Read that playbook in full. An existing artifact supplies context for the route, even when it belongs to a different stage.

| What the scope needs | Playbook |
| --- | --- |
| Settle product direction, scope, behavior, or acceptance | [Explore a Product](playbooks/explore-a-product.md) |
| Turn settled product behavior into a design, execution plan, or implementation tickets | [Plan Delivery](playbooks/plan-delivery.md) |
| Publish or draft a settled product spec | [Plan Delivery](playbooks/plan-delivery.md), starting from the settled spec |

3. Switch playbooks when the work requires it. If technical evidence reopens a material product decision, explore that question and return to the requested plan. Move a settled scope into delivery planning when the user requested it, even if other parts of the map stay open.
4. Report the outcome, unresolved decisions, and the next action. Respect the requested destination. Use only the configured tracker for authorized tracker writes. An implementation request retains its existing authorization and execution workflow. Engineering Mode starts only on explicit invocation and owns its own playbook.

Read the named sibling skills from this plugin and the named pstack-codex skills from that plugin as procedures. Calling a procedure does not invoke its parent mode. If a needed procedure is unavailable, identify the gap and carry out the remaining planning work.
