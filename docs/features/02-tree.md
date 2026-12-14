# The connections view

The tree of the connections view: folders, connections, databases, collections, views and GridFS buckets, with the
filter. The colors of single databases and collections ([D16](../08-decisions.md#d16--a-collections-color-is-kept-on-its-connection),
[proposal 0001](../proposals/0001-collection-colors.md)), what is excluded from searches
([D19](../08-decisions.md#d19--what-is-excluded-from-searches-stays-in-the-tree-and-answers-when-asked-for-by-name)) and
the desktop app's type-ahead, Copy, Cut and dragging have cards for now; the nodes, refreshing, disconnecting and the filter itself are
written when the area is next changed. The connection's own color is `connection.set-color`. The user's side is in
the README's [Features](../../README.md#features), under **Connections › Color**.

The tree is `MongoTreeProvider` in `src/tree.ts`, with one class per kind of node (`CollectionNode` for collections
and views, `BucketNode` for GridFS buckets). The colors of a connection's collections are kept in its entry of
`mongoster.connections` as `collectionColors`, keyed by `database.collection`, and those of its databases as
`databaseColors`, keyed by the database's name ([11-data.md](../11-data.md)).

### `tree.set-collection-color` — Set the color of a collection, a view or a bucket

Gives one collection its own color, which takes the place of its database's and of the connection's for what belongs
to that collection.

- **Kind**: Operation
- **Function**: `src/extension.ts › activate` (the `mongoster.setCollectionColor` handler), then `updateConnection`
- **Implemented in**: `src/shared/collectionColors.ts` (`ownColorOf`, `setCollectionColor`, `namespaceOf`,
  `bucketCollection`); `src/shared/colors.ts › colorChoices`; `src/extension.ts` (`askColor`,
  `changeCollectionColors`); `src/connections.ts › ConnectionManager.update`
- **Entry points**: `mongoster.setCollectionColor` (**Set Color…**), the context menu of a collection, a view or a
  GridFS bucket. Hidden from the Command Palette (`when: false`); with no argument it does nothing.
- **Offered when**: `viewItem =~ /^(collection|view|bucket)/`, read-only connections included.
- **Asks**: a quick pick **Color of <collection or bucket>**, placeholder **Shown on its tree icon, its tab and its
  documents' tabs, instead of the color of <connection>**, with the eleven presets of `connection.set-color` (each
  with the leaf in its color), **None**, **Connection's Color**, described with the connection's color (or **none**),
  and **Custom Color…** (`connection.custom-color`); the current choice is described **current** (**Connection's
  Color** when the collection has no color of its own). When the collection's database has a color of its own
  (`tree.set-database-color`, **None** included), the placeholder names the database and the choice is **Database's
  Color**, described with the database's color.
- **Writes**: `collectionColors` of the connection in `mongoster.connections`: the preset name, the custom `#rrggbb`
  or `none`, under
  `<database>.<collection>`, or under `<database>.<bucket>.files` for a bucket; **Connection's Color** or **Database's
  Color** removes the entry, and the last entry removes the field.
- **Danger**: None.
- **Read-only**: Allowed, because it writes nothing to the database.
- **Undo**: Cannot be undone from the undo history; choose the previous color again.
- **After**: the tree, the decorations and the open tabs of the connection change at once, as for
  `connection.set-color`.
- **Uses**: `tree.color-of-collection`.
- **Tested by**: `test/unit/collectionColors.test.ts › 'the choices of Set Color… on a collection' › "offers the
  presets, None, Connection's Color described with the connection's, and Custom Color…"`, `› 'marks the current
  choice: none, a preset, or a custom color'`, `› "offers Database's Color, described with the database's, when the
  database has a color of its own"`; `› 'the color of a collection' › 'sets a color, and removes it to follow the
  connection again'`, `› 'keys a collection by its namespace, and a bucket by its .files collection'`. The handler
  itself: *none*.

Acceptance:

- [ ] Dismissing the quick pick changes nothing.
- [ ] A bucket and its `<bucket>.files` collection share one color: setting either sets both.
- [ ] The collection's color shows on the surfaces of `tree.color-of-collection` without reopening anything.
- [ ] Mongoster's export carries the colors and its import brings them back (`connection.write-file`,
      `connection.read-file`); **Replace** from a file without them keeps the existing connection's.

### `tree.set-database-color` — Set the color of a database

Gives one database its own color, which takes the place of the connection's for the database and for its collections
without a color of their own.

- **Kind**: Operation
- **Function**: `src/extension.ts › activate` (the `mongoster.setDatabaseColor` handler), then `updateConnection`
- **Implemented in**: `src/shared/collectionColors.ts` (`ownColorOf`, `setCollectionColor`);
  `src/shared/colors.ts › colorChoices`; `src/extension.ts › askColor`; `src/connections.ts ›
  ConnectionManager.update`
- **Entry points**: `mongoster.setDatabaseColor` (**Set Color…**), the context menu of a database. Hidden from the
  Command Palette (`when: false`); with no argument it does nothing.
- **Offered when**: `viewItem =~ /^database/`, read-only connections included.
- **Asks**: a quick pick **Color of <database>**, placeholder **Shown on its tree icon and on its collections without
  a color of their own, instead of the color of <connection>**, with the choices of `tree.set-collection-color`:
  the eleven presets, **None**, **Connection's Color**, described with the connection's color (or **none**), and
  **Custom Color…**; the current choice is described **current**.
- **Writes**: `databaseColors` of the connection in `mongoster.connections`: the preset name, the custom `#rrggbb`
  or `none`, under the database's name; **Connection's Color** removes the entry, and the last entry removes the
  field. Dropping the database from Mongoster removes its entry (`tree.collection-color-follows`).
- **Danger**: None.
- **Read-only**: Allowed, because it writes nothing to the database.
- **Undo**: Cannot be undone from the undo history; choose the previous color again.
- **After**: the tree, the decorations and the open tabs of the connection change at once, as for
  `connection.set-color`.
- **Uses**: `tree.color-of-collection`.
- **Tested by**: `test/unit/collectionColors.test.ts › 'the color of a database' › 'tells the own color of a database
  from the one of a collection'`, `› 'reads only valid entries from a file'`; `› 'the tree' › "colors the icon of a
  database with its own color, and its collections' without one of their own"`. The handler itself: *none*.

Acceptance:

- [ ] Dismissing the quick pick changes nothing.
- [ ] The database's color shows on the surfaces of `tree.color-of-collection` without reopening anything; a
      collection with a color of its own keeps it.
- [ ] Mongoster's export carries the colors of databases and its import brings them back (`connection.write-file`,
      `connection.read-file`); **Replace** from a file without them keeps the existing connection's.

