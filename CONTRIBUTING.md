# Contributing

Thanks for helping. Bug reports, fixes and new tools are all welcome.

## Before you start

- **Questions and ideas:** use [Discussions](https://github.com/dilruwanm/docmost-community-mcp/discussions).
- **Bugs:** open an issue with the bug report form. Your Docmost version, MCP client, the tool name with its arguments, and the exact error text make it fixable.
- **Security problems:** follow [SECURITY.md](SECURITY.md), not a public issue.
- **Larger changes:** open an issue or discussion first, so we can agree on the shape before you write code.

## Development

Node.js 20+.

```bash
npm install
npm run build   # tsc, output in dist/
npm test        # node:test through tsx, no network
npm run dev     # run the server from source
```

`npm test` lists its test files explicitly in `package.json`; add a new test file there.

## How changes are made here

- **Tests first.** For a bug, add a test that fails, then fix it. For a feature, write the tests that describe it. Tests use `node:test` and stub the Docmost HTTP client, as in `src/tools.test.ts`.
- **Small, focused pull requests**, one logical change per commit, with `npm run build && npm test` passing.
- **Keep the existing shape:** pure helpers in `src/util.ts`, tools registered in `src/tools.ts` with zod schemas and `wrap()`, errors thrown as `DocmostError` with a message that tells the AI what to do next.
- **No new runtime dependencies** without discussing it first.
- **Behaviour changes** go in `CHANGELOG.md` under Unreleased, and in the README if users need to know.
- **Bigger features** start with a short spec (see `SPEC-table-fixes.md` for an example) and a task list under `tasks/`.

## Testing against a real Docmost

Unit tests can't prove a change works on a real server. For anything that writes pages, also run it against a throwaway space on a test Docmost instance (a local Docker install from the [Docmost docs](https://docmost.com/docs) is enough). Never test against a production workspace.
