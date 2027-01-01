# Architecture

## Bird's-eye view

An agent that needs one passage from a knowledge base should not pay for the whole file. Tarn indexes a vault of
Obsidian-compatible Markdown by **section**, the passage under one heading, and serves ranked sections over the Model
Context Protocol. The vault stays an ordinary directory that its owner edits in another program while agents write to
it, so Tarn watches the files and refuses a write that would overwrite a change it has not seen.

The `tarn` crate is a library. The `tarn-mcp` binary (`src/main.rs`) only parses flags, builds a `TarnConfig`, starts
synchronisation and picks a transport.

## Codemap

Dependencies point down this table: a module may use the ones below it, never one above.

| Module | Answerable for | Search for |
|---|---|---|
| `mcp` | the protocol surface, query syntax, response shapes, the background sync tasks | `TarnMcpServer`, `SearchQuery`, `start_sync`, `SyncHandle` |
| `core` | one facade over the four ports, and the root configuration | `TarnCore`, `TarnConfig`, `CoreError` |
| `index` | storing sections, filtering, scoring, rank fusion, grouping into notes, the link graph | `Index`, `InMemoryIndex`, `Scorer`, `BM25Index`, `TagIndex`, `RRF` |
| `storage` | file access inside the vault root, conflict checks | `Storage`, `LocalStorage`, `StorageError` |
| `observer` | turning filesystem notifications into events | `Observer`, `LocalStorageObserver`, `StorageEvent` |
| `revisions` | the last known revision of every vault file | `RevisionTracker`, `InMemoryRevisionTracker` |
| `tokenizer` | splitting text into terms: stemmed words for BM25, trigrams for tags | `Tokenizer`, `StemmingTokenizer`, `NgramTokenizer` |
| `note_handler` | parsing Markdown, frontmatter, wikilinks, tags and tasks | `Note`, `Section`, `Frontmatter` |
| `common` | the types and traits every other module shares | `VaultPath`, `RevisionToken`, `Buildable`, `Configurable`, `Persistable` |

`index`, `storage`, `observer` and `revisions` are the four **ports**: a trait plus one adapter each. They do not use
one another. `core` is the only module that joins them.

`scripts/bench` is a separate Python project that measures retrieval quality through the release binary. Its method is
in `scripts/bench/README.md`.

## Invariants

*Intended* marks a rule that no test, type or check enforces.

### Paths and sections

- **No caller-supplied path reaches the filesystem unchecked.** `VaultPath` rejects `..` on construction and on
  deserialisation. `LocalStorage` then resolves symlinks and refuses anything outside the vault root, including a file
  that does not exist yet. Held by `path_safety` and `symlink_traversal` in `tests/local_storage.rs`.
- **The section is both the unit of search and the address of a read.** A search result names a `VaultPath::Section`,
  and `tarn://note/{path}#{section_path}` reads that passage, so there are no separate chunk identifiers. Held by
  `tests/integration/resources.rs`. A heading that contains `/` breaks the rule: the separator is not escaped, and the
  section cannot be read by its address.

### Writes

- **No MCP tool accepts or returns a revision token.** Models truncate and invent opaque strings, so the
  `RevisionTracker` holds the token. *Intended.*
- **A write over an unseen change fails.** `LocalStorage` compares the expected token with the file before writing.
  Held by `revision_conflicts` in `tests/local_storage.rs`.
- **`storage` and `observer` compute a `RevisionToken` the same way**, from modification time and size. If they
  disagreed, every watcher event would look like an outside edit. *Intended.*

### Background work and state

- **The library spawns no task outside `mcp::sync`.** An embedder decides whether a background loop exists.
  *Intended.*
- **`start_sync` finishes before the server accepts a request.** It compares the vault with the tracked revisions and
  applies the difference first. Without it the index is empty and a write to an existing note fails as a duplicate
  create. *Intended*: the type system does not require the call (issue #45).
- **The index and the revision tracker share one state directory and move together.** The startup comparison trusts
  the tracker, so a new index beside an old tracker stays empty. *Intended.*
- **Nothing is written to the vault except what a caller asked for.** Derived state lives in the operating system's
  local data directory, under a hash of the vault path. *Intended.*
- **Persisted state is a cache.** There is no migration code: change the version constant beside a file format when
  the format changes, and the old file is discarded. *Intended.*

### Ranking

- **Scorers are combined by rank, never by raw score.** BM25 is unbounded and tag similarity stops at 1, so their
  scores are not comparable. Reciprocal rank fusion lets a third scorer be added without retuning the first two. The
  fused score orders results and says nothing about absolute relevance. Held by the
  tests beside `RRF`.
- **The index returns results in final order.** Callers do not sort again. *Intended.*
- **Each layer owns one part of search.** `mcp` parses `tag:` and `folder:`, `index` filters, scores and groups, and
  `core` passes the call through. *Intended.*

## Boundaries

- **MCP client.** Tools search and change; resources read by address. A tool schema occupies the model's context for
  the whole session, and reading a known path needs no reasoning. The cost is that a client without resource support
  cannot read a note back. `tests/integration` holds the advertised surface.
- **Vault.** Tarn does not own it. Files can change at any moment, in any program, and while Tarn is not running.
- **Standard streams.** With the stdio transport, stdout carries the protocol. Logs go to stderr.
- **Network.** Retrieval is local. Only the optional `hf-tokenizer` feature downloads anything, and it is off by
  default.
- **Embedding program.** It builds a `TarnCore` from `TarnConfig`, owns the runtime, and calls `start_sync` or drives
  `review_changes`, `listen_changes`, `update_index` and `delete_index` itself.

## Cross-cutting concerns

### Configuration

A config value builds its component through `Buildable`, and the component reports its config through `Configurable`.
Each adapter owns its config type. An enum per module, such as `StorageConfig`, selects the adapter and is what users
deserialise. Constructors take plain arguments, and only `build` unpacks a config. In the binary, `--vault` and
`--index-path` override the environment.

Ports return `impl Future + Send` and are joined by type parameters, `TarnCore<S, I, O, R>`, so a call costs no
allocation. In exchange, a second adapter for a port is a breaking change (issue #43). `Tokenizer` is the exception:
its config builds a `Box<dyn Tokenizer>`, although the index constructs its tokenizers directly (issue #55).

### Errors

Each module defines its own error enum and wraps the ones below it, so a caller can match on a conflict without
knowing every other failure in the crate. At the protocol edge, a domain failure is a **successful** tool call marked
`is_error`, because clients show that text to the model and the model can retry. JSON-RPC errors are for malformed
parameters and for resource reads that fail. The release profile aborts on panic, so a panic ends the server.

### Consistency

Storage is checked on every write. The index follows it: `create`, `write` and `append` change the file and the
tracked revision, and the index catches up when the watcher event arrives. A search straight after a write can miss it
(issue #44). `rename` updates the index itself, because it first needs the old links to find the notes to rewrite.
Applying an event twice is safe, which is why the startup pass and the watcher may report the same change.

### Testing

Unit tests sit beside the code. `tests/local_storage.rs` and `tests/local_storage_observer.rs` exercise the adapters
on a real temporary directory. `tests/integration` starts the compiled binary and talks to it over MCP with the sample
vault in `tests/vault`. CI runs all of them on Linux, macOS and Windows. Ranking quality is measured by `make bench`,
which no CI job runs.

### Observability

The crate logs through `tracing`. A damaged state file or a failed index update is a warning, and the server continues.
There is no metrics or trace export.
