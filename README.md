<p align="center">
  <img src="assets/logo.png" width="112" height="112" alt="Tablyne">
</p>

<h1 align="center">Tablyne</h1>

<p align="center">
  One desktop app for your SQL, NoSQL and cloud databases.<br>
  Windows, macOS and Linux. Free to use; Pro is paid once.
</p>

<p align="center">
  <a href="https://tablyne.com">Website</a> ·
  <a href="https://tablyne.com/demo/">Live demo</a> ·
  <a href="https://tablyne.com/docs/">Docs</a> ·
  <a href="https://tablyne.com/download/">Download</a> ·
  <a href="CHANGELOG.md">Changelog</a>
</p>

<p align="center">
  <a href="https://github.com/tablyne/feedback/releases/latest"><img src="https://img.shields.io/github/v/release/tablyne/feedback?label=release" alt="Latest release"></a>
  <a href="https://tablyne.com/download/"><img src="https://img.shields.io/badge/platforms-Windows%20%7C%20macOS%20%7C%20Linux-informational" alt="Platforms: Windows, macOS and Linux"></a>
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/app-dark.webp">
    <source media="(prefers-color-scheme: light)" srcset="assets/app-light.webp">
    <img src="assets/app-light.webp" width="1040" alt="Tablyne with a PostgreSQL table open: two edited rows wait in a bar with Discard and Review buttons">
  </picture>
</p>

## About

Tablyne is a database client that shows you what it is about to write. Browse tables and collections, run queries, and edit data in a grid where changes stay pending until you review the exact statements and press Apply.

It supports 15 databases with one interface, on a Rust core and your system's webview. Passwords stay in your operating system's keychain.

This repository is the public home of Tablyne: releases, changelog, bug reports and ideas. The app itself is closed source.

## Why Tablyne

- **No blind writes.** Every grid edit is staged, and you see the SQL or command before it runs.
- **It notices when someone else got there first.** If the row changed after you read it, Tablyne reports a conflict instead of overwriting it. Each database with grid editing uses its own mechanism, such as `xmin` in PostgreSQL, `rowversion` in SQL Server and `ConditionExpression` in DynamoDB. [See how it works in each one](https://tablyne.com/databases/).
- **Costs before the query, not on the invoice.** Scan estimates in Athena, a dry run and byte cap in BigQuery, RU limits in Cosmos DB, and a warning before an expensive DynamoDB scan.
- **SQL and NoSQL in the same window.** PostgreSQL next to Redis next to DynamoDB, without a separate tool for each.
- **Paid once.** Pro is a perpetual license for one person on up to 4 devices, with every new version included.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/conflict-dark.webp">
    <source media="(prefers-color-scheme: light)" srcset="assets/conflict-light.webp">
    <img src="assets/conflict-light.webp" width="780" alt="The review dialog with two UPDATE statements and the message: The row was changed or removed by another session. Nothing was applied.">
  </picture>
</p>

Try it without installing: the [live demo](https://tablyne.com/demo/) is the real interface running in your browser on sample data.

## Install

| System | Requirements | Install |
| --- | --- | --- |
| Windows | Windows 10 or 11, x64 | `winget install Tablyne.Tablyne` or the [installer](https://tablyne.com/download/) |
| macOS | macOS 12 or later, Apple Silicon or Intel | `brew install --cask tablyne/tap/tablyne` or the [`.dmg`](https://tablyne.com/download/) |
| Linux | x64, glibc 2.35 or later | [Signed apt and dnf repository](https://tablyne.com/docs/installation/#installing-on-linux), [`.AppImage`, `.deb` or `.rpm`](https://tablyne.com/download/) |

Tablyne updates itself from **Help → Check for updates…**, and every update is signed and verified. A new version can take a few days to reach winget.

> [!NOTE]
> Tablyne is in beta. The macOS app is signed and notarized by Apple. The Windows installers are not yet signed with a Microsoft certificate, so Windows asks you to confirm the first launch: **More info → Run anyway**. See the [installation guide](https://tablyne.com/docs/installation/).

## Supported databases

| Relational | NoSQL and key-value | Analytics and warehouses |
| --- | --- | --- |
| PostgreSQL | MongoDB | Amazon Athena |
| MySQL, MariaDB | Redis, Valkey | Amazon Redshift |
| SQL Server | Amazon DynamoDB | ClickHouse |
| SQLite, Turso | Azure Cosmos DB | Google BigQuery |
| | Apache Cassandra, ScyllaDB | Snowflake |
| | | Trino, Presto |

Supabase, CockroachDB, YugabyteDB, TiDB, StarRocks and Apache Doris connect through the PostgreSQL and MySQL protocols. Support differs by database: [what works in each one, gaps included](https://tablyne.com/databases/).

## Features

- Data grid with filters, sorting and staged edits.
- Query console with autocomplete, history and saved queries.
- Safe mode, and read-only connections.
- Table structure, DDL and ER diagrams.
- SSH tunnels, TLS, and cloud sign-in with SSO, IAM, Entra ID and OAuth.
- DynamoDB single-table design tools: entities, access patterns, index migrations and partition health.
- Import and export, `pg_dump` and `pg_restore`, schema diff and data compare (Pro).
- AI assistant with your own key or local models through Ollama, and an MCP server for agents (Pro).

## Free and Pro

The first 14 days include every feature, with no card and no account. After that:

| | Free | Pro |
| --- | --- | --- |
| Price | $0 | $49, paid once |
| Databases and connections | All of them, unlimited | All of them, unlimited |
| Browse, edit and query | Yes | Yes |
| Commercial use | Yes | Yes |
| Open tabs | One at a time | Unlimited |
| Import, export, backups, compare, AI and MCP | | Yes |

Pro has a 30-day money-back guarantee, and is free for students and open-source maintainers on request. Details and taxes: [pricing](https://tablyne.com/pricing/).

## Support and community

- **Bugs:** [open a report](https://github.com/tablyne/feedback/issues/new/choose) with your Tablyne version, system and steps to reproduce. Search the [existing issues](https://github.com/tablyne/feedback/issues) first and vote for the ones that affect you.
- **Ideas and questions:** [Discussions](https://github.com/tablyne/feedback/discussions), including databases you would like to see supported.
- **Licenses, billing and private matters:** [support@tablyne.com](mailto:support@tablyne.com).
- **Vulnerabilities:** by email only. Read the [security policy](SECURITY.md).

Never post passwords, connection strings, cloud keys, tokens or real data.

## Verify a download

Every [release](https://github.com/tablyne/feedback/releases) includes a `SHA256SUMS` file for the same installers published on the site. Save it next to the installer, then run:

```bash
# Linux
sha256sum -c --ignore-missing SHA256SUMS

# macOS: use the name of the file you downloaded
grep Tablyne_<version>_aarch64.dmg SHA256SUMS | shasum -a 256 -c
```

```powershell
# Windows, PowerShell: use the name of the file you downloaded
$f = "Tablyne_<version>_x64-setup.exe"
(Get-FileHash $f).Hash -eq ((Select-String -Path SHA256SUMS -Pattern " $f$").Line -split " ")[0]
```

Linux and macOS print `OK`, and Windows prints `True`. With any other result, delete the file and download it again.

The Linux repository key, `https://tablyne.com/repo/tablyne.asc`, has this fingerprint:

```
6EB6 F06E BD90 4D13 BDB6  DED1 0C8D 6B84 D7CE 90C5
```

---

<p align="center"><sub>© Tablyne · <a href="https://tablyne.com/privacy/">Privacy</a> · <a href="https://tablyne.com/terms/">Terms</a> · <a href="SECURITY.md">Security</a></sub></p>