### `tree.color-of-collection` — Which color something of a database or a collection takes

The rule every surface of a database or a collection follows: the collection's own color, otherwise its database's
own, otherwise its connection's; an own **None** is no color.

- **Kind**: Derivation
- **Function**: `src/shared/collectionColors.ts › colorOf`
- **Implemented in**: `src/shared/collectionColors.ts › scopeColor` (`src/search.ts`, `src/watch.ts`,
  `src/advisor.ts`), `src/relations.ts`, `src/compare.ts › ComparePanel.sideColor`, `src/structurePanel.ts ›
  StructurePanel.sideColor`; `src/tree.ts › connectionIcon` (`DatabaseNode`, `CollectionNode`, `BucketNode`); `src/connectionColors.ts ›
  ConnectionDecorations` (`provideFileDecoration`, `collectionOf`, `signature`); `src/collectionPanel.ts ›
  CollectionPanel.color`; `src/gridfs.ts › GridFSPanel.color`; `src/docHistory.ts › DocumentHistoryPanel.color`;
  `src/connectionColors.ts › paintTab` (the tab's icon and, in the desktop app, `tabColor`)
- **Tested by**: `test/unit/collectionColors.test.ts › 'the color of a collection' › "takes the collection's own color,
  none for none, otherwise the connection's"`; `› 'the color of a database' › "takes the database's own color, none
  for none, otherwise the connection's"`, `› "gives way to a collection's own color, and wins over the connection's
  for the other collections"`, `› "gives a tab the color of what it was opened on: the connection, a database or a
  collection"`; `› 'the decorations of the editor tabs' › "colors the documents of a collection
  without a color of its own with its database's"`, `› "tells the decorations changed when a database's color
  changed"`; `› 'the tree' › "colors the icon of a collection, a view and a bucket
  with their own color, or the connection's"`; `› 'the decorations of the editor tabs' › "colors the documents and
  definitions of a collection with its color, the rest with the connection's"`, `› "tells the decorations changed
  when a collection's color changed"`.

Rules:

- Input: the connection (its `color`, `databaseColors` and `collectionColors`), the database and, for a collection,
  the collection. Output: a preset, a custom
  color, or none; where VS Code takes only theme colors a custom color shows as its nearest preset
  (`connection.nearest-preset`).
- The collection's entry wins: a color gives that color, `none` gives none even in a colored connection or database.
  Without one the database's entry applies in the same way: a color, or `none` for none even in a colored
  connection. Without either the connection's color applies, as before collections and databases had colors.
- For the database itself (no collection) only its own entry and the connection's color count.
- A bucket looks up its `<bucket>.files` collection.
- It applies to: the icon of the database's node in the tree, and the icon of the collection's, view's or bucket's
  node (the names keep the usual color);
  the icon of its collection tab, GridFS tab and document history tabs and the stripe at the top of their content; in
  the desktop app the line above those tabs; the names of the editor tabs of its documents (`mongoster://`) and
  definitions (`mongoster-def://`), whose tooltip stays the connection's name.
- A search, watch or index advisor tab takes the color of what it was opened on (`scopeColor`): the connection's
  on a connection, the database's on a database, the collection's on a collection. The diagram takes its database's.
  The compare tabs take for each side the color of its collection (**Compare With…**) or of its database (**Compare
  Structure With…**); the tab itself has the color both sides share, or the only one there is.
- It does not apply to the tabs of a whole connection (monitor, users) nor to the playground results, which keep the
  connection's color.

Acceptance:

- [ ] An open search, watch, index advisor, diagram or compare tab takes a new color of its database or collection
      at once (`connectionChanged`).
- [ ] The decorations are refreshed when a collection's or a database's color changes, and still not when a
      connection connects.

### `tree.collection-color-follows` — A collection's color follows a rename and goes with a drop

Keeps `collectionColors` and `databaseColors` in step with the collections Mongoster renames and drops, and the
databases it drops.

- **Kind**: Operation
- **Function**: `src/extension.ts › activate` (the `mongoster.renameCollection`, `mongoster.dropCollection`,
  `mongoster.dropDatabase` and `mongoster.dropGridFSBucket` handlers), through `changeCollectionColors`
- **Implemented in**: `src/shared/collectionColors.ts` (`renameCollectionColor`, `dropCollectionColors`)
- **Entry points**: renaming a collection, dropping a collection or a view, dropping a database, deleting a GridFS
  bucket, from the tree. A collection moved by `Cut` and `Paste` or renamed with its database keeps its color too
  (`transfer.move`, `manage.rename-database`).
- **Read-only**: Allowed, because it writes nothing to the database: the rename or drop it follows was refused
  before.
- **Writes**: `collectionColors` of the connection: the entry moves to the new name; the entries of the dropped
  collection, of the bucket's `.files` and `.chunks` collections, or of every collection of the dropped database are
  removed. Dropping a database also removes its entry of `databaseColors`. Nothing is written when there was no
  color to move or remove.
- **Danger**: None of its own; it runs after the rename or drop succeeded.
- **Undo**: Cannot be undone; neither can the drop.
- **Tested by**: `test/unit/collectionColors.test.ts › 'the color of a collection' › 'moves the color of a renamed
  collection, and leaves the map alone without one'`, `› 'forgets the colors of a dropped collection, bucket or
  database'`; `test/unit/moved.test.ts › 'the color and the exclusion of a moved collection'`. The handlers: *none*.

Acceptance:

- [ ] A renamed collection's reopened tab has its color.
- [ ] A collection renamed or dropped outside Mongoster (mongosh, a restore that drops) keeps its entry, which applies
      again to a collection of the same name; removing the connection removes all its entries.

### `tree.exclude` — Exclude from searches, or include again

Leaves connections, databases, collections, views or GridFS buckets out of searches, or puts them back, for what the
user doesn't use or doesn't want searched; several selected nodes at once.

- **Kind**: Operation
- **Function**: `src/extension.ts › activate` (`setExcluded`, the `mongoster.exclude` and `mongoster.include` handlers)
- **Implemented in**: `src/shared/exclusions.ts` (`exclusionKey`, `bucketExclusionKey`, `setExclusions`, `ownExclusion`);
  `src/tree.ts` (`markExcluded`, `ConnectionNode`); `src/connectionColors.ts › ConnectionDecorations.provideFileDecoration`;
  `src/connections.ts › ConnectionManager.update`; in the desktop app `src/standalone/shell/tree.ts` (`select`,
  `selectedWith`) and `src/standalone/vscode/tree.ts › nodeArguments`
- **Entry points**: `mongoster.exclude` (**Exclude From Searches**) and `mongoster.include` (**Include in Searches**), in
  the context menu of a connection, a database, a collection, a view or a GridFS bucket, group `4_organize`. Hidden
  from the Command Palette (`when: false`); with no argument they do nothing. With several nodes selected (Ctrl+click,
  Shift+click; VS Code's `canSelectMany`), they act on all the selected nodes when the one right-clicked is among them.
- **Offered when**: Exclude when `viewItem =~ /^(connection|database|collection|view|bucket)(?!.*\.excluded$)/`, Include
  when the context value ends in `.excluded`: the node has an entry of its own. The collections of an excluded database
  offer Exclude, not Include. Read-only connections included.
- **Writes**: in the connection's entry of `mongoster.connections`, `excluded: true` for a connection (removed by
  Include) and the keys of the others in `exclusions`: `database`, `database.collection`, `database.<bucket>.files` for a
  bucket; sorted, without repeats, and the field removed with its last key. One update per connection.
- **Danger**: None.
- **Read-only**: Allowed, because it writes nothing to the database.
- **Undo**: Cannot be undone from the undo history; Include in Searches puts it back.
- **After**: the tree refreshes: the node's icon and name in `disabledForeground`, `excluded` first in its description
  (`excluded with its database` on the collections of an excluded database), a line in its tooltip; the open global
  search tabs of the connection search without it from their next search.
- **Uses**: `tree.excluded`.
- **Tested by**: `test/unit/exclusions.test.ts › 'the rules of exclusion' › 'keys a database by its name, a collection
  by its namespace and a bucket by its .files collection'`, `› 'adds and removes entries, sorted and without repeats,
  and forgets an empty list'`; `› 'the tree' › 'dims an excluded collection, view or bucket and offers Include in
  Searches'`, `› 'dims the collections of an excluded database without offering to include them one by one'`, `› 'dims
  an excluded connection and says so'`, `› 'offers Exclude From Searches and Include in Searches, and keeps the other
  entries, on excluded nodes'`; `› 'the decorations' › 'dim the names of what is excluded, and leave the rest below a
  connection alone'`, `› 'tell the decorations changed when what is excluded changed'`. The handler and the selection
  of several nodes: *none*.

Acceptance:

- [ ] Excluding `shop.logs` and `archive` together from a selection of both writes `exclusions: ["archive",
      "shop.logs"]` on their connection.
- [ ] An excluded node keeps every other entry of its context menu.
- [ ] Mongoster's export carries `excluded` and `exclusions` and its import brings them back (`connection.write-file`,
      `connection.read-file`); Compass's format and a list leave them out and say so; **Replace** from a file without them
      keeps the existing connection's.

