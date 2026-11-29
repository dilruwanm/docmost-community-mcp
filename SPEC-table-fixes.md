# Spec: Table fixes, release 1.2.0

Status: APPROVED 2026-11-29. Implemented on branch `fix/tables` (1.2.0); smoke test passed 2026-11-29.

## Decisions (confirmed)

1. **Existing damage:** heal on the next save. `fixMarkdownTables` also drops all-blank rows directly under the placeholder header.
2. **Exports:** check `export_page` / `export_space` during the smoke test, and fix them only if it is a one-line reuse of `fixMarkdownTables`. Otherwise record it as a known issue.
3. **Column matching in `values`:** case-insensitive, whitespace-normalised (the same `norm` as headings).
4. **Workspace:** fresh clone at `c:\dev\Docmost Community MCP\docmost-community-mcp-repo`, branch `fix/tables`.
5. **Added after investigation:** module `strict-input` (see below), for the `get_page` "Required at page_id" report.
Base: `dilruwanm/docmost-community-mcp` at `8c54152` (1.1.0). The local folder `c:\dev\Docmost Community MCP\docmost-community-mcp` is 1.0.1 and must not be used as the base.

## Objective

Let an agent read and change tables on a Docmost page without damaging them.

Three defects, all reproduced on 2026-11-29 on wiki.coresenti.ai, space `mcp-table-test`, page `zCiHFVPVbe`:

1. **Header rows multiply on read-then-write.** Stored table: a header row (`tableHeader` cells: Name, Owner, State), then body rows. `get_page` (default Markdown, produced by the Docmost server) returns a blank placeholder header and moves the real header into the body:
   ```
   |     |     |     |
   | --- | --- | --- |
   | Name | Owner | State |
   | Alpha | Ann | Open |
   ```
   When an agent writes this back with `update_page`, the server stores an empty header row, and Name/Owner/State becomes a normal row. Each further round trip adds another blank row. The HTML export of the same page is correct (`<th>` cells), so the defect is in Docmost's Markdown exporter, not in the stored data.
2. **Tables flatten in section reads.** `get_page heading=Status` renders through the MCP's own `proseMirrorToMarkdown` (`src/util.ts:273`), which has no table support. Result: `NameOwnerStateAlphaAnnClosedBetaBobDone`.
3. **No row-level edit.** `edit_page` has no table mode. `replace_text` works on one cell only, and fails as ambiguous when the value (for example `Open`) appears in several rows. `replace_section` refuses table Markdown. The only way left to change a row is `update_page` with the whole page, which triggers defect 1.

**Users.** LLM agents calling this MCP server, and the people whose pages they edit.

**Done means:** a table survives any number of read-then-write round trips unchanged, section reads show tables as tables, and an agent can update, insert or delete one row without sending the whole page.

## Assumptions (correct me now or I proceed with these)

1. The Docmost Markdown exporter bug is fixed **in this MCP** (a workaround on read), and also reported upstream to Docmost. We do not wait for an upstream fix.
2. Docmost tables created in the editor have a header row (first row of `tableHeader` cells). Headerless tables are rare.
3. Row edits work on the stored ProseMirror JSON, the same read, transform, write-once path as the existing `edit_page` (`client.editPage`). No new endpoint, no new dependency.
4. Cell values in row edits are short inline text: plain text plus the inline Markdown that `inlineNodes` already handles (bold, italic, code, links). There is no multi-paragraph or list content inside a cell.
5. Release is a minor bump, **1.1.0 to 1.2.0** (new edit modes, no breaking change).

## Capability map

| Module id | Responsibility | Depends on |
|---|---|---|
| `md-header-fix` | Repair the server's Markdown table headers in `get_page` output | none |
| `pm-tables` | Render `table` nodes in `proseMirrorToMarkdown` | none |
| `table-rows` | `edit_page` modes `update_row`, `insert_row`, `delete_row` | none (uses `pm-tables` for error messages and readback) |
| `strict-input` | Reject unknown argument names on every tool, so the error names the wrong key | none |

