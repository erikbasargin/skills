# Domain Docs

How the engineering skills should consume this repo's domain documentation when exploring the codebase.

## Before exploring, read these

<!-- During setup, replace the bracketed text with exact repository-relative paths. For multiple contexts, point readers to the root glossary map and identify the scope of each ADR location. Remove this comment from the generated guide. -->

- Read [glossary path or glossary map path]. If using a map, follow its links to the glossaries relevant to the task.
- Read decisions relevant to the task in [ADR directory or directories and their scopes].

If a glossary or ADR directory does not yet exist, proceed silently. The `/domain-modeling` skill creates it when a term or decision is resolved.

## Use the glossary's vocabulary

When your output names a domain concept (in an issue title, a refactor proposal, a hypothesis, a test name), use the term as defined in `GLOSSARY.md`. Don't drift to synonyms the glossary explicitly avoids.

If the concept you need isn't in the glossary yet, that's a signal: either you're inventing language the project doesn't use (reconsider) or there's a real gap (note it for `/domain-modeling`).

## Flag ADR conflicts

If your output contradicts an existing ADR, surface it explicitly rather than silently overriding:

> _Contradicts ADR-0007 (event-sourced orders), but worth reopening because…_