### `tree.excluded` — What searches leave out

The rule every search across connections, databases or collections follows: what is excluded is left out, unless it
is what was asked for by name.

- **Kind**: Derivation
- **Function**: `src/shared/exclusions.ts › isExcluded`, `› leaveOutExcluded`
- **Implemented in**: `src/tree.ts › MongoTreeProvider` (`matches`, `databases`, `collections`), `› ConnectionNode`;
  `src/search.ts › SearchPanel.collections`, `src/webview/search.ts › renderSummary`; `src/mcpTools.ts`
  (`list_connections`, `list_databases`, `list_collections`)
- **Tested by**: `test/unit/exclusions.test.ts › 'the rules of exclusion' › 'excludes a database with its collections,
  and a collection alone'`, `› 'leaves the excluded out of a search over a deployment or a database'`; `› "the tree's
  filter" › 'leaves out the excluded databases and collections'`, `› 'shows everything, dimmed, without a filter'`; `›
  'the lists of the MCP server' › 'leave out the excluded connections, databases and collections'`, `› 'still answer
  for what is asked for by name, and say when everything is excluded'`. The search tab: *none*.

Rules:

- Input: the connection (`excluded`, `exclusions`), a database, maybe a collection. A collection is excluded by its own
  entry or by its database's; a database by its own; the connection by `excluded`, which says nothing of what is in it.
