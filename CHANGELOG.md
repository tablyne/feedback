# Changelog

All notable changes to Tablyne, newest first. Every release is a beta. Downloads and checksums: [Releases](https://github.com/tablyne/feedback/releases) or <https://tablyne.com/download/>.

## 1.8.1 — 2027-01-02

Tablyne v1.8.1 (beta). A release of corrections: safer saves, and imports and exports that say exactly what happened.

### Sessions and transactions

- When a command gets no answer from the server, Tablyne says the result is uncertain, blocks a blind retry and reads the current state again before a new review. This now covers structure changes, users and maintenance.
- MySQL and SQL Server: the open transaction indicator follows the real state when a run is refused or the session drops.

### Import and export

- An import that stops halfway tells you how many rows stayed, in the databases that cannot undo it.
- ClickHouse and SQL Server: canceling an import can no longer save only the part already read.
- PostgreSQL: SQL exports, imports and table copies with explicit ids also advance the sequence, so the next insert does not collide.
- An export of several tables that fails halfway lists the files already replaced, and a failed XLSX no longer ruins the previous file.
- Import no longer drops values, columns or characters without telling you.

### Data grid

- Delete and insert in the same save now run in the right order (PostgreSQL, MySQL, SQLite).
- MySQL: FLOAT values are exact, and CALL shows every result set.
- SQL Server: fixes for sql_variant, spatial values with Z and M, and invalid Unicode.
- PostgreSQL: switching tabs no longer erases unsaved text of a view, routine or sequence.

### Files and connections

- SQL files are saved in one step and keep their encoding and line endings. Your AWS credentials file gets the same care.
- Saving connections in two windows at once no longer loses one of them.
- Local data that cannot be read is kept as a copy instead of being erased.
- SSH: clear time limits when the server or the key agent does not answer.

### MongoDB and Redis

- MongoDB: a URI without authSource signs in to its own database. Saved connections do not change.
- Redis: an ACL user without a password signs in as that user, not as default.

### MCP server

- AI agents receive the hint, detail and position of a database error, and turning a connection off stops its running calls.

## 1.8.0 — 2027-01-02

Tablyne v1.8.0 (beta). Bring your connections from other apps, edit many cells at once, and chart a whole table.

### Connections

- Import connections from TablePlus, Navicat and Beekeeper Studio, with SSH tunnel, TLS, color and folder when the source has them. Passwords are never read. Anything that cannot be read safely is skipped, and the list says why.
- PostgreSQL and MySQL: import an Amazon RDS or Aurora endpoint from your AWS profile. Host, port, user, database and verified TLS are filled in; the password is up to you.
- SSH: tokens such as %h in your ssh config work in HostName and IdentityFile, and the agent offers the key named in IdentityFile first.

### Data grid

- Fill selection: type a value and press Ctrl+Enter, or use the cell menu, to put it in every selected cell. The edits wait in review like any other. Not available in the MongoDB, Cosmos DB and Redis views.
- Hide empty columns and fit the columns to the width, in the columns menu.
- PostgreSQL: chart a grouping of the whole table, calculated by the database, straight from the grid.
- If a row changes while you are typing in it, the edit is canceled with a message instead of landing on another row or on top of someone else's change.
- If the connection drops during a save, Tablyne says the result is uncertain and locks a blind retry, so rows are not inserted twice (PostgreSQL, MySQL, SQL Server).
- ClickHouse: pages sorted by a repeated value no longer skip or repeat rows.

### Tabs

- Pin a tab: it stays first, and Ctrl+W, middle click and Close others leave it open.

### PostgreSQL and MySQL

- Refresh a materialized view from the sidebar menu, with or without CONCURRENTLY. In Redshift, the menu opens the command in the console.
- Maintenance runs only the command shown on screen, even right after you change an option.
- Run as: counts, groupings, exports and related rows are read as the simulated user too.
- Safe mode asks before EXPLAIN ANALYZE or ANALYZE of a statement that writes, in MariaDB, TiDB, Doris and ClickHouse.

### DynamoDB

- Importing DynamoDB JSON keeps string and number sets.
- A bulk delete stops when the backup taken before it cannot hold every item.
- Generated code for an index query includes the index name.
- Undo in the grid also restores the value on screen.

### Import

- ZIP codes, phone numbers and codes with leading zeros stay text.

## 1.7.5 — 2026-12-27

Tablyne v1.7.5 (beta). Much lighter on memory, above all on macOS.

### Memory

- Large query results reach the screen without a memory spike. On a Mac, a 100 MB result now peaks at about 450 MB in the interface instead of 2.3 GB, and shows up sooner.
- macOS: table tabs you are not looking at release the memory of their grid. With 12 table tabs on a large Retina window, the interface uses less than half of what it did.
- Tabs restored at startup load only when you open them.
- The limit on query results kept in memory now counts what each cell really takes.

## 1.7.4 — 2026-12-26

Tablyne v1.7.4 (beta). On macOS, Tablyne now opens like any other app.

### macOS

- Tablyne is now signed with an Apple Developer ID and notarized by Apple. A fresh install opens without a trip to Privacy & Security and without a Terminal command.
- The pg_dump, pg_restore and psql that come with the app are signed too.
- After this update, macOS may ask once whether Tablyne can use the passwords it already saved in your Keychain. Choose Always Allow.

## 1.7.3 — 2026-12-19

Tablyne v1.7.3 (beta). A Cancel you can count on, and fixes for ClickHouse and the command palette.

### Queries

- Cancel works in MySQL, SQL Server, MongoDB, PostgreSQL and value search even while the query is still waiting for a connection. A query you cancel is no longer sent to the server afterwards.
- In PostgreSQL, Cancel also stops EXPLAIN, cursor fetches and the reads behind the data grid.

### ClickHouse

- When the server refuses to enable editing on an existing table, the app stops offering the button.

### Command palette

- An open list now shows tables that finish loading after it opened, instead of staying empty.

### License

- A license bought before January 1, 2027 in any time zone, even at 23:59 on December 31, keeps receiving updates, as the site promises.

### Telemetry

- Error reports from the interface now include where in the app's own code the error happened (file, line and column). They still carry no data, queries or names.

## 1.7.2 — 2026-12-08

Tablyne v1.7.2 (beta). Fewer Keychain prompts on macOS, and a steadier data grid.

### Security

- macOS: the app reads each saved password from the Keychain once per session instead of on every query, so the system prompt shows up far less often. If you deny it, the app does not ask again on its own for 30 seconds. macOS can still ask again after an update.

### Data grid

- Clicking a cell focuses the grid right away. A key pressed just after the click no longer goes to the table list on the side.

### Connections

- Opening a table from a Tablyne link that does not name the database uses the tab that is already open instead of creating a second one.

### Telemetry

- When you lower the telemetry level, the app sends one last notice of that change, with no data, queries or names. The privacy policy describes it.

## 1.7.1 — 2026-12-05

Tablyne v1.7.1 (beta). A weekly feature summary in telemetry, and a safer SQL grid.

### Telemetry

- When telemetry is on, the app sends a weekly summary of which features you reached, such as a dump, a restore, a schema diff, a data compare, MCP or the AI. It carries no data, queries or names. The privacy policy describes it.
- Turning telemetry off in Settings deletes the summary that was waiting to be sent.

### Data grid

- In MySQL and SQLite, if a tab switches to another table while edits are pending, the edits are discarded with a notice instead of being applied to the new table.

## 1.7.0 — 2026-12-03

Tablyne v1.7.0 (beta). A cleaner SQL editor and a model picker for the AI.

### SQL editor

- Tabs show the connection badge and the database icon only when the open tabs use different connections or databases. With one connection, a tab is just its title.
- The transaction mode moved to the status bar as "Auto-commit ▾", next to the connection name. Manual mode opens a transaction from there; Commit and Rollback close it.
- The toolbar keeps Run, Format, Explain and "Ask AI" (Ctrl+I), with fewer separators.

### AI

- The AI panel has a model picker. For Claude, Haiku 5.5 is marked Recommended and Opus 5.5 Most capable; each option says how fast and how costly it is. The choice is saved and used for the next requests.
- The picker lists only the models your key can use, and has shortcuts to switch provider and manage keys.
- Presets updated for Anthropic, OpenAI and Google.
- Models that think before answering (such as Claude Haiku 5.5) get room for a full answer. A cut-off answer and an error from the provider now show a clear message.

## 1.6.2 — 2026-11-30

Tablyne v1.6.2 (beta). Licenses that stay Pro offline, with warnings.

### License

- A license can stay offline for up to 30 days. The app warns 7 days before that and when it happens, and a connection renews it in the background.
- If a gift license with an end date expires and you also bought Pro with the same email, the app switches to the purchased license on its own.
- License checks are more reliable: if a renewed license gets lost on the way, the next check delivers it again.

## 1.6.1 — 2026-11-30

Tablyne v1.6.1 (beta). Column functions in every grid, and a calmer header.

### Grid

- Clicking a column header only sorts it. It no longer selects and highlights the whole column. To select a column, use Ctrl+click (Cmd+click on a Mac) or Ctrl+Space.
- The Σ button next to search opens column functions in every table grid and query result: SUM, AVG, MIN, MAX, COUNT rows, COUNT non-null and DISTINCT. The result always says what it covers.
- Sums and averages of decimal values are exact, even with more digits than a float can hold. The full value is in the tooltip and goes to the clipboard.
- Results follow your staged edits, and rows marked for deletion stay out. MIN and MAX work on text and dates, nested DynamoDB attributes are read like the cell shows them, and a DISTINCT that hits its limit says so.
- In DynamoDB, the whole-table total asks before it scans, shows the read capacity it used and stops when you close it or switch tabs.
- An exact row count shows how long it has been counting, with a Stop waiting button next to it.

### License

- When a license is extended, the new date reaches the app on its next online check, without pasting the key again.

### Linux

- The .deb and the .rpm now depend on ca-certificates, so adding the Tablyne repository never breaks apt-get update on minimal systems.

## 1.6.0 — 2026-11-29

Tablyne v1.6.0 (beta). A free mode after the trial.

### License

- When the 14-day trial ends without a license, Tablyne no longer locks. It keeps working in a free mode, one tab at a time: all supported databases, unlimited connections, the grid with staged edits and safe mode, the console, Structure and DDL, the ERD on screen and copy to the clipboard. The free mode can be used for any purpose, including commercial work.
- Pro adds unlimited tabs, export to file, import, dumps, restores and backups, schema diff and data compare, copying data between connections, ERD export, the AI assistant and the MCP bridge for agents. Each of these shows a Pro badge in the free mode and explains what it needs instead of failing.
- Tabs you already had open stay open, with their drafts and staged edits. Only one works at a time; close it and the next one takes its place.
- The free mode starts the moment the trial ends, without restarting the app.
- In the free mode you can still delete DynamoDB backups and turn off point-in-time recovery, so nothing keeps costing you.

### Linux

- The .deb and the .rpm add the signed Tablyne repository when installed, so new versions arrive with apt upgrade or dnf upgrade.

## 1.5.3 — 2026-11-28

Tablyne v1.5.3 (beta). Ready for the Microsoft Store.

### Windows

- Tablyne now ships as a Microsoft Store package too. The Store signs it, so Windows installs it without the SmartScreen or Smart App Control prompts.
- When installed from the Store, Tablyne leaves updates to the Store. Settings and About say so, and the built-in updater stays out of the way.
- The Store version opens tablyne:// license links from the purchase email, opens .sqlite, .sqlite3 and .db3 files, and keeps the MCP bridge path stable across updates.
- The Store version shows the Tablyne icon sharp on the taskbar and in the Start menu, at every size and without a colored plate behind it.

### Interface

- Database icons are back to the look they had before 1.5.2.

## 1.5.2 — 2026-11-26

Tablyne v1.5.2 (beta). A cleaner object tree and sidebar, the same in every database.

### Object tree

- The vertical guide lines are gone. Indentation shows the hierarchy.
- Counts and actions sit at the right edge of each row. The ⋯ menu takes their place on hover, keyboard focus or selection, so no row keeps empty space for it. Right-click and Shift+F10 still open the menu.

### Sidebar

- Database icons are drawn cleaner and at the same size, with a new PostgreSQL elephant.
- The database picker and the filter have a thin, subtle border that gets stronger on hover. The active connection shows the selection tone and a thin accent line.

### Structure tab

- Columns, Foreign keys, Indexes and the other views use the same tabs as the rest of the app: no box around the active one, and one style for counts. In narrow windows, inactive tabs show only the icon and the count, with the name in the tooltip.

### Console

- "Loading draft…" no longer flashes when you open the console.

## 1.5.1 — 2026-11-25

Tablyne v1.5.1 (beta). Safe mode no longer gets in the way, and an open transaction is always visible in the console.

### Safe mode

- New connections start with No confirmation, in every database and environment. Existing connections keep the level they have.
- The confirmation dialog has "Don't confirm again on this connection". Tick it to save No confirmation and run. To undo it, open Edit connection › Safe mode.
- Changing only the safe mode no longer reconnects. Your tabs keep their database, schema and open transactions.
- Typing the connection name in production is asked only when the connection's level asks for confirmation. Trino and Redshift follow the same level.
- The database's own confirmations still apply at every level: the system keyspace in CQL, Replace on import and grid DELETE in production.

### Console

- An open transaction always shows in the status bar under the editor, with how long it has been open, Commit and Rollback. It stays readable in narrow windows and split panes.
- The cursor position moves to the More menu when the status bar is too narrow, so the transaction state keeps its place.

## 1.5.0 — 2026-11-25

Tablyne v1.5.0 (beta). A lighter, more consistent interface across every database, menus that follow your operating system, and Linux packages you can install and update with apt or dnf.

### Look and feel

- A lighter design. Lines and outlines are 1 px, and the focus ring is a thin line in the brand color.
- One type scale for the whole app. Titles are the only bold text. Controls, menus and the object tree use the same size everywhere.
- Grids look the same in every database. Data, Structure, Indexes and the other grids share the same header, row height and checkbox.
- Key columns carry the same marker in every grid: PK for the primary key, SK for the DynamoDB sort key, and CK for Cassandra clustering columns. Copy with headers gives the plain column name.

### Console

- Run and the other actions sit above the editor, with Run on the left. Below the editor, a thin status bar shows the transaction and the run details.
- Drag the divider between the editor and the result to resize them.

### Tables and the object tree

- Data and Structure are tabs at the top of the table tab. The footer fits in one line, and the grid options are in one menu.
- The column editor in Structure uses the same grid as Data.
- Each object in the tree takes one line, with a ⋯ menu for its actions. Pinning is in that menu. Every database shows the same menu, in the same order.
- The Ask AI panel is compact and looks the same in all seven places where it opens.
- Activity is the same view in every database that has it.

### Connections

- When Test fails, the connection form shows the reason in the same box for every database. PostgreSQL and Redshift add Diagnose. Long error messages scroll inside the box.

### Menus

- On macOS, Tablyne uses the native menu bar. On Linux, the window has the system title bar. Windows is unchanged.

### Linux

- New: an apt and dnf repository at tablyne.com/repo, signed with GPG. The download page has the commands to add it. They check the key fingerprint before trusting it. After that, apt upgrade and dnf upgrade bring new versions.
- The .rpm is signed with the same key. The .deb and .rpm now declare the system libraries they need, so apt and dnf install them.
- The packages include AppStream data and a valid desktop entry, so software centers list Tablyne with its name, icon and description.

### Privacy

- Telemetry is now on by default, except in the EU, EEA, UK and Switzerland. It sends usage counters, errors and crashes with a pseudonymous ID. It never sends queries, data or credentials. Turn it off in Settings › Security and privacy.

### Fixes

- The JSON preview on hover stays anchored to its cell.
- Status labels in the object tree are no longer in capital letters.
- The trial counter counts calendar days to the end date.

## 1.4.0 — 2026-11-23

Tablyne v1.4.0 — a new console, the same table tab and object tree in every database, and clearer connection errors.

### Console

- The console has one strip right under the editor, the same in every database that has a console. Run, Cancel, Format, AI and the other controls sit there, and nothing covers your code.
- A new Queries menu holds Save, Open file, Saved and Recent in one searchable list. Run has a ▾ with Run all.
- PostgreSQL now uses the same console as the other SQL databases, so every improvement reaches all of them. Pinned results now work in all SQL consoles too.

### Tables

- The table tab looks and works the same in every database. Data and Structure are two views you switch at the bottom of the tab.
- The object tree has one icon for each kind of object and the same section names in every database. Row actions are easier to hit, and nothing was removed.
- In MySQL and MariaDB, the many actions of a database moved from its row to a ⋯ menu.

### Look

- Fewer outlines. Buttons, panels and bars rest without a frame and show hover and pressed states by tone. Outlines stay on form fields and wherever they are needed to read the limit.
- The selected tab or view has a clear 2 px underline.

### DynamoDB

- Switching a table to provisioned mode sends the read and write capacity of the table and of each index.
- AWS errors arrive in plain words, with the original text under "Technical details", also in the PartiQL console.
- Bulk delete, edit and script runs now stay open when something fails and show how many items were already written. The grid reloads when anything was saved.
- Table groups show their count, and long names are shortened in the middle.

### Connections

- When a PostgreSQL connection fails, Tablyne says why: no response, name not found, refused, TLS problem, wrong credentials or dropped. The message has Diagnose, Try again and Edit connection.
- Passwords and tokens are masked in error messages, logs and diagnostics.

### Fixes

- The entity list in the Builder no longer squeezes the entity name when keys are long.

## 1.3.4 — 2026-11-21

Tablyne v1.3.4 — calmer production signals, PartiQL like the SQL consoles, and a connection rail you can reorder.

### Production connections

- A quiet "production" pill next to the connection name, and a slim notice only where you can write — consoles, editable grids, import, item editor, restore and structure editors: "Production · <connection> — changes ask for confirmation". No more red lines or tinted editors.
- Read-only production connections say so; with safe mode off, the notice says changes may apply without confirmation.

### DynamoDB PartiQL

- In a table, PartiQL is a compact filter bar with Run (⌘↵) and "Open in console", like the SQL filter of other databases.
- The PartiQL console looks and works like the SQL consoles: status line, Output panel, results and errors in their own tabs. Writes show their target and outcome in Output.
- DynamoDB writes, and the previews and reads that prepare them (such as a copy's source table), now use one snapshot of your AWS credentials for both the account check and the requests. If it expires mid-operation, the write stops instead of renewing credentials. Browsing and read-only queries keep using your profile's credentials as before.

### Connections

- Drag the connection icons on the left to reorder them (or Alt+↑/↓). The same order is used by the hub, the connection switcher and Ctrl/⌘+1–9.

### App

- The toolbar above every database tree fits on one line: filter, Refresh, + (now a menu when there is more than one thing to create), Activity and "More actions" with each database's tools grouped by name.
- Help › Check for updates… (also in the command palette) checks right away instead of only at launch.
- On macOS, scrollbars no longer cover buttons and fields at the right edge of panels (for example, Settings › Appearance).

### Privacy

- The v1.3.3 notes called usage statistics anonymous. They are pseudonymous: a random install id that changes every month, never linked to your license or email, and only sent if you opt in.

## 1.3.3 — 2026-11-19

Tablyne v1.3.3 — DynamoDB local and cloud endpoints are never mixed, and clearer trial insights.

### DynamoDB

- With LOCAL on, every command of the connection uses the local endpoint: reads, PartiQL, writes, batches, imports and copies. Before, reads used the local endpoint while writes and PartiQL used the saved one.
- Write confirmations name the endpoint that will receive the change, and switching LOCAL/cloud after the preview refuses the write.
- In split view, each tab reads with its own connection's account and endpoint.
- Backups are created through the connection's own endpoint.

### Usage statistics (only with your consent)

- Anonymous trial steps (trial started, first connection, active days, trial ended, buy and export clicks) help us improve the trial. No names, ids or device data are sent.

## 1.3.2 — 2026-11-19

Tablyne v1.3.2 — one console button everywhere, mixed tabs, clearer production and connection status, and the same value previews in every database.

### Consoles and tabs

- A console button in the connection bar, in the same place for every database, named after its language: SQL, PartiQL, Mongo Shell, CQL, T-SQL or Redis CLI. "+" and Ctrl+T still work.
- Tabs can be grouped by connection (default) or all together. Together, every tab shows its connection name and colour, and switching tab switches the connection.
- "Collapse all" in the sidebar tree of every database (Ctrl/⌘+Alt+−).

### Connection status

- TLS is shown as a quiet lock state (verified, encrypted, not encrypted) instead of a constant warning; it turns amber only for production connections at risk.
- Production is clearer: a PRODUCTION badge in the connection bar, a red top line on its tabs and a subtle tint in the editor.
- The unexplained square on connection icons is gone; open tabs are listed in the tooltip.

### Value previews

- Hovering a value shows the same preview in every database: JSON (including JSON stored as text, e.g. DynamoDB strings), arrays and sets, long text, binary, time zones and epoch numbers.
- DynamoDB shows maps, lists and sets as plain JSON when reading; copying and exporting keep the exact types.

## 1.3.1 — 2026-11-18

Tablyne v1.3.1 — a 14-day free trial of everything, plans you can manage, and a consistent workspace across databases.

### Trial and license

- Every new device gets a 14-day free trial with every feature, starting at the first launch. No card.
- The trial is shown in the title bar with the days left, and reminders arrive at 7, 3 and 1 day. It works up to 24 hours offline.
- After the trial, Tablyne needs a license. Without one, the License screen and the export of your saved connections and queries keep working; nothing is deleted.
- Pro is a one-time purchase. License (Help › License) shows your plan, the license on this device, receipts and billing.
- The e-mail with your key has a link that opens Tablyne and fills the key for you.

### Team and devices

- Invites and devices show the e-mail, an alias you choose and the computer name, instead of an id. You can rename your devices.

### Workspace

- DynamoDB: "+" opens a PartiQL console like the SQL consoles of other databases; "Open in console" turns the current search into PartiQL; the Search/PartiQL switch stays visible; the page size now applies to PartiQL.
- "Query (SELECT …)" in the table menu of every database with a console.
- Hovering a JSON, nested, time-zone or epoch value shows the same preview in every database.
- Editing a cell shows "Editing — Enter confirms · Esc cancels" instead of an empty bar.

### Fixes

- Usage statistics (only with your consent) arrive complete and correct; the event viewer was removed from the menu.

## 1.3.0 — 2026-11-18

Tablyne v1.3.0 — Pro trial, plans you can manage, and identifiable devices.

### Plans and license

- Free stays free: the editor, the grid, review before apply and copying between connections.
- Pro features: DynamoDB on AWS, pg_dump / pg_restore, file import and schema diff.
- The first time you use a Pro feature you can start a 14-day Pro trial, with no card. The trial needs to be online to start and to keep running; if the check-in fails, the app pauses the Pro features and offers "Try again".
- License (Help › License) shows your plan, the trial days left and the license on this device. A lifetime key now shows as "Pro (perpetual license)".
- "Receipts and billing" opens the payment portal to update the card, see receipts or cancel.
- The e-mail with your key has a link that opens Tablyne and fills the key for you.

### Team and devices

- Invites and devices show the e-mail, an alias you choose ("Ana's laptop") and the computer name, instead of an id.
- You can rename your devices. The computer name is sent only with license calls, never with usage statistics, and it is visible only to the account owner, the member and Tablyne support.

### Fixes

- Usage statistics (only with your consent) arrive complete and correct; the event viewer was removed from the menu.

## 1.2.1 — 2026-11-17

Tablyne v1.2.1 — fixes for the first public beta.

### Install and updates

- macOS: the app no longer opens as "damaged". The whole bundle is now signed (ad hoc) and every release checks the signature inside the .dmg before it is published. macOS still asks you to confirm the first launch once (System Settings › Privacy & Security › Open Anyway).
- The app no longer registers itself as the default opener for data files it cannot open yet.
- Linux packages describe Tablyne as a multi-database client.
- Each release now publishes a SHA256SUMS file next to the installers.

### License and plan

- License (Help › License) and About now show your current plan, whether a trial applies and the license on this device.
- When a license is refused, the panel says why (revoked, refunded, device removed, seat suspended) and what to do, instead of asking you to check your connection.
- At the device limit you can free one of the key's devices from the new machine and activate there.
- "Lost your key?" sends it again to the e-mail of the purchase.
- A key pasted with line breaks or spaces is accepted.

### Fixes

- Moving the mouse to another menu while a menu is open now switches menus.
- Third-party licenses and release notes are rendered as formatted text.
- After a conflict, a successful apply clears the "nothing was applied" warning.

## 1.2.0 — 2026-11-15

Tablyne v1.2.0 — one native client for your whole data stack, not just DynamoDB.

### New databases

- Relational: SQL Server, plus Supabase, CockroachDB, YugabyteDB, TiDB, StarRocks and Apache Doris through their Postgres/MySQL protocols.
- Cloud warehouses: Snowflake, BigQuery, Redshift, Athena and Trino.
- Document, key-value and wide-column: MongoDB, Azure Cosmos DB, Redis and Cassandra / ScyllaDB (Keyspaces and Astra included).
- ClickHouse.

### What's new

### Grid and editing

- The same spreadsheet-style grid across engines: edit cells, review the generated statement or command, then apply with Ctrl+S.
- Find a value across a table or collection from the regular search bar, including MongoDB and Cosmos DB.
- Copy rows to another connection where the engine allows it. Where it doesn't, the action is disabled and says why.
- Tree, table and JSON views for results in MongoDB and Cosmos DB.
- Redis: create a key from the "New key" dialog (string, hash, list, set, sorted set or stream, with an optional TTL). You review the exact commands before they run, and an existing key is never overwritten.

### Query console

- Consoles with syntax highlighting, autocomplete, EXPLAIN plans and engine-specific dialects.
- An AI assistant available in every console, set up in one step, with your own API key or a local model through Ollama, which needs no key.
- A built-in MCP server lets your AI tools reach selected connections, with per-connection access, a separate revocable token for each AI client and an activity log.

### Schema and design

- Table designers and DDL review for the new engines, including choosing where a new MySQL/MariaDB column goes.
- Schema compare with a sync script for MySQL/MariaDB.
- Interactive ER diagrams with a minimap, keyboard navigation and table comments.
- Browse programmability objects (SQL Server, CQL types and functions) with read-only definitions.

### Import, export and backup

- Export and import for tables and collections, with progress in the job center.
- PostgreSQL exports read each table in one consistent snapshot, and a multi-table export reads all tables from the same moment, without holding a table's lock after that table is written.
- CSV import and export for Cassandra tables, with TTL-aware Redis export and import.
- Backup and restore screens for MySQL and SQLite.
- Import connections from DBeaver, DataGrip, pgAdmin and Azure Data Studio.

### Connections and security

- SSH tunnels (and AWS SSM) across more engines.
- Kerberos for MongoDB, Trino and SQL Server; browser sign-in (OIDC) for MongoDB; AWS IAM authentication for MySQL/MariaDB on RDS and Aurora.
- Step-by-step connection diagnosis for MongoDB: DNS, SSH, TCP, TLS and authentication.
- App lock with an access code and automatic locking.

### Safety

- Connections marked as production ask for confirmation before imports and destructive commands.
- Read-only connections are clearly marked, and the badge shows how to fix it.
- Cost guard for BigQuery queries before they run.
- Writes to Supabase-managed schemas need an explicitly confirmed target.
- CSV and Excel exports protect against formula injection by default, for every database: text a spreadsheet would run as a formula (`=`, `+`, `-`, `@`) is neutralized, while numbers like `-1` stay numbers. Turn it off in the export dialog when you need the raw value (the console's `\copy … TO` starts with it off, like psql).

### Interface

- Pinned databases in the catalog trees and a pending-changes bar that shows what will be saved.

### System requirements

- macOS: requires macOS 12 (Monterey) or later. Separate downloads for Apple Silicon and Intel.
- Windows 10 or 11 (x64).
- Linux x64 AppImage: glibc 2.35 or later (Ubuntu 22.04, Debian 12, Fedora 36 or newer).

### Breaking changes

- macOS 11 (Big Sur) is no longer supported: Tablyne 1.2.0 requires macOS 12 or later (the bundled PostgreSQL tools need it).
- Exports: the old saved export preference `csv.escapeFormulas: false` is ignored. Formula protection is now one option, on by default for .csv and .xlsx; turn it off per export if you need the raw value.
- SQLite: `REGEXP` now works only in queries (grid, console, export). Views, triggers, CHECK constraints, indexes and generated columns that call `REGEXP` stop working ("unsafe use of regexp()"), because the function is registered by Tablyne and must not become part of the file's schema.
- SQLite: for numbers, `REGEXP` matches against the same text as `CAST(x AS TEXT)`.
- PostgreSQL export: the table filter ("where…") now always runs in a read-only transaction, also without a raw `WHERE`. A filter that calls `nextval()` or a function that writes is refused by the server.

### Known limits

- PostgreSQL export: the transaction that holds the export's snapshot keeps the cleanup horizon (`xmin`) for the whole export, so `VACUUM` cannot remove row versions that changed after it started. An export that runs for hours on a cluster with heavy writes can accumulate bloat.
- Copy to another connection is not available for Cassandra/ScyllaDB or Cosmos DB.
- Some write actions are disabled with an explanation where the database has no equivalent (for example, transactions or Duplicate on Redis variants without COPY).
- CockroachDB: browsing, grid edits, the console, ER diagrams and data export work. Structure changes (DDL), dump, restore, import and manual transactions are not available. The connection bar lists the limits.
- ClickHouse: the grid does not write to tables without a UUID (Ordinary or Lazy databases). Tablyne refuses the write and sends nothing. Use a table in an Atomic or Replicated database.
- Cassandra, ScyllaDB, Amazon Keyspaces and Astra: the grid refuses to edit a cell that reads as NULL and sends nothing (an empty collection also reads as NULL). Edit that cell from the console.
- Initialization SQL accepts only session commands: SET, RESET and SET ROLE on PostgreSQL; SET on MySQL and SQL Server.

## 1.0.1 — 2026-06-25

### New

- **Item Editor v2** — inferred columns, colour-coded keys, rich JSON editing, an entity picker, type pills, and quick-add field chips.
- **Export / Import config** — back up your themes, labels, saved queries, AI providers and preferences to JSON, and restore them with a per-row diff.
- **Windows standalone** — a no-install portable `.exe` alongside the regular installer.

### Improved

- Item Editor: modified-state is now visible on every tab, a ←/→ field navigator, a prominent add-field action, autofocus on new fields, and clearer save / undo hints.
- Grid: `Cmd/Ctrl+I` adds a new row, with clearer inline edit feedback.

### Fixed

- Item Editor: key-order stability, blank-key data loss, stable field ids, PK-prefix round-trip, and rename metadata.
- Correct app / bundle name capitalisation.

## 1.0.0 — 2026-06-23

Meet Tablyne — DynamoDB, finally enjoyable.

A small, fast, native app that turns DynamoDB from a console-clicking chore into a modern workflow.

### What's in v1.0.0

- Every AWS account, region and SSO profile in one window.
- Browse and edit tables in a fast, spreadsheet-style grid.
- Search with a visual builder — or full PartiQL with autocomplete.
- Describe what you want in plain English; Tablyne writes the query.
- Model your schema with entities, relationships and access patterns. Export the IaC.
- Migrate indexes safely, with a live, guided backfill.
- Bulk-edit with a dry-run preview — nothing changes until you say so.
- Restore from snapshots or point-in-time into a new table.
- A live stream of your data, kept open while you work.
- See costs the way you'll pay them — provisioned vs on-demand, per entity.
- Multi-tab workspace, command palette, history, code generation, JS REPL.
- Beautiful themes (and a custom theme editor), in pt / en / es.
