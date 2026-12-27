---
name: to-spec
description: Draft or publish a settled product spec and link a separate pstack execution plan when one exists.
disable-model-invocation: true
---

# To Spec

Turn settled product decisions into one product spec. Draft it in the requested destination and publish only when authorized. If a material product question is still open, return it to the caller for **shape-work** or the relevant Wayfinder decision issue.

Read `docs/agents/planning-tracker.md` before publishing. It names the tracker and the checked relation modes. Inspect the available tracker tools before each write. Use established terms from `GLOSSARY.md` when it exists. If an accepted decision settles a new term, use [Maintain Glossary](../maintain-glossary/SKILL.md) to update the glossary before publishing.

## Product spec

Write the spec for people who need to understand what the product must do. Include only the sections that clarify this work. A product spec commonly covers:

- the problem and intended outcome;
- users and affected workflows;
- required behavior, constraints, and failure behavior;
- accepted decisions and their reasons;
- acceptance evidence; and
- out-of-scope work and open questions.

Do not put system architecture, program design, source paths, or slice order in the product spec. pstack-codex `plan-work` records those in the execution plan when the work needs a durable plan.

## Publish and link

1. Publish one product spec issue in the configured tracker. Update the existing issue when resuming work on that spec.
2. If a pstack execution plan already exists, add its URL to the product spec and add the product spec URL to the execution plan. Confirm that both links resolve before reporting success.
3. Return the spec URL and accepted decisions to the caller. An execution plan belongs to pstack-codex **plan-work**.
4. Keep the product spec and the execution plan as separate issues. Do not copy either issue into another tracker.

A draft can remain in chat for review or handoff. Use the configured tracker when the user authorizes publishing a durable shared record.
