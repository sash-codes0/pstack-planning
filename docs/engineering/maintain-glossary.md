# Maintain Glossary

## What it does

`maintain-glossary` creates `GLOSSARY.md` when the first product or business term is agreed. It maintains the file as later discussions clarify or replace terms. It challenges ambiguous words against accepted decisions, code, and existing definitions before writing.

The glossary holds definitions and rejected synonyms. Product decisions stay in the tracker. pstack-codex owns architecture and program design. This adaptation leaves out upstream `domain-modeling`'s ADR-writing behavior.

## When to reach for it

Invoke [Maintain Glossary](../../skills/maintain-glossary/SKILL.md) when terminology is the main task. Planning Mode and pstack-codex `shape-work` call it when a term needs clarification or has been settled. `to-spec` uses existing glossary terms and updates a newly settled term before publication.

Setup does not create a glossary. The first agreed term does. Existing `GLOSSARY.md` files keep their structure.

Repositories using the old glossary names `CONTEXT.md` / `CONTEXT-MAP.md` can rerun `/setup-planning-tracker` to migrate them and update existing references. General project context documents keep their names.

## It's working if

- A settled term appears in `GLOSSARY.md` during the discussion.
- An unresolved term remains a question rather than a confident definition.
- The glossary stays short and does not become a second spec or decision log.

## Several domain languages

Start with one `GLOSSARY.md`. Use a root `GLOSSARY-MAP.md` when several bounded contexts need their own language, such as two valid meanings of the same word. Count domain contexts, not packages. Keep each definition short, bold references to other glossary terms, and explain their relationship in the sentence. Qualify generic nouns when their meanings collide inside one context.
