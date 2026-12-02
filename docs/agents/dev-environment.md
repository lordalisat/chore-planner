# Dev environment

What's specific to running Chores. The factory's `AGENTS.md` section and `factory.yaml` say how to check, serve and seed it.

## Checking

`./check` prints one `ok`/`FAIL` line per step, with only the failing step's errors. Run it alone, as a plain command; chained shell commands trip the worktree guard. So does any command whose text it can't verify, such as inline Python or a heredoc that mentions git: put a scripted or multi-line edit in a file under the job's tmp folder and run that.

## The running app

- `./serve` starts the API on port 5080 on a fresh throwaway database filled by `./seed` (Areas and a Chore in every state, dated from today) and Vite on 5173, and returns once both answer. It refuses while 5080/5173 are taken by another checkout; ask the user before stopping theirs. `./serve stop` stops it; the logs are in `data/serve/`.
- Open <http://localhost:5173> and log in with password `chores`. Port 5080 serves the last *built* front end, not your change.
- For a state the seed lacks, call the API with the header `X-Api-Key: dev-api-key`; request shapes are in `src/Chores.Api/openapi.json`.
- To run JavaScript in the page with agent-browser, write it to a file and the command `agent-browser eval --stdin < <file>` to a script, then run the script: the guard refuses a command line containing `eval`.
