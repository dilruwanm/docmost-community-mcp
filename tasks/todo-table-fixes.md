# Task list: Table fixes and strict input, release 1.2.0

Plan: [plan-table-fixes.md](plan-table-fixes.md). Spec: [SPEC-table-fixes.md](../SPEC-table-fixes.md). Branch: `fix/tables`.
Gate for every task: `npm run build && npm test` pass before its commit. One commit per task.

## Phase 1: Foundations

### Task 1: strict-input, unknown argument names are reported

**Description:** In `registerTools()`, wrap `server.registerTool` once so each raw-shape `inputSchema` is registered as `z.object(shape).strict()`. Add `.strict()` to the `edit_page` `edits[]` item object. A wrong key such as `pageId` then produces an error that names it.

**Acceptance criteria:**
- [ ] `get_page {pageId: "aB3dE5fG7h"}` returns `isError` containing `Required at page_id` and `Unrecognized key(s) in object: 'pageId'`.
- [ ] `edit_page` with an unknown key inside an edit item is refused and names the key.
- [ ] The `tools/list` JSON for all 42 tools is identical before and after the change.

**Verification:**
- [ ] New tests in `src/tools.test.ts` (first run them against the unchanged code and confirm the unknown-key one fails)
- [ ] `npm run build && npm test`

**Dependencies:** None
**Files:** `src/tools.ts`, `src/tools.test.ts`
**Scope:** S

### Task 2: pm-tables, render tables in proseMirrorToMarkdown

**Description:** Extend `renderPm` in `src/util.ts` for `table`, `tableRow`, `tableHeader` and `tableCell`: one GFM line per row, a delimiter after the first row, `|` escaped as `\|`, and paragraphs inside a cell joined with `<br>`.

**Acceptance criteria:**
- [ ] The captured Status table JSON renders as `| Name | Owner | State |`, then the delimiter, then 2 body rows.
- [ ] A headerless table renders its first row as the header. An empty header row renders as blank cells.
- [ ] `get_page heading=Status` (tools test with a table fixture) returns the GFM table.

**Verification:**
- [ ] New tests in `src/util.test.ts` and `src/tools.test.ts`
- [ ] Existing `outline` and `sectionToMarkdown` tests still pass
- [ ] `npm run build && npm test`

**Dependencies:** None
**Files:** `src/util.ts`, `src/util.test.ts`, `src/tools.test.ts`
**Scope:** S

## Checkpoint A
- [ ] `npm run build && npm test` pass
- [ ] `tools/list` unchanged (Task 1 test)

## Phase 2: Header repair

### Task 3: md-header-fix, repair server Markdown in get_page

**Description:** Add `fixMarkdownTables(markdown)` to `src/util.ts`. Outside fenced code: when a line of all-blank cells is followed by a delimiter line, drop it, drop any all-blank rows straight after the delimiter, and put the delimiter after the first non-blank row. Leave all-blank tables and tables with a non-blank header untouched. Call it in `get_page` only for server Markdown (default format, no `outline` or `heading`), before `sliceContent`. Add a `shortcut:` comment about headerless tables.

**Acceptance criteria:**
- [ ] The two captured server outputs (clean page, and damaged page with a stored blank header) both become `| Name | Owner | State |` + delimiter + body rows.
- [ ] A correct table, a table in a code fence, and an all-blank table come back byte-for-byte unchanged. Two tables on one page are both fixed.
- [ ] `format=html`, `format=json` and `heading` responses are not passed through the fix (tools test, using the stubbed `respond`).

**Verification:**
- [ ] New tests in `src/util.test.ts` and `src/tools.test.ts`
- [ ] `npm run build && npm test`

**Dependencies:** Task 2 (shared test fixture)
**Files:** `src/util.ts`, `src/tools.ts`, `src/util.test.ts`, `src/tools.test.ts`
**Scope:** S

## Checkpoint B
- [ ] Build and tests pass
- [ ] Damaged-page fixture heals in the unit test

## Phase 3: Row edits

### Task 4: row helpers in util.ts

**Description:** Pure functions on a structured clone of the doc. `findRow(doc, row, heading?)` matches a body row's first-cell text (normalised, case-sensitive); header rows never match; errors list up to 10 candidates and name the table's section. `updateRow` takes `values` (header-keyed, case-insensitive via `norm`) or `cells`. `insertRow` takes `cells` and an optional `after_row`; without `after_row` it needs exactly one table in scope. `deleteRow`. New cells copy `attrs` from an existing body row, and each gets one paragraph built with `inlineNodes` and a fresh `randomId()`. `update_row` keeps each cell's attrs and paragraph id.

