# Risks and debt

What is known to be weak in Mongoster and not fixed yet. *Source: arc42 §11.* A **risk** may go wrong; **debt** is
already wrong and costs on every change. Most rows were found while writing the cards, in the code, and are not
reproduced by a test yet: the card or the place in the code says where. RS29, RS36, RS39, RS40 and RS44 to
RS46 are what is left of the security analysis of 0.10.0. [07-roadmap.md](07-roadmap.md) says when each is dealt with; a row is removed in the commit
that fixes it, with a test that failed before.

*How likely* is a judgment: *often* (a normal use reaches it), *sometimes* (a less common setup), *rarely* (a damaged
file, a race).

## Losing data or writing where it must not

| | Kind | What | If it bites | How likely | What we do |
| --- | --- | --- | --- | --- | --- |
| RS1 | risk | When the undo history's `index.json` cannot be read, `load` treats it as empty and the pruning that follows deletes every `*.json.gz` ([11-data.md](11-data.md#versions)). | The whole undo history is gone, without a warning. | rarely (a damaged or older-format file) | M3: keep the files and the damaged index aside, warn |
| RS2 | risk | When `scheduledTasks/tasks.json` cannot be read, it counts as empty and the next change to a task writes only that task. | Every other scheduled task is lost, without a warning. | rarely | M3: refuse to write over a file that could not be read, warn |
| RS3 | risk | Each VS Code window keeps its own list of undo operations and rewrites `index.json` from it, without a lock (`undo.record`). | Operations of one window are dropped by another, and their files deleted at the next start: those writes can no longer be undone. | often, with several windows | M3: re-read the index under the lock of `src/fileLock.ts` before writing |
| RS8 | risk | A document, a view definition or validation rules opened in an editor tab keep the read-only state the connection had when they were opened (`ro=1` in the URI): after **Make Read-Only**, a save still writes (`document.edit-in-editor`, `manage.edit-view`, `manage.edit-validation`, `connection.read-only`). | A write through a connection the user made read-only, perhaps production. | sometimes | M3: check the connection at save time |
| RS9 | risk | JSON Lines export reads with `promoteValues` on, so a whole Double (42.0) is written as `$numberInt` and comes back as an Int32 (`transfer.export`); scheduled exports too. | Types change through an export and an import, against the product's promise. | often | M3 |
| RS10 | risk | `Duplicate` copies the relaxed row of the table: whole Doubles and safe Longs become Int32, and fields left out by the projection are not copied (`document.duplicate`). Inline edits keep only `Long` as an explicit type (`document.keep-numeric-types`). | A duplicated or edited document has other types, or fewer fields, than the user expects. | often | M3 |
| RS11 | risk | Some confirmations do not say that the write cannot be undone: `Delete`, `Update many` and `Delete many` with the undo history off; dropping or rebuilding an index; an operation over 20 MB known only after reading (`document.delete`, `document.update-many`, `document.delete-many`, `undo.record`, `index.edit`, `index.drop`, `index.drop-search`). | The user expects an undo that does not exist. | sometimes | M3 |
| RS13 | risk | When one operation's file is larger than `mongoster.history.maxSizeMB`, pruning deletes it and every older operation (`undo.limits`). | Older operations that fit are lost too. | rarely | M3 |
| RS4 | debt | A dropped collection's query history, saved queries for me, layout, expanded columns and formatting rules stay in `globalState`, and come back if a collection of the same name is created. A collection's color goes with a drop from Mongoster (`tree.collection-color-follows`), but stays after a drop done elsewhere, as these keys do. | Stale state; growth of `globalState`. | often | M5: M2's colors of collections did not take the other keys with them, because saved queries must not be lost |
| RS47 | risk | A restore reads `Cancel` only after a full batch of 1,000 documents or 8 MB, and one that stops on an error does not finish the collection it was on (`src/backup.ts`, `backup.restore`). | A cancelled restore of small collections says `Restored …` although some were not restored, or isn't cancelled at all; after a damaged file, documents added to a collection are not in the undo history nor in the message. | sometimes | M3: read the cancellation at each batch and between collections, finish the open collection on an error; a test for each |

## Secrets and privacy