Build order: `strict-input` → `pm-tables` → `md-header-fix` → `table-rows`. `strict-input` goes first so the new `edit_page` params are strict from the start. Each module can ship on its own.

## Module requirements

### `md-header-fix`

A pure function `fixMarkdownTables(markdown: string): string` in `src/util.ts`. It is applied in `get_page` only when the content is server Markdown: `format` is markdown (the default), and neither `outline` nor `heading` is set. It runs before `sliceContent`, so paging offsets refer to the repaired text.

Rule: outside fenced code, when a line whose cells are all blank is directly followed by a delimiter line (`| --- | :--: | ...`) and then at least one table row, drop the blank line and put the delimiter after that next row. The first stored row becomes the Markdown header again.

```
|     |     |     |          | Name | Owner | State |
| --- | --- | --- |    →     | --- | --- | --- |
| Name | Owner | State |      | Alpha | Ann | Open |
| Alpha | Ann | Open |
```

- **Healing (decision 1):** any all-blank rows directly after the delimiter are dropped too, and the first non-blank row becomes the header. A damaged table (placeholder line, stored blank header row, demoted `Name | Owner | State`, body rows) therefore reads as a clean header table, and the next write stores it correctly. A table whose rows are all blank is left untouched.
- Tables that already have a non-blank header line are left untouched, byte for byte.
- After the fix, Markdown that is read and written back unchanged leaves the stored table unchanged.
- Known limit: a stored table with no header row gets one after a round trip, because GFM Markdown cannot express a headerless table. Record this as a `shortcut:` comment.

### `pm-tables`

Extend `renderPm` (`src/util.ts`) for `table`, `tableRow`, `tableHeader` and `tableCell`:

- One line per row: `| a | b | c |`. The delimiter `| --- | --- |` goes after the first row.
- Cell text uses the existing inline rendering. Several paragraphs inside a cell are joined with `<br>`. `|` inside a cell is escaped as `\|`.
- If the first row is not made of `tableHeader` cells, it is still rendered as the header row (the same GFM limit as above). An empty header row renders as blank cells, so damage stays visible.
- Effect: `get_page heading=…` and `outline` offsets for pages with tables. Offsets get closer to the server's Markdown, but the two renderers still differ in other ways (an existing limit, not fixed here).

### `table-rows`

Three new modes in `PageEdit.mode`, `applyEdits` and the `edit_page` zod schema (`src/tools.ts`):

| Mode | Params | Effect |
|---|---|---|
| `update_row` | `row`, and `values` or `cells` | Changes the cells named in `values` (`{"State": "Done"}`, keyed by header text), or replaces every cell with `cells` (array, length = column count) |
| `insert_row` | `cells`, optional `after_row` | Adds a body row after the row matched by `after_row`, or at the end of the table when it is omitted |
| `delete_row` | `row` | Removes the matched body row |

Shared optional param: `heading` limits the search to that section (same rules as the section modes).

Row matching:
- `row` / `after_row` is compared with the plain text of each body row's **first cell**, after trimming and collapsing whitespace, case-sensitive. Header rows never match.
- Exactly one match across the page (or the `heading` section) is required. Zero matches or several matches is an error that lists up to 10 candidate first-cell values, and it names the table by its section heading.
- `insert_row` without `after_row` needs exactly one table in scope. Otherwise it is an error that asks for `heading` or `after_row`.

Validation (any failure writes nothing, like the existing modes):
- `values` keys match header cells case-insensitively, ignoring extra whitespace (decision 3). An unknown key, or a key that matches two headers, is an error that lists the headers. `values` on a table with no header row is an error that says to use `cells`.
- A `cells` length different from the column count is an error that gives both numbers.
- A table containing any cell with `colspan` or `rowspan` > 1 is refused, with a `shortcut:` comment.
- A newline in a cell value is refused.
- Deleting the last body row is allowed. Deleting the header row is not possible, because header rows never match.

