# AGENTS.md

Tarn is a library first. Judge a change by what a program embedding the `tarn` crate receives, then by what the
`tarn-mcp` binary does with it.

## Rules for agents

- **Plan before changing code, and wait for approval.** If the approved plan turns out not to fit, stop and plan again
  instead of improvising.
- **Read the matching section of `ARCHITECTURE.md` before a structural change**, and the `tech-debt` issues for the
  area before assuming something works.
- **Use the `make` targets.** Call `cargo` directly only to run a single test.
- **Do not update the index after a write.** The watcher does it. `rename` is the one exception, and
  `ARCHITECTURE.md` § *Consistency* says why.
- **Constructors take concrete arguments, never a config struct.** Unpack the config in `Buildable::build`.
- **Put a new adapter behind a cargo feature in this crate**, not in a new crate.
- **Match the mechanism to the problem.** No router, queue or wrapper type where a `match` or an ordering is enough.
- **Fix every failing check**, including one that failed before the change.
- **Do not edit `CHANGELOG.md` or the version in `Cargo.toml`.** The release tool writes both.

## Commands

```bash
make build                              # debug build; cmd=release, cmd=check
make test                               # every test; cmd=unit, cmd=integration, cmd=verbose
cargo test <test_name> -- --nocapture   # one test
make test cmd=coverage                  # HTML report, needs cargo-llvm-cov
make lint                               # rustfmt check and clippy; cmd=fix repairs
make ci                                 # lint, tests and release build; cmd=quick skips the format check and release build
make bench                              # retrieval quality on scifact, needs uv; takes minutes
make help                               # every target
```

After a change under `scripts/bench`:

```bash
uv run mypy
uvx ruff check scripts/bench/
uvx ruff format scripts/bench/
```

## How to read the project

| Question | Where |
|---|---|
| Which module owns a concern, what must hold | `ARCHITECTURE.md` |
| What an agent can call, with which parameters | `src/mcp/tools.rs`, `src/mcp/types/requests.rs`; resources in `src/mcp/mod.rs` |
| What the library can do | the public methods of `TarnCore` |
| How a query becomes results | `SearchQuery::parse`, then `InMemoryIndex::search` |
| How a file change reaches the index | `mcp::sync::start_sync` |
| What is known to be broken | `gh issue list --label tech-debt` |
| How retrieval is measured | `scripts/bench/README.md` |

Navigate by symbol, with the language server's definitions and references, rather than opening files in turn.

## Open decisions — ask, do not decide

- Generic ports or `dyn` ports, which decides how a second adapter is added (#43).
- Whether reading a note also needs a tool, for clients that do not support resources.
- Whether the separate tag scorer earns its place. The benchmark corpora carry no tags, so nothing measures it yet.
- What scale `score_threshold` uses. Today it is the fused rank score, which never exceeds about 0.033 (#50).
- Whether the link graph (#54) and the access lists (#53) become reachable from MCP.

## Before finishing a task

- `make ci` exits 0.
- The documents the change made stale are updated in the same branch (`CONTRIBUTING.md` § *Keeping the documents
  current*).