| | Kind | What | If it bites | How likely | What we do |
| --- | --- | --- | --- | --- | --- |
| RS5 | risk | The desktop app without a keychain stores secrets in `secrets.json` as `plain:<value>`, without telling the user (T2, `connection.secrets`). | Connection strings with passwords in clear text in the user's profile. | sometimes (Linux without a keyring) | M3: warn, and ask before storing in clear text |
| RS6 | risk | `Without passwords` and the passphrase leave `proxyPassword`, `AWS_SESSION_TOKEN` and, in two formats, `tlsCertificateKeyFilePassword` in clear text in exported files (T1, `connection.export`). | A credential leaks through a file the user believed safe to share. | sometimes | M3 |
| RS7 | risk | The connection form receives the connection string and the Redis URL with their passwords (T3, `connection.form`). | A secret is in a webview's memory; the README says it never is. | often | M3: send them without the password, keep the saved one when the field is left empty |
| RS15 | risk | `list_connections`, `list_databases`, `list_collections` are not bounded by `MAX_OUTPUT` (`mcp.output-limits`). | A slow or huge answer to the AI. | rarely | M4 |
| RS16 | risk | Files read from outside (imports, connection files, backups) are read whole, without a size limit (T5). | A huge or crafted file makes Mongoster run out of memory. | rarely | M5 |
| RS17 | risk | Playgrounds run in any workspace, trusted or not (T6, Q8). | Code from someone else's repository runs with the user's connections when the user runs it. | rarely | M5, after Q8 |
| RS29 | risk | A connection file encrypted with a passphrase encrypts the secrets only: the connection string, the SSH host and the Redis host beside them can be changed by whoever has the file, without the passphrase (T1, T5, `connection.export`, `connection.import`). The import list says the hosts, a way to sign in that sends the password as it is and a key file on another machine, so the change can be seen, not refused. The key derivation is the one of the Compass format (PBKDF2, 100 000 rounds). | The user imports with the right passphrase, does not read the list, and the password goes to someone else's server. | rarely | M3, after a proposal (a file format changes): a new version of Mongoster's file whose encryption covers the hosts, with a slower key derivation |
| RS36 | risk | CSV export writes a cell that starts with `=`, `+`, `-` or `@` as it is (`csvValue` in `src/shared/csv.ts`, `transfer.export`; scheduled exports too), and the desktop app opens a `.csv` of GridFS with the system's program (`src/shared/openable.ts`, T16). | A value written by someone else is a formula in the user's spreadsheet. | sometimes | M5, after a question in [08-decisions.md](08-decisions.md): an option that prefixes such cells, since it changes what an import reads back |
| RS39 | risk | The local port of an SSH tunnel accepts any program of the machine (`src/transport.ts`). | On a machine with other users, another account reaches the deployment behind the SSH server. | rarely | M5, after a proposal: a proxy with a user and a password made for each tunnel needs the driver's `socks` module, a new dependency |
| RS40 | risk | Backups, exports and files saved from GridFS are created with the system's default permissions, not the 0600 of the undo history ([11-data.md](11-data.md)). | On a machine with other users, copies of the data can be read by them. | sometimes | M5, after a question: 0600 would also hide a backup from the account of a team that collects it |
| RS46 | risk | `find_documents`, `describe_collection` and `describe_relations` bound the number of documents they hold, not their size (`src/mcp/data.ts`, `mcp.output-limits`). Not checked against a server. `watch_changes` no longer waits for a stream that does not open, but the server goes on reading the oplog until it has. | A call that takes much memory. | rarely | M4, with RS15 |
| RS48 | risk | `watch_changes` does not check its `filter` for `$where`, `$function` and `$accumulator`, as the other tools do (`src/mcp/changes.ts`, `mcp.refuse-write-stages`). | An assistant runs JavaScript on the server through the change stream's `$match`, where the server allows it; the README says these operators are refused. | rarely | M3: the check of the context's `query` on the filter, with a test |

## Things the user sees wrong

| | Kind | What | If it bites | How likely | What we do |
| --- | --- | --- | --- | --- | --- |
| RS12 | debt | After an undo, open collection tabs are not refreshed; cancelling the undo's confirmation leaves the button on `Undoing…` (`undo.revert`). After a copy, a restore or a comparison's write, open tabs of the target are not refreshed (`transfer.copy-collection`, `backup.restore`, `compare.copy-document`). | The tab shows documents that are no longer so. | often | M3 |
| RS18 | debt | Removing a connection leaves its collection tabs, playground result and editor tabs open (`connection.remove`); the playground result tab does not take a new color at once (`connection.set-color`). | Tabs that fail on their next query. | sometimes | M5 |
| RS19 | debt | The comparison's writes have no `Undo` in their notification, although they are recorded (`compare.copy-document`, `compare.make-like`). | The undo exists but is hard to find. | sometimes | M5 |

## The code and its checks

| | Kind | What | If it bites | How likely | What we do |
| --- | --- | --- | --- | --- | --- |
| RS20 | debt | No tests for `src/history.ts`, `src/manage.ts`, `src/definitionFs.ts` and the host classes in general (`TreeClipboard` has them since 0.12.0, and they exercise the undo history through it); many cards say **Tested by**: *none*. | RS1 to RS13 went unnoticed; a change to the undo history is unchecked. | — | M3: a test with each fix; then by area in M5 |
| RS21 | debt | Mongoster's own file formats have no version field (Q3, R15.1). | The first change of format cannot tell old files from damaged ones (see RS1, RS2). | — | M3, with RS1 and RS2 |
| RS22 | debt | No linter: the import rules of R1.2 and R1.3 for modules no webview imports, and the size limits of R6.4, are checked by review only (Q4). | Layers leak; files keep growing. | — | M4 |
| RS23 | debt | `catalog.py` is not in the CI (Q6). | Cards drift from the code without anyone noticing. | — | M4 |
| RS44 | debt | What is shipped is behind: monaco-editor 0.57 brings a DOMPurify with known flaws into the desktop app (0.58 has the fix), the driver is one major version behind (Electron was too, until 0.11.1). Dependabot proposes the updates from now on; these are the ones waiting. | A known flaw stays in what is shipped. | — | M4: each update in its own commit, with `npm run test:integration` and a run of the app |
| RS45 | debt | [SECURITY.md](../SECURITY.md) has no private channel for reports (Q7). | A flaw found by someone else has nowhere to go but a public issue. | — | M4: answer Q7 |
