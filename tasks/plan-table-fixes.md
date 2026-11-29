# Implementation Plan: Table fixes and strict input, release 1.2.0

Spec: [SPEC-table-fixes.md](../SPEC-table-fixes.md) (approved 2026-11-29). Task details and checkboxes: [todo-table-fixes.md](todo-table-fixes.md). No external tracker is configured.

These files sit next to the 1.1.0 `plan.md` / `todo.md` instead of replacing them, because `todo.md` still has unticked boxes (1.1.0 has shipped, so they are probably just never ticked off). Whether to tidy those up is your call.

## Overview

Four independent modules on branch `fix/tables`, from base `8c54152` (1.1.0):

1. `strict-input`: every tool rejects unknown argument names, so `{pageId}` gets an error naming `pageId`.
2. `pm-tables`: the MCP's own Markdown renderer draws tables, so `get_page heading=…` stops flattening them.
3. `md-header-fix`: `get_page` repairs Docmost's broken Markdown table headers and heals already-damaged tables.
4. `table-rows`: `edit_page` gains `update_row`, `insert_row` and `delete_row`.

Then a live smoke test on wiki.coresenti.ai (`mcp-table-test` space only), docs, the version bump, and a local commit and tag.

## Architecture decisions

- **Strict input in one place.** Wrap `server.registerTool` inside `registerTools()` so a raw-shape `inputSchema` becomes `z.object(shape).strict()`, rather than editing 42 calls. The nested `edits[]` item object in `edit_page` also gets `.strict()`, because the wrapper only reaches the top level. Without it, a typo such as `value` instead of `values` would be dropped silently.
- **Header repair is a text transform on the server's Markdown** (`fixMarkdownTables`), not a second JSON fetch. That keeps one request per `get_page` and leaves the server's rendering of everything else untouched. The cost is that headerless tables gain a header on write-back (a spec-accepted limit).
- **Row edits act on ProseMirror JSON** through the existing `applyEdits` → `client.editPage` path (one read, edits in memory, one write, all or nothing). There is no new endpoint and no Markdown parser.
- **Pure helpers live in `src/util.ts`, next to the section helpers,** and reuse `norm`, `nodeText`, `inlineNodes`, `randomId` and `findSection` (for `heading` scoping).
- **The live smoke test runs the local build,** not `npx @latest`. A scratchpad stdio script (outside the repo) starts `dist/index.js` with the DOCMOST_* environment from the existing MCP config. It never prints the token.

## Dependency graph

```
strict-input ──────────────────────────────┐
pm-tables ──┬── md-header-fix ─────────────┼── live smoke ── docs + release
            └── table-rows (helpers → wiring)┘
```

`strict-input` goes first so the new `edit_page` params are strict from the start. `pm-tables` goes before the others because their tests and error messages read tables back through it. `md-header-fix` and `table-rows` do not depend on each other.

## Task list

### Phase 1: Foundations
- [ ] Task 1: `strict-input` (S)
- [ ] Task 2: `pm-tables` (S)

### Checkpoint A
- [ ] `npm run build && npm test` pass; `tools/list` schema unchanged

### Phase 2: Header repair
- [ ] Task 3: `md-header-fix` (S)

### Checkpoint B
- [ ] Build and tests pass; repaired Markdown from the captured damaged-page fixture is correct

### Phase 3: Row edits
- [ ] Task 4: row helpers in `util.ts` (M)
- [ ] Task 5: wire the row modes into `applyEdits` and `edit_page` (S)

### Checkpoint C
- [ ] Build and tests pass; human review of the diff before touching the live wiki

### Phase 4: Verify and ship
- [ ] Task 6: live smoke test on `mcp-table-test` (S)
- [ ] Task 7: docs, version 1.2.0, local commit and tag (S)
- [ ] Task 8 (ask first): file the upstream Docmost exporter issue

### Checkpoint: Complete
- [ ] All 10 spec success criteria met; you push the tag and run `npm publish`

## Parallelization

Every task edits `src/util.ts` or `src/tools.test.ts`, so parallel work would conflict on merge. Everything runs in sequence: the whole change is small.

## Risks and mitigations

| Risk | Impact | Mitigation |
|---|---|---|
| The strict wrapper breaks the SDK's schema handling | High: all tools | **Mostly retired (spike, 2026-11-29):** with every raw shape wrapped as `z.object(shape).strict()`, the `tools/list` for all 42 tools is byte-identical (24,514 chars) on SDK **1.30.0** (our lowest allowed version) and **1.32.2**. A full `z.object` is a supported `inputSchema` type (`getZodSchemaObject`), not an internal. Remaining guards: (1) a permanent test builds the tool list with and without strict and asserts it is identical, so an SDK upgrade that changes this fails CI; (2) don't patch the caller's server: give the toolset functions a thin object whose `registerTool` converts the schema and forwards to the real one, so `index.ts`'s server is never mutated; (3) only wrap when `inputSchema` is a plain shape, and pass through anything already a zod type |
| Callers that send extra keys today start failing | Med | **Changed** entry in CHANGELOG naming the error text; it's one commit, so users can pin `1.1.0` or we can revert it alone |
| `fixMarkdownTables` misfires on non-table pipes (code, inline text with `\|`) | Med | Only fires on blank-line + delimiter + row; skips fenced code; unit tests with code fences and correct tables byte-for-byte |
| Docmost's exporter emits a different shape than the captured one (alignment colons, cell padding) | Med | Delimiter regex accepts `:---:` and any padding; the smoke test reads a fresh page |
| Row JSON built by hand is rejected by the Docmost editor (missing attrs) | Med | Copy `attrs` from an existing body row; the smoke test opens the page in the UI after each mode |
| Healing drops a blank row someone wanted | Low | Only all-blank rows directly under the placeholder; accepted in decision 1 |
| Smoke script leaks the API token | High | The script reads the env and passes it to the child process only; it never logs the env; it lives in the scratchpad, not the repo |
| Old `tasks/todo.md` confuses `/build` | Low | This plan uses separate filenames; noted at the top |

## Open questions

None blocking. Task 8 (upstream issue) needs your OK, because it posts under your GitHub account.
