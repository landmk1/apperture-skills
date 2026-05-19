# Apperture Xcode Runner

Agent skill for Xcode-driven Apperture workflows. It teaches coding agents to build, run, and report Apple app development status so Apperture can show the updated Simulator or launched Mac app.

## Install

Install globally for Codex:

```bash
npx skills add landmk1/apperture-skills --skill apperture-xcode-runner -g -a codex
```

Install from a local checkout while developing the skill:

```bash
npx skills add ./skills/apperture-xcode-runner -g -a codex
```

## Update

```bash
npx skills update apperture-xcode-runner -g
```

## What It Does

- Emits Apperture build/run status events.
- Builds Xcode projects after code changes.
- Launches iOS apps in Simulator.
- Launches macOS apps directly and reports the app path/PID.
- Leaves the app running so Apperture can mirror the result.
