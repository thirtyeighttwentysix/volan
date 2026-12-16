# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [1.0.1] - 2026-12-16

### Performance

- Transactions using the connection's default isolation avoid two PostgreSQL round trips. Explicit
  isolation is restored when Volan changes it, and nested transactions retain their savepoints.
- Reuse the default column list when planning reads. Bulk inserts avoid a throwaway plan and track
  assigned fields without allocating a set for every generated write payload.

### Fixed

- PostgreSQL inserts and updates now accept scalar lists, including empty arrays and strings
  containing quotes, commas or backslashes ([#57](https://github.com/thirtyeighttwentysix/volan/issues/57)).
- The generated Kotlin client escapes keyword names such as `when` in entity construction,
  reads and writes. Java callers keep access through the generated getters, setters and builders.
- Schema validation reports `E0236` at a generated scalar or enum field named `count`. Rename the
  field and use `@map("count")` to keep an existing column name.
- Grouped JDBC results keep aggregate values separate from columns with the same result label,
  such as a `count` column grouped alongside `count()`.

## [1.0.0] - 2026-10-05

### Added

- M10: optional coroutine access to generated clients, bounded JDBC dispatch, statement cancellation
  and cleanup before coroutine completion; whole transactions stay on one worker.
- Statement interceptors and optional Micrometer query count/duration with bounded dialect,
  operation and outcome tags. Both optional modules are Maven publications and BOM constraints.
- Cross-platform CLI installers with checksum checks, user PATH setup, upgrade rollback and
  Windows/Linux/macOS installer verification; portable CLI preview archives on GitHub.
- Russian and English Mintlify documentation, with versioned guides and verified Kotlin/Java examples.
- Independent Kotlin, Java, Spring Boot and Ktor example projects with automatic client generation,
  reviewed migrations and smoke tests against staged artifacts and Maven Central releases.
- M12 benchmark harness: 40 PostgreSQL cases for reads, four shared-pool readers, range updates,
  and insert/delete transactions, across Volan, Hibernate, Exposed, jOOQ and JDBC. Correctness checks
  run before timing and in CI; reports refuse incomplete suites and smoke measurements.
- Explicit unsigned release-candidate rehearsals, downloadable staged Maven repositories and
  early validation of release notes and dated changelog entries before tag publication.

- M9: `volan init`, `generate`, `format` / `format --check` and semantic `validate`, with CLI diagnostics
  and generation that does not require a live database or datasource environment variables.
- Gradle client generation with automatic Kotlin/JVM source wiring, the matching runtime dependency,
  incremental inputs, build-cache support, configuration-cache reuse and a Maven Central plugin marker.
- Maven `generate-sources` plugin registering generated Kotlin source roots for the ordinary Kotlin
  compiler. Independent Gradle Kotlin/Java and Maven Java projects verify generation, CRUD and model removal.
- Generated-source ownership manifests clean up removed models and renamed packages, preserve unrelated
  files and refuse collisions, escaping paths and symbolic links inside the generated output.
- M8: H2 runtime dialect with provider discovery, CRUD returning rows through data change delta
  tables, bulk writes, relations, nested writes, summaries, DISTINCT ON, cursors and transactions.
- Initial H2 DDL generation, Decimal and native scalar arrays, JSON binding, nanosecond temporal
  storage and private/named memory pool handling. A shared embedded integration suite covers SQLite
  and H2.
- H2 Maven publication and BOM constraint, with an independent Java consumer.
- Strict H2 current-schema introspection, schema export, drift detection and executable SQL change
  plans. The CLI supports H2 `db pull` and `db push`.
- H2 versioned migrations with durable start records and per-statement progress, exclusive database
  access, checksum checks and manual recovery of unfinished migrations through `markApplied`.
  A failed H2 migration retains its completed statements and blocks automatic replay.

- H2 automatic schema push with durable progress, final-schema verification and recovery through
  `DatabaseSync.resolvePush` / `db push --resolve` after manual repair to the original target.
- MySQL 8.4 and MariaDB 11.4 runtime dialects, JDBC discovery, follow-up row reads inside transactions,
  locking single-row writes, composite keys, relations, nested writes, summaries and bulk operations.
- Strict MySQL/MariaDB InnoDB introspection, DDL plans, pull/push, full-text index creation, versioned
  migration journals and named session locks that survive implicit DDL commits.
- MySQL/MariaDB Maven publication, BOM constraint and independent Java consumer verification.

### Changed

- The DDL API adds complete column modification and constraint kinds. Recompile alpha consumers
  using `DropConstraint.copy`; its data-class signature changes while the two-argument constructor remains.
- MySQL/MariaDB use VARCHAR(191), UTC DATETIME(6), TIME(6), DECIMAL(65,30) and utf8mb4_bin.
  Arrays, native overrides, SetDefault and database-generated UUID primary keys are rejected before generation.

### Fixed

- CLI launchers declare the native access required by terminal and SQLite drivers, preventing JDK 24+ startup warnings.
- `markApplied` can finish an existing unfinished journal entry after manual repair, preserving its
  original checksum and recorded progress; changed scripts and already finished entries are refused.
- H2 type changes render `SET DATA TYPE`; NO ACTION foreign keys normalize to H2's reported RESTRICT.
- PostgreSQL binds native enum literals and JSONB values with their appropriate driver types;
  the shared integration suite now covers real enum/JSONB columns as well as provider-specific tests.
- JDBC dates and time summaries retain their date across session time zones and preserve nanosecond time precision.
- Generated entities with Bytes[] compile and compare, hash and display their elements by content.
- JDBC scalar-array mapping converts dates, nanosecond times, instants, JSON and UUID elements into
  their declared Kotlin types instead of exposing driver storage values.

## [0.1.0-alpha.2] - 2026-10-02

### Added

- M8: SQLite runtime dialect with provider discovery, generated CRUD, relations, nested writes,
  summaries, paging, asynchronous operations, transaction savepoints and portable constraint errors.
- SQLite schema diagnostics for unsupported storage shapes and a database feature matrix.
- SQLite Maven publication and BOM constraint, with an independent Java consumer.
- SQLite DDL, introspection, pull/push, structural drift detection and versioned migrations.
  Transactional table rebuilds retain rows, indexes and AUTOINCREMENT history, check foreign keys
  before commit and serialize concurrent writers. The CLI supports SQLite JDBC URLs.

### Fixed

- SQLite pools retain their physical connection until close, preserving private in-memory databases
  beyond Hikari's default connection retirement interval.
- `createMany` preserves input order and per-row database defaults across heterogeneous insert shapes,
  batches below the dialect's parameter limit and rolls back all batches on failure.
- Relation loading matches integral JDBC keys consistently when a driver returns an `Int` for a `Long`
  key, and matches UUID keys returned as strings.
- Release rehearsal accepts development SNAPSHOT versions while tag publication still requires an
  immutable release version.
- Gradle distribution downloads retry transient failures instead of failing CI on the first HTTP 500.

### Changed

- Reviewed Dependabot updates: Gradle 9.8.0, Kotlin 2.4.20, KotlinPoet 2.4.0, detekt alpha.6,
  JDBC drivers, test libraries, SLF4J, JSpecify, Jackson, Micrometer, Hibernate, jOOQ 3.19.39
  and the plugin publishing tool. Release consumer dependencies are aligned.
- CI and release actions are upgraded together; Gradle Actions uses its MIT-licensed basic cache.
- Keep open-source jOOQ on 3.19 for Java 17 compatibility and exclude incompatible newer releases
  from Dependabot updates.

## [0.1.0-alpha.1] - 2026-09-10

### Added

- Published `0.1.0-alpha.1` to Maven Central for eight library modules and their BOM,
  including sources, Dokka documentation, signing configuration and a tag-driven release workflow.
- Release artifact verification and an independent Maven consumer covering generated Java API,
  PostgreSQL migrations, asynchronous queries and transaction rollback.
- M7: generated Java `Consumer` entry points for queries, writes, relations and summaries;
  `CompletableFuture` variants of repository operations, transactions and raw SQL, with configurable
  execution and a guard against dispatching work outside a thread-bound transaction.
- JSpecify nullability in generated and runtime APIs, Java overloads for default arguments,
  and a Java-only compatibility module with PostgreSQL tests and signature checks.
- M6: `SchemaWriter` exports validated schema text; `DatabaseSync` provides pull, dry-run plans,
  transactional push and structural drift detection. A Clikt CLI exposes `db pull` / `db push`.
- PostgreSQL advisory locks serialize migration writers; push verifies the resulting schema before
  commit. Required foreign-key cycles across models now produce diagnostic E0232.
- A reproducible JMH PostgreSQL read suite comparing generated Volan clients with Hibernate,
  Exposed, jOOQ and JDBC, with raw results, confidence intervals and a README chart.

### Fixed

- Migration planning removes foreign keys before their tables and before changing referenced keys
  or column types. Unsupported auto-increment changes and enum insertion order fail explicitly.
- Introspection preserves quoted defaults and enum arrays, distinguishes identically named
  constraints on different tables, and refuses unsupported index definitions.
- Migration scripts preserve dollar-quoted bodies and escaped literals, and handle nested block
  comments. Duplicate migration filenames cannot overwrite reviewed SQL.

### Added (earlier milestones)

- `volan-migrate`: a schema read as the database it describes, and a differ that says what has to change
  for one database to become another. The plan is a value — inspectable, comparable in a test, and
  rendered to SQL as a separate step — and every step that loses data carries a warning saying what.
- Introspection: a PostgreSQL database read back as the schema it holds, from the catalogue rather
  than from JDBC metadata — which is the only place that says which unique index is a constraint, what
  order a composite key's columns are in, and what values an enum has. A schema applied to a database
  and read back out of it produces the schema that was applied.
- Column types are now canonical in both directions for PostgreSQL: `@db.Text` on a `String` and a
  plain `String` are one column, so they become one value and a schema no longer differs from the
  database it created. A `@db.…` PostgreSQL does not have is refused by name, with the ones it does
  have listed.
- Migration files, a history table and drift detection: migrations live one to a directory, each is
  applied once inside its own transaction, and the database keeps the record of what it ran. A
  migration that was edited after it ran, that is no longer on disk, or that started and never
  finished stops the next one from being applied rather than being papered over.
- A DDL model in `volan-dialect-api` and its renderer, so that migrations are described where queries
  are described and written where queries are written: in the dialect and nowhere else.
- Nested writes from an `update`: `disconnect`, `set`, nested `update` and nested `delete` alongside
  the `create`/`connect`/`connectOrCreate` a create already had, all in one transaction with the change
  itself. Each relation is offered exactly the operations its shape allows — a row cannot be detached
  from a foreign key the schema says is required, so that relation has no `disconnect` to call.
- `aggregate { … }`: `count`, `sum`, `average`, `minimum` and `maximum` over the matching rows, in one
  statement. A summary is only offered where it means something — there is no total of a boolean column
  — and a summary the query never asked for refuses to be read rather than reading as zero.
- `groupBy { by { … } … having { … } }`: rows folded into groups, each summarised, with `having`
  written over the summaries. A group is read the same way a partial `select` is read, so a field the
  `by` block left out fails with the message that names the block which would add it.
- `distinct { … }` on a read, naming fields the way every other block does.
- Nested writes from a `create`: `create`, `connect` and `connectOrCreate` on any relation, applied in
  one transaction with the row they belong to. Relations the row owns the key of are resolved first and
  folded into its own values; everything else is applied against the key it came back with.
- Many-to-many relations load through their join table, from either side, at two statements per level.
- Batched relation loading for one-to-one and one-to-many relations: `include` costs one statement per
  relation level, whatever the number of rows, and includes nest to any depth. Generated mappers hand
  the loader the two things it needs — a row's key, and a copy of that row with a relation filled in.
- `Volan.Builder.dataSource(…)`, for fitting into a container that owns connection management.
- `volan-dialect-api` and `volan-dialect-postgres`: Volan's own SQL model, the `Dialect` interface, a
  capability record the planner reads instead of naming databases, and a renderer that implements
  standard SQL once. Dialects are discovered through `ServiceLoader`, so the runtime depends on no
  database in particular.
- The execution core: a planner that turns a query description into that SQL model, a JDBC executor,
  a HikariCP pool, transactions with isolation levels and savepoint nesting, and `SQLState`
  translation into the Volan exception hierarchy.
- `Volan.builder()`, and a generated `VolanClient.builder()` that carries its own schema's tables, so
  connecting reads the way the documentation shows.
- Raw SQL: `rawQuery` and `rawExecute`, where the statement text is yours and the values are still
  bound as parameters.
- `volan-codegen`: the generator. From a validated schema it produces entities with fluent builders,
  table metadata, row mappers, the `where`/`orderBy`/`select`/`include` DSLs, relation filters, write
  payloads that know a null from an unset field, repositories and the client that hands them out.
  Models and fields marked `@ignore` are left out entirely.
- `codegen-verify`: a module that generates a client during the build, compiles it and exercises it
  against a recording executor — the same sequence a user's project will run through the Gradle plugin
  in M9.
- `volan-runtime`: the query description layer generated clients are built on — filter, ordering,
  paging and selection trees, table metadata, the `Row`/`RowMapper` reading contract, and the
  `QueryExecutor` boundary that keeps JDBC out of generated code. No SQL is produced here: values stay
  values from the moment they enter the DSL.
- `RelationSlot` and `SelectedFields`: reading a relation that was not included, or a field a partial
  `select` left out, fails with a message naming the query to change instead of returning a silent null.
- `Json`, the value type of a `Json` column, in `volan-core`.
- `volan-ir`: semantic analysis and the normalized schema model. Resolves every type, pairs up both
  ends of every relation, applies `@map`, and validates keys, defaults, constraints and referential
  actions. `SchemaLoader.load(…)` turns schema text into a `Schema` or into diagnostics.
- Validation warnings that do not fail a build: a connection URL written into the schema instead of
  read with `env()`, and a chain of `onDelete: Cascade` that loops back on itself.
- Kover coverage gate of 85 % on `volan-schema` and `volan-ir`.
- `volan-schema`: the `schema.volan` language. Hand-written lexer and recursive-descent parser, a
  fully spanned AST, and a canonical formatter that preserves comments and the blank lines used to
  group fields.
- Rust-style diagnostics with stable codes: a code frame, a caret under the exact text, an
  explanation and a suggested fix. The parser recovers after every error, so one run reports every
  mistake in a file. Documented in [docs/schema-language.md](docs/schema-language.md).
- `volan-core`: the `VolanException` root shared by every module.
- Multi-module Gradle build with a version catalog and shared convention plugins (`build-logic`).
- Quality gates wired into `check`: ktlint, detekt (with `TODO`/`FIXME` and `NotImplementedError` as
  build errors), Kover coverage reporting and Kotlin ABI validation exposed as `apiCheck` / `apiDump`.
- Continuous integration across JDK 17/21 and Linux/macOS/Windows.
- Project documentation: `ARCHITECTURE.md`, `ROADMAP.md`, the schema language reference — including
  every diagnostic code — and the first ten architecture decision records.

### Changed

- Whether a write supplies everything a row requires is now decided by the runtime, just before the
  statement is built, rather than by the generated payload. A foreign key that a nested write is about
  to supply is absent when the block is written and present by the time the row is; checking early
  made writing a row together with its parent impossible.
- Diagnostic codes are now an interface with one enum per layer (`SyntaxCode`, `SemanticCode`) instead
  of a single enum, so no module has to enumerate the failures of a module above it.

[Unreleased]: https://github.com/thirtyeighttwentysix/volan/compare/v1.0.1...HEAD
[1.0.1]: https://github.com/thirtyeighttwentysix/volan/compare/v1.0.0...v1.0.1
[1.0.0]: https://github.com/thirtyeighttwentysix/volan/compare/v0.1.0-alpha.2...v1.0.0
[0.1.0-alpha.2]: https://github.com/thirtyeighttwentysix/volan/compare/v0.1.0-alpha.1...v0.1.0-alpha.2
[0.1.0-alpha.1]: https://github.com/thirtyeighttwentysix/volan/releases/tag/v0.1.0-alpha.1
