# agent-ci-simple-spike

Minimal reproduction repo for testing `agent-ci` against a workflow that relies on the default runner container runtime.

The workflow intentionally does **not** set `jobs.<id>.container`.

## Run

```bash
cd ../agent-ci-simple-spike
npx agent-ci run --workflow .github/workflows/default-runtime.yml
```

To collapse the matrix to a single job:

```bash
cd ../agent-ci-simple-spike
npx agent-ci run --workflow .github/workflows/default-runtime.yml --no-matrix
```

## What it does

- checks out the repo
- prints runtime details before `actions/setup-node`
- runs `actions/setup-node@v5` with Node 24
- verifies `node` and `corepack` after setup
