# Contributing

Read [CONTRIBUTING.md](https://github.com/watispro1/AegisDeno/blob/main/CONTRIBUTING.md) before opening a pull request. In short:

- Work on a branch and open a pull request into `main`; merges to `main` deploy to Fly.io automatically after merge.
- Every commit needs a `Signed-off-by:` line (`git commit -s`).
- User-facing changes need an entry in [CHANGELOG.md](https://github.com/watispro1/AegisDeno/blob/main/CHANGELOG.md) (bot) or [DASHBOARD_CHANGELOG.md](https://github.com/watispro1/AegisDeno/blob/main/DASHBOARD_CHANGELOG.md) (dashboard).
- The `check` CI job must pass: `npm ci`, `npm run typecheck` and `npm test` (unit tests, build, and a smoke test of every web route) on Node 22.

```bash
npm run typecheck
npm run test:unit
npm test
```

The website lives in `src/web/` (TypeScript template strings rendered by Express, no front-end framework). The command reference is generated from `src/commands/`, so a new command shows up on https://aegisdeno.fly.dev/commands automatically.

Also: [Code of Conduct](https://github.com/watispro1/AegisDeno/blob/main/CODE_OF_CONDUCT.md) · [Security policy](https://github.com/watispro1/AegisDeno/blob/main/SECURITY.md)
