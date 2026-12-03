# @statewalker/db-sqlite-do

## 0.1.5

### Patch Changes

- Release of the changes since the last published version:
  
  - files changed: dist/do-sqlite-db-DJggXVmp.d.mts, dist/do-sqlite-db-DJggXVmp.d.mts.map, dist/do-sqlite-db-nKIypUic.d.mts, dist/do-sqlite-db-nKIypUic.d.mts.map, dist/fake.d.mts, 4 more
- Updated dependencies
- Updated dependencies
  - @statewalker/db-api@0.1.8
  - @statewalker/db-sqlite@0.1.5

## 0.1.4

### Patch Changes

- Release of the changes since the last published version:
  
  - @statewalker/db-sqlite ^0.1.3 -> ^0.1.4

## 0.1.3

### Patch Changes

- a1a5c00: README: the real-DO conformance run skips the `runDbConformance` scenarios its HTTP/JSON harness cannot carry (call order, close during a call, BLOB and bigint round trips); they run on the fake.
- Updated dependencies [a1a5c00]
- Updated dependencies [a1a5c00]
- Updated dependencies [e70e7fd]
  - @statewalker/db-api@0.1.7
  - @statewalker/db-sqlite@0.1.3

## 0.1.2

### Patch Changes

- f6d3cb2: Integer-valued number parameters bind as INTEGER on node:sqlite (db-sqlite-node, and the fake DO storage), as on the browser driver; before, `5` was bound as REAL and stored as `5.0` in a TEXT column.
- 9e4d9ca: Add a `default` export condition next to `import`, so CommonJS consumers can `require()` the ESM build (Node 20.19+, 22.12+).
- 7f9f827: Every SQLite driver now handles input the same way. `query` rejects SQL with a second statement
  before running any of it (node ran only the first, the browser and the DO fake ran all of them),
  and `query` and `exec` reject empty SQL with `db-sqlite: the SQL is empty …`. Parameters are
  normalised: `true`/`false` bind as `1`/`0`, `undefined` as `NULL`, and a `Date` as its ISO 8601
  UTC text (an invalid Date rejects). An integer above 2^53 in a result comes back as an exact
  `bigint` on node and the DO fake too, as it already did in the browser; smaller ones stay numbers.
- bcc48c6: Stop publishing test files: `files` now excludes `src/**/*.test.ts` (and, in db-sqlite-index, `src/**/test-fixtures.ts`), and db-sqlite-index's Durable Object smoke scenarios moved out of `src/`. The published code is unchanged.
- Updated dependencies [9e4d9ca]
- Updated dependencies [1ca4b05]
- Updated dependencies [7f9f827]
- Updated dependencies [bcc48c6]
  - @statewalker/db-api@0.1.6
  - @statewalker/db-sqlite@0.1.2

## 0.1.1

### Patch Changes

- c82d3d7: `newFakeDoStorage()` stores an empty BLOB as a BLOB, as Durable Object storage does. On Node 22, node:sqlite binds a view whose buffer has no backing store (`new Uint8Array(new ArrayBuffer(0))`, which the fake made of every empty ArrayBuffer) as NULL, so an empty BLOB written through the fake read back as NULL: a format that tells "empty" from "absent" by NULL (webrun-files' sqlar marks a directory that way) saw an empty file as something else. The platform probe now checks this too (`emptyBlobIsBlob`), on the fake and in `test:do` on real DO SQLite.
- Updated dependencies
  - @statewalker/db-api@0.1.5

## 0.1.0

### Minor Changes

- 4bcd1a8: New package: `newDoSqliteDb(ctx.storage)`, a Db on Durable Object SQLite with `inTransaction` support, and `@statewalker/db-sqlite-do/fake`, a node:sqlite stand-in with the DO limits.

### Patch Changes

- Updated dependencies
- Updated dependencies [4f7f4c9]
  - @statewalker/db-api@0.1.4
  - @statewalker/db-sqlite@0.1.0