Built nodes: new cells are `tableCell` with `attrs` copied from the matching cell of an existing body row (fall back to `{colspan:1,rowspan:1}`). Each cell holds one paragraph built from `inlineNodes(value)`, with a fresh `randomId()`. `update_row` keeps each changed cell's `attrs` and paragraph `id`, and replaces only its inline content. Untouched rows, tables and blocks are left identical.

Result entry in `applied`: `{ mode, row }` (or `{ mode, after_row }`).

Tool text:
- The `edit_page` description gains one sentence on the row modes.
- The `replace_section` refusal for tables says: "Use update_row, insert_row or delete_row to change table rows."

### `strict-input`

**Report:** a client got `MCP error -32602: Input validation error: Invalid arguments for tool get_page: Required at page_id`.

**Root cause** (reproduced over stdio against 1.1.0, SDK 1.32.2): the call arrived with no `page_id` key. The exact message comes back for `{}`, `{pageId: …}`, `{id: …}` and nested `{args: {page_id: …}}`. The trailing "schema was not in your prompt" text is added by the Claude Code client: the agent called a deferred tool without loading its schema and guessed the argument names. `pageId` is the likely guess, because that is the Docmost API's own name.

**The server's share:** every tool advertises `additionalProperties: false`, but the SDK parses the raw zod shape non-strictly. Unknown keys are silently dropped, so the error never names the key that was actually sent, and `{page_id, foo}` is accepted.

**Fix:** in `registerTools()` (`src/tools.ts`), wrap `server.registerTool` once, so that a raw-shape `inputSchema` becomes `z.object(shape).strict()`. This covers all 42 tools in one place. `{pageId: "x"}` then returns `Required at page_id` plus `Unrecognized key(s) in object: 'pageId'`. The advertised JSON Schema is unchanged (verified in a probe).

**Rejected:** accepting aliases (`pageId`/`id` → `page_id`). With `z.preprocess`, the advertised schema collapses to `{"type":"object","properties":{}}`. Doing it in the handlers instead means touching 20 page tools.

**Compatibility:** callers that send extra keys today, such as `{page_id, foo}`, will start failing. The schema has always declared this invalid, so it is treated as a bug fix and noted under **Changed** in the CHANGELOG (see Open Question 1).

## Tech stack

TypeScript 5.9 (strict), Node >=20, ESM, `@modelcontextprotocol/sdk` ^1.30, `zod` ^3.25, `node:test` through `tsx`. No new dependencies.

## Commands

```
Install:  npm ci
Build:    npm run build          # tsc, output in dist/
Test:     npm test               # tsx --test src/util.test.ts src/client.test.ts src/tools.test.ts
Dev:      npm run dev
Pack:     npm pack --dry-run
```

## Project structure

```
src/util.ts         fixMarkdownTables, table rendering in renderPm, row helpers (findRow, updateRow, insertRow, deleteRow), applyEdits
src/tools.ts        get_page calls fixMarkdownTables; edit_page schema gains the row modes and params
src/util.test.ts    unit tests for all three modules
src/tools.test.ts   get_page applies the fix only to server Markdown
README.md           edit_page row modes; design note on the Docmost exporter workaround
CHANGELOG.md        [1.2.0] Fixed (header rows, flattened tables), Added (row modes)
```

## Code style

Match `src/util.ts`: small pure functions, `structuredClone` before mutation, `DocmostError` with a message that tells the agent what to do next. Section helpers are the model:

```ts
// One body row whose first cell matches; header rows never match.
export function findRow(doc: Json, row: string, heading?: string): RowRef {
  const hits = bodyRows(doc, heading).filter((r) => norm(cellText(r.cells[0])) === norm(row));
  if (hits.length !== 1) {
    throw new DocmostError(`Row "${row}" matches ${hits.length} rows. ...candidates...`);
  }
  return hits[0];
}
```

## Testing strategy

