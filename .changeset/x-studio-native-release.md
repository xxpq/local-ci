---
"run-local-ci": patch
"dtu-github-actions": patch
---

Add the x-studio native release workflow and tighten Rust CLI parity for x-studio:

- Publish `x-studio-local-ci-<platformId>-<version>.tgz` assets (`package/bin/local-ci` or `package/bin/local-ci.exe` on Windows, `package/build.json`, `package/package.json`) for linux-x64, linux-arm64, macos-x64, macos-arm64, win32-x64, and win32-arm64 to the `v<version>` GitHub Release on pushes to `main` and `workflow_dispatch`.
- Emit `job.start` / `job.finish` / `step.start` / `step.finish` NDJSON events from the Rust CLI in `--json` mode.
- Write the detached-worker marker from the Rust CLI and make `retry` tail the worker log until the next `run.paused` / `run.finish` sentinel.
