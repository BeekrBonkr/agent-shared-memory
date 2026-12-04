---
name: global-prefer-pnpm
description: package manager choice for any JavaScript or TypeScript project
metadata:
  type: feedback
---

Use pnpm in every JS/TS project. Never run npm install or yarn, and don't add a package-lock.json or yarn.lock.

**Why:** the owner said so on 2026-01-12 after an agent committed a package-lock.json next to pnpm-lock.yaml.

**How to apply:** if a repo has no lockfile yet, ask before choosing. If it already has another lockfile, follow the repo and mention the mismatch. Related: [[myapp-test-command]]
