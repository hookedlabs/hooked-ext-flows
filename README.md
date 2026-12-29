# Flows for hooked

A [hooked](https://github.com/hookedlabs/hooked) extension. Install it from the Store tab of the
Extensions page, or with Install from git and `https://github.com/hookedlabs/hooked-ext-flows`.

A flow is a graph of stages, each one a driven session, walked like a CI pipeline (the Flows page
draws it). The built-in "feature" template: pilot → build → review ‖ test & challenge → decide,
with the decider looping back to build. Templates live in `flow-templates.json`, runs in
`flow-runs.json`; a run keeps a snapshot of its flow. `lib/flows.js` is the engine's pure model,
ported by the desktop app's `desktop/src/flows.rs`.

- **Stages report, hooked moves on**: each stage says what it did; a stage that ends its turn
  without a report is nudged once, then marked stalled. Loops are capped, then the run waits for you.
- **One worktree per run**, and each stage keeps its session, context and cache across loops.
- Runs survive a restart of hooked, and switching the extension off only pauses them.
- Sessions can list and start flows with the `list_flows` and `start_flow` tools.

Contributing: see [AGENTS.md](AGENTS.md).

## Develop

```bash
npm ci && npm test                        # the tests (vitest)
HOOKED_CHECKOUT=../hooked npm run check   # loads the extension into a real hooked
```

## Versions

A release is a tag `vX.Y.Z` on `main`, with the same version in `extension.json`.
