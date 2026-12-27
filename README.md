# pstack-planning

`pstack-planning` is a planning add-on for pstack-codex. Planning Mode routes product discovery and delivery planning, with durable decision records and optional tracker publication.

The repository is a fork of [mattpocock/skills](https://github.com/mattpocock/skills). It retains upstream Git ancestry so you can compare later changes. The fork ships Planning Mode and six supporting skills.

Start with the [planning guide](./docs/guide/README.md) to plan a change, choose a workflow, or resume from a tracker issue.

## Shipped skills

- [`/planning-mode`](./skills/planning-mode/SKILL.md): explore a product or plan delivery from the current state.
- [`/setup-planning-tracker`](./skills/setup-planning-tracker/SKILL.md): configure Linear or GitHub Issues for one code repository.
- [`/maintain-glossary`](./skills/maintain-glossary/SKILL.md): settle domain terms and maintain `GLOSSARY.md` as they are agreed.
- [`/grill-with-docs`](./skills/grill-with-docs/SKILL.md): enter pstack-codex `shape-work` directly for a product interview.
- [`/wayfinder`](./skills/wayfinder/SKILL.md): organize a long, uncertain product effort as a map and decision issues.
- [`/to-spec`](./skills/to-spec/SKILL.md): publish a product spec.
- [`/to-tickets`](./skills/to-tickets/SKILL.md): publish implementation tickets from a pstack execution plan.

## Use it with pstack-codex

1. Install [pstack-codex](https://github.com/sash-codes0/pstack-codex) version 0.3.0 or later and this add-on.
2. If you want tracker-backed work, run `/setup-planning-tracker` in the code repository. Choose Linear when the client permits its GitHub integration and grants access. Otherwise choose GitHub Issues.
3. Invoke [Planning Mode](./skills/planning-mode/SKILL.md) with a goal or a link to your map, spec, or plan. Say what you want back and where to stop. It routes to [Explore a Product](./skills/planning-mode/playbooks/explore-a-product.md) or [Plan Delivery](./skills/planning-mode/playbooks/plan-delivery.md).
4. For delivery planning, Planning Mode uses pstack-codex `plan-work`. For authorized publication, it uses `to-spec` for the product spec and `to-tickets` for slice issues when requested. The spec and plan link both ways. Each ticket links directly to both.

The product spec explains what the product must do. The pstack execution plan records the applicable system architecture, program design, and vertical slices. Neither artifact replaces the other.

## Why this fork differs from upstream

This fork adapts the upstream discovery and publishing procedures to pstack-codex planning. Use the individual publishing commands when you only need one artifact.

`maintain-glossary` maintains the glossary as terms are settled. `shape-work` uses it when terminology needs clarification. Decisions and their reasons stay in the active discussion or issue.

`wayfinder` records decisions, evidence, and open questions across sessions. An agreed scope can move into a product spec and execution plan while the wider map remains open.

`to-spec` now publishes only the product spec. A separate pstack execution plan holds the technical design and vertical slices. Keeping them apart lets product decisions stay readable while the plan changes with code evidence.

`to-tickets` reads the execution plan and creates tickets for its actual slices. It keeps real blockers, but it does not add a compatibility path or a new approval step.

## Tracker choice

The tracker is a repository setting. It does not change automatically when an operation fails.

Linear is the planning and ticket home when client policy permits the Linear GitHub integration. GitHub remains the home for code, branches, pull requests, and CI. GitHub Issues is the fallback when the client requires planning to remain in GitHub or does not grant the Linear integration access.

Both trackers use the same artifact contract. A product spec issue and an execution plan issue link to each other by URL. Implementation tickets link directly to both. The selected tracker provides parent and blocking relations when it can. Clear issue-body links are the fallback.

## Install from a fork

For Claude Code, run:

```text
/plugin install pstack-planning --marketplace sash-codes0/pstack-planning
```

For Codex, add this repository as a marketplace, then install the plugin:

```bash
codex plugin marketplace add sash-codes0/pstack-planning
codex plugin add pstack-planning@pstack-planning
```

If you select Linear, [connect Linear's MCP server](https://linear.app/docs/mcp) before running `/setup-planning-tracker`:

```bash
codex mcp add linear --url https://mcp.linear.app/mcp
codex mcp login linear
```

GitHub Issues uses `gh` instead. The setup skill checks access to the selected tracker before it writes the repository configuration.

The root `plugin.json` is the portable Codex manifest. Codex discovers the seven folders directly under `skills/`. Claude Code uses `.claude-plugin/plugin.json` to install the same folders.

## Updating from upstream

1. Read the reviewed-through SHA, scope, and outstanding decisions in [UPSTREAM.md](./UPSTREAM.md), then run `git fetch upstream`.
2. List commits with `git log --reverse <reviewed-sha>..upstream/main`. Inspect relevant patches with `git show <sha>` before comparing final files. An endpoint diff alone can hide changes later reverted.
3. Compare local `skills/<name>/` with upstream `skills/engineering/<name>/`. The local `setup-planning-tracker` replaces upstream `setup-matt-pocock-skills`, and `maintain-glossary` adapts upstream `domain-modeling`. Record each commit's disposition as adopted, already covered, excluded, or deferred, with its reason. Group commits when they share a decision.
4. Apply accepted changes and verify the affected behavior. For shipped changes, bump the plugin versions and validate both plugin formats as required by `CLAUDE.md`. A review that changes only its documentation needs documentation checks, without a plugin release or runtime tests.
5. Advance the reviewed-through SHA only after every commit has a disposition within scope. Record the review date and outcome, even when nothing is adopted. Keep deferred items visible with their source revisions and revisit conditions.
6. Check links and the diff, then commit the review record with any adopted changes. Push only when authorized.

The fork has no inherited issue triage or release automation. Its updates are deliberate commits.

The upstream MIT [LICENSE](./LICENSE) remains in this fork.
