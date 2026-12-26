---
name: wayfinder
description: Organize a long, uncertain product effort as a map issue and focused decision issues until it is ready for a product spec.
disable-model-invocation: true
---

# Wayfinder

Use wayfinder for an uncertain product effort that needs several sessions. It organizes decisions before implementation. Use pstack-codex **shape-work** when one conversation can settle the product questions.

Read `docs/agents/planning-tracker.md` for the selected tracker and checked relation modes. Load an existing map and its decision issues when resuming. Check authorization and available tracker tools before each write.

## Artifacts

Create one map issue and only the decision issues that are clear enough to state now. The map names the destination, records decisions already made, keeps questions that are not yet precise under `## Not yet specified`, and links to the product spec when the map is complete. A decision issue contains one question that changes the product direction, scope, or acceptance evidence.

Use the parent and blocking modes in `docs/agents/planning-tracker.md`. For `body`, link the decision issue from the map body and name its blockers in the issue body. Do not create implementation tickets in a wayfinder map.

## Process

1. Define the destination. Name the product decision or product spec that ends the map.
2. Inspect existing product material and repository context. Ask broad questions to find the decisions that block the destination.
3. Publish or update the map and its immediately actionable decision issues when authorized. Otherwise keep the proposed updates in the conversation. Leave future questions in the map until they can be stated precisely.
4. Work one decision issue at a time unless independent investigations make parallel work useful. Use pstack-codex **shape-work** with the issue and its evidence to settle the question. Record the decision, reason, evidence, and effects on other issues. Verify the material facts the decision depends on before marking it settled. If access prevents a check, keep the decision open or explicitly conditional and record the missing evidence. Close the issue after recording its resolution, then add a short summary and a link to that resolution under the map's `## Decisions so far` heading.
5. Update the map as decisions change what remains. Add newly clear decision issues and remove their corresponding entries from `## Not yet specified`. Close work that falls outside the destination with an explanation.
6. Before completing the map, review `## Not yet specified` against the destination. Resolve each material gap or explicitly rule it outside that scope. An empty decision queue alone does not establish completion. When no material product decisions remain, use **to-spec** to publish the settled spec and link it from the map when publication is authorized. Return the settled decisions and any spec link to the calling workflow.

The map does not require a fixed body template. Keep it short enough that a later session can find the destination, open decisions, resolved decisions, and the next useful question.

Research serves a decision. Record which decision depends on each investigation and wait for its findings before settling that decision. Use native or body blocking relations when research has its own issue; a separate research ticket is optional. Continue independent questions while a dependent fact is investigated. For an empirical decision, read pstack-codex's **Prototype** playbook and use its experiment and evidence procedure. Record the result and its limitations in the decision issue.
