---
name: myapp-test-command
description: how to run tests in myapp and which ones need Docker
metadata:
  type: project
  project: myapp
  author: codex
---

`pnpm test:unit` runs the unit tests in about 20 seconds with no setup. `pnpm test` also runs integration tests, which need Docker running and a `.env.test` copied from `.env.test.example`.

Last verified: 2026-02-03 by claude-code on laptop-01
