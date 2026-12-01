# LSG Component Library Tokens

Design tokens for the LSG component library, maintained in two sources that must stay in sync.

## Structure

```
tokens/
├── component-library/   Figma variable export (flat names, `com.figma.*` extensions)
└── dtcg/                DTCG format (hierarchical names, `$ref` aliases, resolver)
```

- `component-library/`: primitives, semantic colors (Light-Basic, ocean, sand), viewport dimensions, and specification tokens.
- `dtcg/`: primitive and semantic tokens, component tokens, typography, and `resources.resolver.json`.

## Status

- Both token folders are in place and replace the earlier standalone JSON files.
- No token mapping or sync tooling exists yet.

## Next Plan: Bidirectional Sync

1. Build a mapping index between the two sources (match by value and meaning).
2. Resolve aliases in both directions (Figma `aliasData` ↔ DTCG `$ref`).
3. Write transformers for component-library → DTCG and DTCG → component-library.
4. Add a sync script with a clear source-of-truth and conflict policy.
5. Validate both outputs in CI and block out-of-sync changes.

## Open Decisions

- Which source is the source of truth?
- Is sync triggered on change, on commit, or in CI?
- How are tokens that exist in only one source handled?
