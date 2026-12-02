## Running the app

Ports, the login and the dev API key: `docs/agents/dev-environment.md`.

## UI SDK

Before using ui-sdk, follow the `ui-sdk` skill and read `web/node_modules/@ui-sdk/react/docs/llms.txt` (a new worktree has it after `./dev npm ci --prefix web`). To build a new component, also search `web/node_modules/@ui-sdk/react/docs/core.md` by heading, and read `rendering.md` next to it. Where the skill says to drop JSDoc and most comments, keep this repo's style: its JSDoc and why-comments stay.

## Working here

`factory.yaml` is this project's manifest: the factory release it pins, its pack, the run contract (the commands that check, serve and seed it) and the agents it supports. Read it rather than guessing a command.

When the project has a devcontainer, run toolchain commands (builds, tests, package managers) in it, through `factory dev <command>`, or `./dev <command>` where the project has that script, which runs `factory dev` at the pinned release. From a worktree it runs in the main checkout's container, in the worktree's folder.

Build a spec's next batch with the `build` skill. Finish with `open-pr`: it opens the PR from the before-PR checkpoint's results.

## Agent skills

- **Issue tracker**: see `docs/agents/issue-tracker.md`.
- **Triage labels**: see `docs/agents/triage-labels.md`.
- **Domain docs**: see `docs/agents/domain.md`.
