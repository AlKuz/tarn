# Contributing

## Branches, commits and pull requests

One vocabulary covers all three. Pull requests are squash-merged, and the title should become the commit subject.

```text
Branch    <type>/<kebab-slug>              feat/content-search-tool
Commit    <type>[(scope)][!]: <subject>    feat: server tracked revisions
PR title  the same grammar as the commit
```

The subject starts with a lowercase letter. CI checks the title of every pull request (`pr-title.yml`) and every commit
that reaches `main` (`commitlint.yml`). The branch name is not checked.

Take the first type that matches:

| Type | Use when | Release |
|---|---|---|
| `feat` | a user of the binary or the crate gains a capability | minor |
| `fix` | it was already meant to behave that way | patch |
| `docs` | documentation only | none |
| `test` | tests only | none |
| `ci` | workflows and release configuration | none |
| `perf` | measurably faster, same behaviour | patch |
| `refactor` | same behaviour, different structure | none |
| `chore` | none of the above | none |

`!` before the colon marks a breaking change and releases a **major** version. At 0.x that means 1.0.0, so agree on it
before merging. Use `!` rather than a `BREAKING CHANGE:` footer.

On a pull request with a single commit, GitHub proposes that commit's subject instead of the title (issue #59). Check
the subject in the merge dialog: a wrong type there means no release, and nothing reports it.

## Before opening a pull request

- `make ci` exits 0. It needs a stable Rust toolchain with `rustfmt` and `clippy`. CI runs the same checks and repeats
  the tests and the release build on Linux, macOS and Windows.
- After a change to `scripts/bench`, the Python checks in `AGENTS.md` § *Commands* pass. CI does not run them.
- After a change to tokenizing, scoring or filtering, compare `make bench` before and after, and put both results in
  the pull request.
- The documents the change made stale are updated in the same pull request.

## Releasing

Releases are automated. Do not edit the version or create a tag.

1. Each push to `main` makes release-please open or update a release pull request with the next version and the
   changelog.
2. Merging that pull request tags the version and creates the GitHub release.
3. `release.yml` builds the binaries for macOS, Linux and Windows and attaches them with their checksums.

If the binaries are missing from a release, run the *Release* workflow by hand and give it the tag.

## Keeping the documents current

Each fact lives in one document. Update it in the pull request that made it stale.

| The change | Update |
|---|---|
| a make target, a development tool | `AGENTS.md` § *Commands* |
| installation, a supported platform, how the server is started | `README.md` |
| a module, a boundary, an invariant, a cross-cutting concern | `ARCHITECTURE.md` |
| a rule only agents need, a decision opened or settled | `AGENTS.md` |
| a development rule: commits, checks, releases, this table | `CONTRIBUTING.md` |
| a benchmark stage, dataset, setting or metric | `scripts/bench/README.md` |
| `CLAUDE.md` | never: it holds only the import of `AGENTS.md` |

A known defect is an issue labelled `tech-debt`, not a paragraph. Read `ARCHITECTURE.md` against the code twice a year,
because it drifts without any single change being to blame.
