# RenameReceipt v1.0

[配布ZIPをダウンロード](./RenameReceipt-v1.0.zip)。GitHubの「Code → Download ZIP」ではなく、この配布ZIPを使ってください。


Free local SQLite table-rename compatibility preview. It shows how the installed SQLite engine rewrites schema references under all four combinations of foreign_keys and legacy_alter_table, and which representative SQL statements no longer prepare. Intended for migration review before touching the real database.

Python 3.11+ with a standard-library sqlite3 module supporting Connection.deserialize and native SQLite 3.37+. No third-party dependency, network, account or charge.

## Existing behavior and difference

SQLite's ALTER TABLE documentation explains that modern table renames forward references in views and trigger bodies, and that foreign-key parent-reference rewrites depend on SQLite version and legacy_alter_table/foreign_keys settings. A successful ALTER does not necessarily mean every dependent statement still works in a legacy mode. An unrelated pre-existing broken view may also prevent modern rename.

RenameReceipt takes one static database snapshot and makes four independent in-memory clones. Each clone uses its explicit setting pair, runs the real ALTER TABLE, compares native sqlite_schema and foreign_key_list results, and checks preparation of representative statements before and after. It separates a pre-existing preparation problem from a newly introduced one, and reports native ALTER errors and unchanged schema on observable failure. It does not create or execute a production migration.

## Quick start

Use a closed, standalone, rollback-journal-format SQLite database copy. Do not pass a live application database, copied WAL main file, or symlink to another database.

From the extracted RenameReceipt directory:

    python rename_receipt.py examples/work-orders.sqlite jobs jobs_new

Save a separate receipt:

    python rename_receipt.py examples/work-orders.sqlite jobs jobs_new --output review.json

Use py -3 if appropriate on Windows. The only user SQL inputs are old and new table identifiers (ASCII letter-led, 1–64 letters/digits/underscore; no sqlite_* names, no case-only change). The old name must exactly match an ordinary table in main. Existing output paths are refused. The preview never writes a migrated database.

## How to read the receipt

The receipt includes source SHA-256 and byte count, SQLite runtime version, and the four native simulations. Each mode explicitly records booleans legacy_alter_table and foreign_keys.

- alter_status and native alter_error: whether the real ALTER succeeded. A rename-error is an auditable result, not an application crash. schema_unchanged_on_error compares the observed schema rows before and after failure.
- schema_changes: paired before/after sqlite_schema values (type/name/table_name/SQL), including explicit rename pair and incidental internal autoindex changes where reported by the engine. DDL is native output, not text substitution.
- before/after_foreign_keys: PRAGMA foreign_key_list per ordinary table. A parent-table-exists flag checks ordinary main schema table names using SQLite-style ASCII identifier case comparison. FK rows are per column of a foreign key, not necessarily distinct constraints. This is not foreign_key_check or proof of valid parent key/row data.
- before/after_probes: EXPLAIN SELECT * for views, EXPLAIN INSERT DEFAULT VALUES / DELETE / UPDATE all writable columns for ordinary tables and trigger-equipped views. SQLite prepares the underlying statements and returns VM instructions rather than running their DML; the tool checks preparation status only, not opcode text. The renamed table is logically mapped to its earlier identity when comparing.
- probe_changes: new_prepare_error means the representative statement prepared on the original and raises a preparation error after the simulated rename. Baseline defects and changed error text are retained separately. A prepare success does not imply that a data-dependent operation, user-defined function, application query, constraint or trigger condition will succeed when actually executed.

A valid audit exits 0 even if one or all native modes refuse the rename; inspect each mode. Invalid inputs, unsupported scope or output-path refusal exit 2. Receipts contain DDL and object names; keep confidential schema and receipts local.

## Example

The synthetic work-orders.sqlite has a jobs table, self-reference, dependent line FK, index, directly/transitively dependent views and triggers on both jobs and line.
- legacy_alter_table OFF, foreign_keys OFF or ON: actual rename succeeds, FK parent names are updated, and zero new preparation errors.
- legacy ON, foreign_keys ON: the native FK references update, but four representative preparations fail (old trigger-body/view references).
- legacy ON, foreign_keys OFF: four new preparation errors and two FK rows pointing to absent parent names.

These results apply to the included database and installed native versions. The app supplies evidence, not an automatic recommendation to switch production settings.

## Safety and scope

One static ordinary SQLite 3 main database ≤32 MiB with rollback-format header, valid page-size/file-size relationship, no -wal/-shm/-journal sidecar or input symlink. Use a properly prepared closed snapshot; copying an active file is not made safe by this app. It reads bytes, checks the original SHA-256 again before delivering a receipt, and uses sqlite3.deserialize only on :memory: connections. It never connects SQLite to the source path, performs user DML, modifies the source, or writes a migrated file. It checks source sidecars again after review. The only executed application mutations are the explicit ALTER statements on independent memory clones.

trusted_schema is OFF, temp_store memory; defensive mode is enabled where the Python/native API offers it. The authorizer blocks attaching/detaching databases, writable_schema and selected file/extension functions. Virtual/shadow tables are refused. These restrictions are not a hostile-database security guarantee. Use only authorized known SQLite snapshots. No arbitrary query execution, attached databases, TEMP objects from other sessions, custom extension modules/collations, encrypted databases, journal recovery, column-rename, stored application SQL, full integrity/FK/data checks, production migration or GUI. Up to 512 schema objects, 64 KiB of DDL per object, 4 MiB total DDL and 128 writable columns per probed target. EXPLAIN's behavior is runtime-specific; the program uses only preparation result/error, never the undocumented opcode output as a correctness oracle.

## Verification

Python 3.12.16 / SQLite 3.55.0 and Python 3.13.5 / SQLite 3.46.1. The independent tests construct 128 known feature graphs of triggers, views, indexes and self/child FK relationships. Expected mode outcomes are derived from the documented propagation rules, not from parsing the app's DDL strings. Representative statements are additionally executed only on independently created disposable synthetic memory clones.

Each environment:
- 128 source snapshots unchanged, 512 actual ALTER modes, 1,536 schema change checks, 512 FK target checks, 10,240 before/after preparation checks.
- 512 newly failing representative preparations in legacy modes and 128 missing parent-reference rows in the legacy/foreign-keys-OFF combinations.
- 512 native queries confirming preserved synthetic row content after rename, 1,536 actual synthetic runtime operations, 448 additional checks after re-enabling foreign keys, 16 separate-process CLI cases.
- 61 additional guards (standalone snapshot/sidecar/WAL/name/unsupported-schema checks, native collision and pre-broken-schema cases, auth and output safety). Both native runtimes produced identical aggregate verification JSON.

    python tests/oracle.py
    python tests/guards.py

The examples were generated using tests/fixtures.py on SQLite 3.55.0. Move the existing examples directory aside before regenerating; the CLI will not overwrite the receipt. The raw SQLite file header and receipt runtime version may differ when generated on a different engine. The verification reports are in verification/. No user or production database was exercised.

## Primary references

- SQLite ALTER TABLE and rename compatibility matrix: https://www.sqlite.org/lang_altertable.html
- SQLite PRAGMA legacy_alter_table, foreign_keys, foreign_key_list, trusted_schema and table_list: https://www.sqlite.org/pragma.html
- SQLite EXPLAIN: https://www.sqlite.org/lang_explain.html

MIT license. All shipped data is synthetic.