**Acceptance criteria:**
- [ ] update by header name, replace by `cells`, insert after a row, insert at the end, and delete each change only their target; everything else is deep-equal to the input.
- [ ] Each refusal throws `DocmostError`: no match, several matches, unknown or ambiguous column, wrong cell count, merged cells (`shortcut:` comment), newline in a value, `values` on a headerless table, `insert_row` with no `after_row` and several tables in scope.
- [ ] `heading` scope picks the right table when two tables share a first-cell value.

**Verification:**
- [ ] New tests in `src/util.test.ts`
- [ ] `npm run build && npm test`

**Dependencies:** Task 2 (rendering for error messages)
**Files:** `src/util.ts`, `src/util.test.ts`
**Scope:** M

### Task 5: wire the row modes into applyEdits and edit_page

**Description:** Add `update_row`, `insert_row` and `delete_row` to `PageEdit` and `applyEdits` (with `applied` entries `{mode, row}` / `{mode, after_row}`). Add `row`, `after_row`, `values` and `cells` to the `edit_page` zod item (strict). Add one sentence on row modes to the `edit_page` description. Change the `replace_section` table refusal so it points to the row modes.

**Acceptance criteria:**
- [ ] `edit_page` with `[update_row, insert_row]` sends one `/pages/update` containing both changes (tools test, stubbed `respond`).
- [ ] An edits list where the second edit fails writes nothing, and the error names `Edit #2 (update_row)`.
- [ ] `replace_section` with table Markdown names `update_row, insert_row or delete_row` in its error.

**Verification:**
- [ ] New tests in `src/tools.test.ts`; the existing section-mode tests pass unchanged
- [ ] `npm run build && npm test`

**Dependencies:** Tasks 1 and 4
**Files:** `src/util.ts`, `src/tools.ts`, `src/tools.test.ts`
**Scope:** S

## Checkpoint C
- [ ] Build and tests pass
- [ ] You review the branch diff before anything touches the live wiki

## Phase 4: Verify and ship

### Task 6: live smoke test on wiki.coresenti.ai

**Description:** Run the local `dist/index.js` over stdio from a scratchpad script, with the DOCMOST_* environment taken from the existing MCP config (never logged). Work only in space `mcp-table-test`. Steps 0 to 3 from the spec's testing strategy, plus a check of the `export_page` Markdown output.

**Acceptance criteria:**
- [ ] Step 0: damaged page `zCiHFVPVbe` heals after one read-then-write (the JSON has a single Name/Owner/State header row).
- [ ] Steps 1 to 3: 3 round trips leave the table JSON unchanged; `heading=Status` shows a GFM table; `update_row`, `insert_row` and `delete_row` each show correctly in the Docmost UI (you confirm in the browser), and the other sections are unchanged.
- [ ] Exports: if `export_page` Markdown shows the blank header and the fix is a one-line `fixMarkdownTables` call, apply it with a test; otherwise record it as a known issue in the CHANGELOG.
- [ ] `get_page {pageId}` against the live server returns the unrecognised-key error.

**Verification:**
- [ ] Before/after JSON for each step saved in the scratchpad and summarised to you

**Dependencies:** Checkpoint C
**Files:** none in the repo (maybe `src/tools.ts` + a test for the exports one-liner)
**Scope:** S

### Task 7: docs, version 1.2.0, local commit and tag

**Description:** `npm version 1.2.0 --no-git-tag-version`; update `USER_AGENT` (`src/client.ts:21`) and `PACKAGE_VERSION` (`src/index.ts:9`). CHANGELOG `[1.2.0]`: **Fixed** (duplicate header rows, flattened tables in section reads), **Added** (row modes), **Changed** (unknown argument names now rejected), plus the compare link `v1.1.0...v1.2.0`. README: row modes under `edit_page`, and a design note on the Docmost exporter workaround and the headerless-table limit. Commit locally and tag `v1.2.0`.

**Acceptance criteria:**
- [ ] The version reads 1.2.0 in `package.json`, `package-lock.json`, `USER_AGENT` and `PACKAGE_VERSION`.
- [ ] `npm pack --dry-run` lists only `dist`, README, CHANGELOG and LICENSE.
- [ ] The tag `v1.2.0` exists locally; nothing is pushed.

**Verification:**
- [ ] `npm run build && npm test && npm pack --dry-run`

**Dependencies:** Task 6
**Files:** `package.json`, `package-lock.json`, `src/client.ts`, `src/index.ts`, `CHANGELOG.md`, `README.md`
**Scope:** S

### Task 8 (ask first): upstream Docmost issue

**Description:** Draft an issue for the Docmost repository: the Markdown export ignores the `tableHeader` row and always emits a blank header, so a Markdown round trip demotes the header. Include the minimal repro from the spec. Post it only with your OK, under your account.

**Acceptance criteria:**
- [ ] Draft text shown to you; posted only if you approve.

**Dependencies:** None
**Scope:** XS

## Checkpoint: Complete
- [ ] All 10 spec success criteria met
- [ ] You push `fix/tables` and the tag, open or merge the PR, and run `npm publish`