Unit (`node:test`, no network), in `src/util.test.ts`:
- `fixMarkdownTables`: the exact server output captured above becomes a proper header table. A table that is already correct is unchanged. A blank line inside fenced code is unchanged. Two tables on one page are both fixed. The damaged output (placeholder, blank row, demoted `Name | Owner | State`) heals to a clean header table. An all-blank table is unchanged.
- `pm-tables`: a header table renders as GFM. A `|` in a cell is escaped. Two paragraphs in a cell are joined with `<br>`. A headerless table promotes its first row.
- `table-rows`: update one cell by header name, leaving the other cells, rows and blocks deep-equal. Replace a whole row with `cells`. Insert after a row, and at the end. Delete a row. The `heading` scope selects between two tables that share a first-cell value. Each error case writes nothing: no match, several matches, unknown column, wrong cell count, merged cells, newline in a value, headerless table with `values`, `insert_row` with several tables in scope.

`strict-input`, in `src/tools.test.ts` with the existing `connect()` helper: `get_page {pageId: "aB3dE5fG7h"}` returns `isError` with both `Required at page_id` and `Unrecognized key(s) in object: 'pageId'` (fails today). The advertised `tools/list` schema is unchanged before and after the fix.

Client level, in `src/tools.test.ts`: with `client.request` stubbed, `get_page` default output is repaired, while `format=html`, `format=json` and `heading` are not passed through the fix.

Manual smoke test, required before release, on wiki.coresenti.ai space `mcp-table-test` (throwaway):
0. On the already-damaged page `zCiHFVPVbe`, read and write it back once: the table heals to one header row (Name/Owner/State) and its body rows.
1. Create a page with the Status table. Read it with `get_page` and write it back unchanged with `update_page`, three times. The JSON still has exactly one header row (Name/Owner/State) and 2 body rows.
2. Run `get_page heading=Status` and get a GFM table.
3. `update_row row=Alpha values={State: Done}`; `insert_row after_row=Alpha cells=[Gamma, Gil, Open]`; `delete_row row=Beta`. Check each in the Docmost UI. Other sections, and an inline comment in another section, are unchanged.

## Boundaries

- **Always:** run `npm run build && npm test` before committing; fail on ambiguity instead of guessing; keep `update_page` and the existing `edit_page` modes backward compatible.
- **Ask first:** adding a dependency (for example a Markdown table parser); changing write-side behavior of `update_page` or `create_page`; filing the upstream Docmost issue under your account; pushing a tag or running `npm publish`.
- **Never:** run the smoke test outside a throwaway space; auto-repair existing wiki pages without being asked; remove or skip a failing test.

## Release plan (1.2.0)

Change together: `package.json` and `package-lock.json` (`npm version 1.2.0 --no-git-tag-version`), `USER_AGENT` in `src/client.ts`, `PACKAGE_VERSION` in `src/index.ts`, CHANGELOG `[1.2.0]` plus the compare link, and README. I stop at a local commit and a `v1.2.0` tag; you push and run `npm publish`, as for 1.1.0.

## Success criteria

1. Reading a table page with `get_page` and writing the Markdown back with `update_page` unchanged, 3 times, leaves the stored table JSON with the same header row and body rows as before (smoke step 1).
2. `get_page` default output for a header table starts with `| Name | Owner | State |` followed by the delimiter line, with no blank header.
3. `get_page heading=…` renders tables as GFM tables, never as concatenated text.
4. `update_row` changes only the named cells. A JSON diff of the page shows no other change.
5. `insert_row` and `delete_row` change exactly one row.
6. Every error case in the testing strategy returns `isError` and writes nothing.
7. `npm run build` and `npm test` pass. `npm pack --dry-run` lists only `dist`, README, CHANGELOG and LICENSE.
8. The existing 1.1.0 tests pass, except any that relied on unknown keys being dropped (none known).
9. Any tool called with an unknown argument name gets an error that names that key.
10. The already-damaged test page heals after one read-then-write (smoke step 0).

## Open questions

None. Version decided: 1.2.0, with a **Changed** entry in the CHANGELOG for `strict-input` (confirmed 2026-11-29).
