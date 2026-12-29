# AGENTS.md for Flows

This repository is the `flows` extension of [hooked](https://github.com/hookedlabs/hooked). hooked installs it from git and loads it at runtime, with no rebuild and no restart. What it does for a user is in [README.md](README.md); this file is for whoever changes it.

<!-- common:start — the same block in every hookedlabs extension; change it everywhere at once -->
## Contributing

- **Never push to `main`.** Everything lands through a pull request.
- Write all code in English: identifiers, comments, commit messages.
- A PR body is a plain list of the user-visible changes, one line each. Leave out implementation
  details: the diff already shows them.

## Rules every extension follows

The contract (`extension.json`, `ctx`, `tools.cjs`, `settings.json`, `contributes`, declarative
views) is hooked's [docs/extensions.md](https://github.com/hookedlabs/hooked/blob/main/docs/extensions.md).
Read the part you touch before changing it.

- **Import only `node:` modules and the extension's own files.** hooked refuses any other import
  and installs no dependencies: a library is copied into the extension. `devDependencies` are for
  the tests only.
- **Server code reaches hooked through `ctx` only**, never by importing one of hooked's files.
- **The extension runs inside the hooked service**, with access to every session and to the disk.
  Keep background work cheap, and make `stop()` undo what `start()` did.
- **Loops that launch sessions or processes run only in the service** (`ctx.service`), never in a
  dev server next to it.
- **Never mutate `process.env`**: the sessions the service resumes would inherit it.
- Keep the extension's data in its own folder under `ctx.hookedDir`.
- A page is a declarative view (`desktop.view`). Native UI needs code in hooked's apps, which an
  extension cannot bring (see "Code that lives in hooked" below).
- **Settings keys never move** once released. `settings.json` declares them; hooked keeps their
  values on disk while the extension is off or uninstalled.
- **Tools are part of every session's prompt prefix.** A tool's name, description, schema and place
  (`after`), and the text of `instructions(settings)`, stay byte for byte the same: any change costs
  every session launched or resumed afterwards one re-cache. Change them only on purpose, and say so
  in the PR.

## Check and release

```bash
npm test                                  # the tests
HOOKED_CHECKOUT=../hooked npm run check   # loads the extension into a real hooked
```

`HOOKED_CHECKOUT` is a clone of hookedlabs/hooked with `npm ci` done; the check only uses temporary
folders. Where the tests drive hooked's own modules, `npm test` needs it too: the README's Develop
section gives the exact commands. CI runs both on every pull request, and every Monday against hooked's `main`: a red Monday
run means hooked changed under the extension.

A release is a tag `vX.Y.Z` on `main`, with the same `version` in `extension.json`. hooked installs
the newest tag that is not a pre-release (`v2.0.0-rc.1` is one).
<!-- common:end -->

## Code that lives in hooked

The Flows page is native code of hooked's desktop app (`desktop/src/flows.rs`, hidden when the
extension is off), which ports `lib/flows.js`, the engine's pure model. **A change of that model
needs the same change in `flows.rs`**, through a pull request on hookedlabs/hooked.

Everything else from the core comes through `ctx`: sessions (`launchSession`, `deliverReply`,
`interruptSession`, `agentBusy`…), worktrees (`createWorktree`, `attachWorktreeSession`,
`autoNameBranch`), groups (`renameGroup`) and tags.

## Rules and traps

- **hooked drives the transitions, not a session.** A 3 s tick reads the registry. A stage reports
  with `flow_report` (summary, plus `done`/`loop`/`escalate` for the decider) and is done once it
  has reported AND its turn has ended. No report at turn end: one nudge, then `stalled`. Loops are
  capped (`maxLoops`), then the run waits on the user.
- **One shared worktree per run**, one writer stage. Stage sessions join one group and are reused
  across loops (`deliverReply`, or a resume without `model`), so each keeps its context and cache.
- **Token choices are deliberate**: per-stage model/effort in the template (opus for pilot and
  decider, sonnet for the rest), dense reports (~300 words), loop messages only carry the reports
  re-run in that pass (`run.rerun`), and sibling stages start 10 s apart so the second one reads the
  prefix the first one cached. Keep them.
- **Ownership**: the service adopts every running run once the boot has resumed the driven sessions
  (lifecycle `afterResume`, or at once when the extension is switched on later), with a 3 min grace
  before calling a missing session lost, then one automatic resume. A bare `npm run live` only
  drives the runs it started (the engine starts lazily on an op).
- **Switching the extension off stops the engine**; runs keep their state and go on once it is back.
- `flow_report` needs the launch key hooked gives the sessions it drives.
- Data: templates in `flow-templates.json`, runs in `flow-runs.json`; a run keeps a snapshot of its
  flow.
