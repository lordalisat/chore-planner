## Running and checking

Run `dotnet`, `npm` and the app through `./dev`; check with `./check`; a `web/` change is seen in a browser at phone and desktop width. See `docs/agents/dev-environment.md`.

## Agent skills

### Issue tracker

Issues live as local markdown files under `.scratch/<feature>/`. See `docs/agents/issue-tracker.md`.

### Triage labels

Default vocabulary (`needs-triage`, `needs-info`, `ready-for-agent`, `ready-for-human`, `wontfix`), recorded as a `Status:` line in each issue file. See `docs/agents/triage-labels.md`.

### UI SDK

Before using ui-sdk, follow the `ui-sdk` skill and read `web/node_modules/@ui-sdk/react/docs/llms.txt` (a new worktree has it after `./dev npm ci --prefix web`). To build a new component, also search `web/node_modules/@ui-sdk/react/docs/core.md` by heading, and read `rendering.md` next to it. Where the skill says to drop JSDoc and most comments, keep this repo's style: its JSDoc and why-comments stay.

### Domain docs

Single-context: one `GLOSSARY.md` and `docs/adr/` at the repo root. See `docs/agents/domain.md`.

## Working here

`factory.yaml` is this project's manifest: the factory release it pins, its pack, the run contract (the commands that check, serve and seed it) and the agents it supports. Read it rather than guessing a command.

Build a spec's next batch with the `build` skill. Finish with `open-pr`: it opens the PR from the before-PR checkpoint's results.
