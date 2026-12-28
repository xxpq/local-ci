---
"run-local-ci": patch
"dtu-github-actions": patch
---

Evaluate matrix expressions in job `name:` and `runs-on:` per matrix leg in the native Rust CLI, so a job such as `name: Rust CLI (${{ matrix.os }})` shows the evaluated OS in logs and `runs-on: ${{ matrix.os }}` classifies macOS legs as macOS instead of Linux.
