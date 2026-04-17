# agent-ci-simple-spike

Minimal reproduction repo for testing `agent-ci` against workflows that rely on the default runner container runtime.

Neither workflow sets `jobs.<id>.container`.

## Workflows

- `.github/workflows/default-runtime.yml` — Linux probe on `ubuntu-latest`. Checks out the repo, prints runtime details, runs `actions/setup-node@v4` with Node 24, and verifies `node`/`corepack`.
- `.github/workflows/macos-xcode.yml` — macOS probe on `macos-latest`. Everything the Linux probe does, plus:
  - prints `xcode-select -p`, `xcodebuild -version`, `swift --version`, `clang --version`
  - lists available SDKs and installed Simulator runtimes/devices
  - compiles and runs a Swift snippet with `swiftc`
  - scaffolds a throwaway Swift Package and builds it with both `swift build` and `xcodebuild -destination 'platform=macOS'`

## Run

```bash
cd ../agent-ci-simple-spike
npx agent-ci run --workflow .github/workflows/default-runtime.yml
npx agent-ci run --workflow .github/workflows/macos-xcode.yml
```
