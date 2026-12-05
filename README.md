# ME-Frp-v5 CI Builder (Windows / macOS Runner Bridge)

This public repository contains **only** GitHub Actions workflow definitions to provide free Windows and macOS runners for CNB's primary release pipelines (`acmecloud/menet/mefrp-v5-android` and `acmecloud/menet/mefrp-v5-tauri-launcher`).

## Required Secret

Configure one Repository Secret in **Settings -> Secrets and variables -> Actions**:

- `CNB_READ_TOKEN`: CNB access token with `repo-code:r` permission for `acmecloud/menet/mefrp-v5-*`.

## Triggering

Normally dispatched automatically by CNB (`scripts/ci/github_bridge.py`). CNB polls the workflow run, downloads the Windows/macOS packages, and aggregates all 4 platforms (`android`, `linux`, `windows`, `darwin`) into CNB Releases and `mefrp-v5-resources.git` (Git LFS).
