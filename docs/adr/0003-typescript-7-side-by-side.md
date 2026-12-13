---
status: accepted
---

# TypeScript 7 beside typescript-eslint

Renovate proposed `typescript@7`, but typescript-eslint still needs the TypeScript 6 programmatic API (TS 7.0 ships no API; 7.1 support is experimental). Installing only TS 7 makes `aube run lint` fail immediately.

## Decision

1. **`typescript`** resolves to [`@typescript/typescript6`](https://www.npmjs.com/package/@typescript/typescript6) so eslint, ts-jest, and other API consumers keep working.
2. **`@typescript/native`** resolves to `typescript@~7` so `tsc` / `aube run typecheck` / `aube run build` use the native TS 7 compiler.
3. Renovate must not replace the `typescript` alias with a plain `typescript@7` range; compiler majors are tracked on `@typescript/native` instead.

## Consequences

- `tsc --version` reports 7.x; `tsc6 --version` reports 6.x; `require('typescript').version` is 6.x.
- When typescript-eslint supports the TS 7.1 API, collapse back to a single `typescript` dependency.

## Related: merge gate name

The `require-ci-clean-build` ruleset requires a Check Run named `renovate-verify`. aube-lock publishes that on `renovate/**` pushes; `.github/workflows/ci-cd.yml` publishes the same name for other pull requests after CI is green so non-Renovate PRs can auto-merge.