- The tree shows everything, dimmed. Its filter never matches an excluded database or collection, and doesn't open
  (so doesn't connect) an excluded connection; opened by hand, it shows what matches.
- The global search over a deployment leaves out the excluded databases and collections; over a database, its excluded
  collections, even when the database itself is excluded; on a collection, reads it. The summary says how many were left
  out: `2 excluded`.
- `list_connections` leaves out the excluded connections (`The user excluded every connection saved in Mongoster from
  searches.` when none is left); `list_databases` and `list_collections` the databases and collections with an entry of
  their own. Every tool given a name answers as before.
- Not left out: backups, exports, scheduled tasks, the relationship diagram, the structure comparison, the monitor.

Acceptance:

- [ ] With `exclusions: ["archive", "shop.logs"]`, the filter `o` shows `shop` with `orders` and `test`, not `archive` nor
      `logs`.
- [ ] `Search Documents…` on the connection reads neither `archive` nor `shop.logs`; on `archive`, reads its collections;
      on `shop.logs`, reads it.

### `tree.exclusion-follows` — An exclusion follows a rename and goes with a drop

Keeps `exclusions` in step with the collections Mongoster renames and drops.

- **Kind**: Operation
- **Function**: `src/extension.ts › activate` (the `mongoster.renameCollection`, `mongoster.dropCollection`,
  `mongoster.dropDatabase` and `mongoster.dropGridFSBucket` handlers), through `changeCollectionColors`
- **Implemented in**: `src/shared/exclusions.ts` (`renameExclusion`, `dropExclusions`)
- **Entry points**: renaming a collection, dropping a collection or a view, dropping a database, deleting a GridFS
  bucket, from the tree. A collection moved by `Cut` and `Paste` or renamed with its database keeps its exclusion
  too (`transfer.move`, `manage.rename-database`).
- **Read-only**: Allowed, because it writes nothing to the database: the rename or drop it follows was refused
  before.
- **Writes**: `exclusions` of the connection, in the same update as `collectionColors`: the entry moves to the new name;
  the entries of the dropped collection, of the bucket's `.files` and `.chunks` collections, or of the database and all
  its collections are removed. Nothing is written when there was no entry.
- **Danger**: None of its own; it runs after the rename or drop succeeded.
- **Undo**: Cannot be undone; neither can the drop.
- **Tested by**: `test/unit/exclusions.test.ts › 'the rules of exclusion' › 'moves the entry of a renamed collection,
  and leaves the list alone without one'`, `› 'forgets the entries of a dropped collection, bucket or database'`;
  `test/unit/moved.test.ts › 'the color and the exclusion of a moved collection'`. The handlers: *none*.

Acceptance:

- [ ] A collection renamed or dropped outside Mongoster keeps its entry, which applies again to a collection of the same
      name; removing the connection removes all its entries.

### `tree.type-ahead` — Move to a node by typing its first letters

In the desktop app's tree, typing a letter moves to the next shown node whose name starts with it; VS Code's trees
have their own.

- **Kind**: Derivation
- **Function**: `src/shared/typeAhead.ts › typeAheadTarget`, `› typedText`
- **Implemented in**: `src/standalone/shell/tree.ts` (`typeAhead`, the tree's `keydown`)
- **Tested by**: `test/unit/exclusions.test.ts › "the type-ahead of the desktop app's tree" › 'moves to the next name
  starting with the letter, round to the first, ignoring case'`, `› 'goes to the next one when the same letter is typed
  again, and refines the name with other letters'`, `› 'starts a new name after a pause'`. The keys in the shell:
  *none*.

Rules:

- Input: the names of the nodes shown (open ones' children included), the focused one, the letters typed. Output: the
  node to move to and select, or none (nothing moves).
- A letter typed within `TYPE_AHEAD_RESET_MS` (1 second) of the previous one is added to them; after a pause it starts
  again.
- The same letter repeated (`o`, `oo`) moves to the next node starting with it after the focused one, round to the first.
  Different letters (`or`, `ord`) look from the focused node on, so it stays while it still matches. Case is ignored.
- Keys with Ctrl, Alt or Cmd, the space and keys longer than one character (arrows, `Enter`) are not typed.
- Examples, with `local`, `Orders`, `orders_2019`, `products`, `Shop`, `sessions`: from `local`, `o` → `Orders`; again `o`
  → `orders_2019`; again → `Orders`; from `Orders`, `orders_` → `orders_2019`; from `Shop`, `ss` → `sessions`.

### `tree.copy` — Copy connections, databases or collections

Takes the selected connections, databases, collections, views or GridFS buckets to the tree clipboard, to paste them elsewhere in the
tree ([README › Copy and Paste in the tree](../../README.md#features)).

- **Kind**: Operation
- **Function**: `src/paste.ts › TreeClipboard.copy`
- **Implemented in**: `src/extension.ts` (`mongoster.copyNode`, which takes the tree's selection when it gets no
  node); `src/shared/paste.ts › clipboardOf` (`tree.paste-plan`); in the desktop app `src/standalone/shell/tree.ts`
  (the `treeSelection` and `treeKey` messages) and `src/standalone/vscode/tree.ts` (`TreeView.selection`, the key
  binding found with `focusedView`)
- **Entry points**: `mongoster.copyNode` (**Copy**), in the context menu of a connection, a database, a
  collection, a view or a bucket (group `0_clipboard`); `Ctrl+C` (`Cmd+C` on macOS) with the focus in the connections view.
  Hidden from the Command Palette (`when: false`). With several nodes selected it takes all of them.
- **Offered when**: `viewItem =~ /^(connection|database|collection|view|bucket)/`, read-only connections included; the key
  when `focusedView == mongoster.connections`.
- **Writes**: the tree clipboard, in memory; the context key `mongoster.clipboard` (`connection`, `database` or
  `collection`); the names, one per line, on the system's clipboard.
- **Danger**: None.
- **Read-only**: Allowed, because it writes nothing to the database.
- **Undo**: Cannot be undone, and needs none: the next Copy replaces it.
- **After**: the status bar says for 5 seconds `Mongoster: <n> connection[s] copied: paste on a folder or a
  connection`, `<n> database[s] copied: paste on a connection` or `<n> collection[s] copied: paste on a database or a
  connection`.
- **Refuses**, with a warning and keeping what was copied before: no node (`Select a connection, a database or a
  collection to copy it.`); a folder among them (`Only connections, databases, collections, views and buckets can be
  copied.`); nodes of different kinds (`Copy only connections, only databases or only collections at a
  time.`); databases of several connections (`Copy the databases of one connection at a time.`); collections of
  several databases (`Copy the collections of one database at a time.`).
- **Uses**: `tree.paste-plan`.
- **Tested by**: `test/unit/paste.test.ts › 'what Copy takes from the tree' › 'takes connections, the databases of one
  connection, or the collections and views of one database'`, `› 'takes a bucket as its two collections, once, also
  when one of them is selected with it'`, `› 'refuses nothing, mixed kinds, other nodes, and databases or collections
  from different places'`; `test/integration/treeClipboard.test.ts` › 'Copy' (the three tests: the status bar, the system's clipboard, the
  context key, what is kept after a refusal). The command and the key: *none*.

Acceptance:

- [ ] `Ctrl+C` on the selected collections `orders` and `people` of `shop` puts `orders` and `people`, one per line,
  on the system's clipboard and says `Mongoster: 2 collections copied: paste on a database or a connection`.
- [ ] Before the first Copy the context menus have no `Paste`; after copying a collection, databases, collections,
  views and connections that are not read-only have it.
- [ ] Copying a database and a collection together warns `Copy only connections, only databases or only collections at
  a time.` and a later Paste pastes what was copied before.
- [ ] In the desktop app `Ctrl+C` in the tree copies the selected rows, as in VS Code.

### `tree.paste-plan` — What a paste does with each collection

The rules of Copy and Paste that touch nothing: what can be copied together, the name a copy takes, where each
collection goes and what happens to the ones that exist in the destination.

- **Kind**: Derivation
- **Function**: `src/shared/paste.ts › clipboardOf`, `› copyName`, `› planPaste`, `› pasteAction`
- **Implemented in**: `src/paste.ts` (the confirmation), `src/copy.ts › pasteCollections`
- **Tested by**: `test/unit/paste.test.ts › 'what Copy takes from the tree'` (its three tests), `› 'the name of a copy' ›
  'adds "copy" to a connection and "_copy" to a database or collection, then a number'`, `› 'where pasted collections
  go' › 'keeps the names in another database, noting what exists there'`, `› 'gives free _copy names in the same
  database'`, `› 'copies a bucket in the same database as another bucket, its two collections together'`, `› 'creates what is new, and treats what exists by the mode chosen'`, `› 'never appends to a view or
  from one: those stay, unless they are dropped'`.

Rules:

- The tree clipboard holds nodes of one kind: connections; databases of one connection; collections and views of one
  database. A node selected twice counts once. A GridFS bucket `photos` is its two collections, `photos.files` and
  `photos.chunks`, also when one of them is selected with it.
- The name of a copy: a connection `Production` → `Production copy`, then `Production copy 2`, `Production copy 3`; a
  database or a collection `orders` → `orders_copy`, then `orders_copy2`. The first one that is free.
- Pasted into another database, a collection keeps its name. Pasted into its own database, it gets a free `_copy`
  name, so nothing there is ever in the way. The two collections of a copied bucket stay a bucket: `photos` →
  `photos_copy.files` and `photos_copy.chunks`, a name being taken when either collection of that bucket exists.
- What exists in the destination under a pasted name is treated by the mode chosen once for all: **Skip** leaves it;
  **Drop and recreate** drops it, a view too; **Append** and **Replace matching** write the documents of a collection
  into an existing collection. A view has no documents of its own: with those two modes an existing view stays (`the
  view exists`), a collection stays when a view would take its name (`a collection has this name`), and a view stays
  when a collection would (`a view has this name`).
- What doesn't exist is created, whatever the mode.
- Examples: `orders`, `recent` (a view) and `people` pasted into another database where `orders` is a collection and
  `recent` a view → with Skip only `people` is created; with Append `orders` is appended to, `recent` stays, `people`
  is created; with Drop and recreate all three are made new. The same three pasted into their own database, which
  also has `orders_copy` → `orders_copy2`, `recent_copy`, `people_copy`.

### `tree.cut` — Cut connections, databases or collections

Takes the selected nodes to the tree clipboard as `tree.copy` does, to move them with the next Paste instead of
copying them ([README › Copy, Cut and Paste in the tree](../../README.md#features)).

- **Kind**: Operation
- **Function**: `src/paste.ts › TreeClipboard.copy` with `cut`
- **Implemented in**: `src/extension.ts` (`mongoster.cutNode`); `src/shared/paste.ts › clipboardOf`
- **Entry points**: `mongoster.cutNode` (**Cut**), first in the context menu (group `0_clipboard`); `Ctrl+X` (`Cmd+X`
  on macOS) with the focus in the connections view. Hidden from the Command Palette (`when: false`).
- **Offered when**: `viewItem =~ /^connection/`, or `viewItem =~ /^(database|collection|view|bucket)(?!.*readonly)/`.
- **Writes**: as `tree.copy`, and that the clipboard was cut. Nothing changes in the tree or in a database until Paste.
- **Danger**: None.
- **Read-only**: Refused for databases and collections of a read-only connection: `The connection <name> is
  read-only: nothing can be moved from it.` A read-only connection itself can be cut, to change its folder.
- **Undo**: Cannot be undone, and needs none: the next Copy or Cut replaces it.
- **After**: the status bar says `Mongoster: <n> <connection|database|collection>[s] cut: paste on …` for 5 seconds.
  What was cut is pasted once: after a Paste that moved it, the clipboard is empty and `Paste` is no longer offered. A
  Paste that was given up or cancelled keeps it.
- **Refuses**: what `tree.copy` refuses, with the same messages.
- **Uses**: `tree.copy`, `tree.paste-plan`, `transfer.move`, `tree.drag`.
- **Tested by**: `test/integration/treeClipboard.test.ts` › `'Paste of connections' › 'moves a cut connection to the folder, once'`; `›
  'Cut and Paste' › 'refuses to cut from a read-only connection, keeping the clipboard'`, `› 'moves collections and
  views to another database, says it cannot be undone, and tells what moved'`, `› 'keeps the clipboard when the move
  is given up, and leaves what is already there'`. The command and the key: *none*.

Acceptance:

- [ ] `Ctrl+X` on `orders` of `shop` says `Mongoster: 1 collection cut: paste on a database or a connection`, and
  `orders` stays in `shop` until it is pasted.
- [ ] After the Paste that moved it, a second `Ctrl+V` says `Nothing to paste: …`.
- [ ] `Ctrl+X` on a collection of a read-only connection shows the error and leaves the clipboard as it was.

### `tree.drag` — Drag nodes of the tree onto another

Dragging connections onto a folder moves them there; dragging databases, collections, views or buckets onto a
database or a connection copies them there ([README › Dragging in the tree](../../README.md#features)).

- **Kind**: Operation
- **Function**: `src/paste.ts › TreeClipboard.drop`
- **Implemented in**: `src/extension.ts` (the `dragAndDropController` of the tree view, type
  `application/vnd.code.tree.mongoster.connections`); `src/paste.ts › moveConnections`; in the desktop app
  `src/standalone/shell/tree.ts` (the rows' drag events, the `treeDrop` message), `src/standalone/vscode/tree.ts` (the
  controller called with what was dragged, then where) and `src/standalone/vscode/base.ts` (`DataTransfer`)
- **Entry points**: dragging a node of the connections view, alone or with the selection it is part of, onto another
  node or, for connections, onto the empty part of the tree.
- **Asks**: nothing for connections. For databases, collections, views and buckets, what `transfer.paste` asks.
- **Writes**: connections: `folder` in their entries of `mongoster.connections`: the folder dropped on, the folder of
  the connection (or of the database or collection) dropped on, none on the empty part of the tree. The others: what
  `transfer.paste` writes; the tree clipboard is not touched.
- **Danger**: None for connections; for the others the confirmation of `transfer.paste`.
- **Read-only**: as `transfer.paste`: refused when the connection dropped on is read-only. A read-only connection can
  be dragged to a folder.
- **Undo**: a connection is dragged back; the others as `transfer.paste`.
- **After**: connections: the tree shows them in the folder and the status bar says `Mongoster: <n> connection[s]
  moved to <folder>` or `… moved out of its folder` for 5 seconds; nothing when they were there already.
- **Refuses**: what `tree.copy` refuses, saying `Drag` for `Copy`: nodes of different kinds, a folder among them,
  databases of several connections, collections of several databases.
- **Uses**: `tree.copy`, `transfer.paste`, `connection.move-to-folder`.
- **Tested by**: `test/integration/treeClipboard.test.ts` › `'dragging' › 'moves connections to the folder dropped on, to that of a
  connection, and out of their folder'`, `› 'says nothing when the connection is already there'`, `› 'copies
  collections onto a database after the confirmation of Paste, without touching the clipboard'`, `› 'refuses nodes
  that do not go together, and a read-only connection'`. The controller of the tree view and the rows' drag events in
  the desktop app: *none*.

Acceptance:

- [ ] `Production` dragged onto the folder `Work` is in `Work`; dragged onto the empty part of the tree it is at the
  top level again.
- [ ] `orders` of `shop` dragged onto the database `crm` asks `Paste shop.orders from <connection> into <connection> ›
  crm?` and copies it on `Paste`; `orders` stays in `shop`.
- [ ] Two selected collections dragged by one of them are both copied.
- [ ] A row dragged onto itself, or onto another of the rows dragged with it, does nothing.
- [ ] In the desktop app the row dragged over is highlighted, and the drop does what it does in VS Code.
