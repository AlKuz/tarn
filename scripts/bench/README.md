# Retrieval evaluation

How Tarn's retrieval quality is measured: which datasets, by what method, and what each number means.

Scope is **retrieval only**. No answer generation, no LLM judge. An answer's quality is a product of
retrieval *and* the answering model, so with generation in the loop a ranking regression and a prompt
change are indistinguishable in the score — and there is no canonical answering model to standardise
on, which would make results incomparable across runs anyway. See
[Extending to full RAG](#extending-to-full-rag-evaluation) for the deferred stage.

## Running it

Requires [uv](https://docs.astral.sh/uv/). `make bench` downloads a corpus, converts it into a vault, builds the release
binary, queries it over MCP/stdio and scores the hits.

```bash
make bench                      # Full run on scifact: download, index, search, score, report
make bench cmd=list             # The ten-dataset catalogue with tiers and sizes
```

### Choosing datasets

`dataset` takes one name, several, or `all`.

```bash
make bench dataset=nfcorpus                      # One corpus
make bench dataset="scifact nfcorpus arguana"    # Several
make bench dataset=all                           # The whole catalogue
```

`make bench cmd=list` prints the catalogue with sizes. `dataset=all` will not complete today, because cold
indexing is O(N²) in vault size; [Datasets](#datasets) says which corpora finish.

A multi-dataset run does the whole pipeline per dataset rather than each stage across all of them, so an
interrupted batch still leaves complete, scored results for what it finished. One dataset failing does not
abort the rest — the failures are collected, reported at the end, and the exit code is non-zero.

### Configuration

These are the knobs that change what search returns. Runs are grouped by exactly this set, so changing one
and re-running produces a side-by-side comparison in the version report rather than overwriting the previous
number.

| Variable | Default | What it does |
|---|---|---|
| `FEATURES` | `stemming` | Cargo features the release binary is built with. Keep `stemming` in the list: the crate does not compile without it. |
| `TOP_K` | `100` | Sections requested per query. Tarn's own default is 20, which is too shallow to fill a k=100 cutoff. Caps sections *before* they are grouped into notes. |
| `TOKEN_LIMIT` | *(unset)* | Cumulative token budget over the returned sections, applied after `TOP_K`. Unset means no budget. Set it to measure what a context budget costs in recall. |
| `SCORE_THRESHOLD` | `0.0` | Minimum fused score. Measured on the reciprocal-rank scale, which caps near `0.0328` — despite the tool describing it as 0.0–1.0. Anything higher returns nothing. |
| `COLD` | *(unset)* | Non-empty rebuilds the index from scratch instead of reusing persisted state. Off by default because rebuilding costs minutes and the ranking metrics are identical either way. |

```bash
make bench TOP_K=20                      # What Tarn's own default costs in recall
make bench TOKEN_LIMIT=4000              # What a context budget costs
make bench COLD=1                        # Rebuild the index from scratch
```

Each of those lands as a new row in the version report's comparison table, best nDCG@10 first.

`FEATURES` is passed to `cargo build`, so a full `make bench` run measures what it claims. The `cmd=search`
stage does not rebuild, so there `FEATURES` only labels the manifest — build first if you change it.

Results land in `target/benchmarks/`:

```text
report.md                        # entry point: most recent run per dataset, a row per version
<version>/
  report.md                      # one version in full: configurations compared, history, detail
  runs/<run-id>/                 # raw artifacts, with a manifest pinning build, features, corpus
  state/<features>/<dataset>/    # the index tarn persisted, keyed so builds cannot share one
```

Version is the top-level partition: everything a build produced sits together, with its report at the top.
Within a version, runs are grouped by configuration, so `TOP_K=20` against `TOP_K=100` is a table rather than
an archaeology exercise. Index state is keyed by version and features too, so two builds can never share one
index — Tarn records nothing about what built an index, so a shared directory would silently reuse a stale
one. Datasets are downloaded into `data/`. Both trees are gitignored.

### Individual stages

For iterating without re-running the pipeline. Each honours `dataset` and the configuration variables above.

```bash
make bench cmd=setup            # Install the Python dependencies (uv) only
make bench cmd=download         # Fetch the corpus
make bench cmd=adapt            # Build the vault and eval manifest
make bench cmd=search           # Query the binary
make bench cmd=score            # nDCG, Recall, Precision, MRR, MAP
make bench cmd=ragas            # Text-level cross-check
make bench cmd=report           # Rebuild report.md from existing runs
make bench cmd=clean            # Remove data/ and target/benchmarks/
```

`download` and `adapt` skip a dataset they have already prepared, so repeating a run costs nothing
for the corpus. To rebuild one dataset, delete `data/vault/<name>` or `data/eval/<name>`.

`make clean` runs `cargo clean` and so removes benchmark history along
with `target/` — use `make bench cmd=clean` when you mean the bench.

## Datasets

All ten are in [BEIR](https://github.com/beir-cellar/beir)'s uniform format
(`corpus.jsonl` / `queries.jsonl` / `qrels/<split>.tsv`). That uniformity is why one download script
and one adapter cover every one of them, and why adding another dataset is adding its name to
`CATALOGUE` rather than writing code.

They are grouped into three tiers by corpus size. The tier is not something you pass to `make bench`
— it is a guide for choosing names, because size is what decides whether a run finishes at all.

| Tier | Use for | Datasets | Corpus | Cold index |
|---|---|---|---|---|
| A — smoke | fast local iteration | `nfcorpus` `scifact` `arguana` `scidocs` | 3.6k – 25.7k | 3 min – 2 hrs |
| B — everyday | the number you watch day to day | `fiqa` `trec-covid` `quora` | 57k – 523k | hours |
| C — scale | stresses index size and query latency | `nq` `hotpotqa` `msmarco` | 2.7M – 8.8M | not feasible |

Those times are not a hardware limit, and they are the reason the tiers matter — see
[Tiers B and C](#tiers-b-and-c-are-not-currently-reachable) below.

| Dataset | Domain | Corpus | Test queries | Relevance | License |
|---|---|---|---|---|---|
| **scifact** | scientific claim verification | 5,183 | 300 | binary | CC BY-NC 2.0 |
| **nfcorpus** | nutrition / medical | 3,633 | 323 | graded 0–2 | public |
| **arguana** | counterargument retrieval, paraphrase-heavy | 8,674 | 1,406 | binary | CC BY 4.0 |
| **scidocs** | citation prediction as retrieval | 25,657 | 1,000 | binary | CC BY 4.0 |
| **fiqa** | financial opinion QA (StackExchange) | 57,638 | 648 | binary | CC BY-SA |
| **trec-covid** | biomedical (CORD-19), deep pooled judgments | 171,332 | 50 | graded 0–2 | mixed, mostly free use |
| **quora** | duplicate question retrieval | 522,931 | 10,000 | binary | Quora ToS, non-commercial |
| **nq** | Wikipedia open-domain QA | 2,681,468 | 3,452 | binary | Apache 2.0 |
| **hotpotqa** | multi-hop QA (2+ supporting docs per query) | 5,233,329 | 7,405 | binary | CC BY-SA 4.0 |
| **msmarco** | passage ranking, the industry-standard benchmark | 8,841,823 | 6,980 (dev) | binary, shallow | MS MARCO research-use |

**Why these.** They are plain short-text passages, so they convert cleanly to one note per document
with no chunking decision to get wrong (see [Chunking granularity](#chunking-granularity)); they are
standard enough that a score is externally comparable; and together they cover the query shapes that
matter for an agent-facing engine — factual QA (nfcorpus, nq), claim verification (scifact), semantic
paraphrase where lexical ranking typically struggles (arguana, a useful gap indicator once a vector
retriever exists), near-duplicate matching (quora), and multi-hop (hotpotqa, largely wasted on a
lexical-only baseline today but worth having wired for the graph layer later).

**Start with scifact.** Small, tightly curated, and the dataset most BEIR-baseline papers report
first — so an external number exists to check yourself against. BM25 there is widely reported at
nDCG@10 ≈ 0.665.

### Tiers B and C are not currently reachable

Cold indexing is **O(N²)** in vault size, because `InMemoryIndex::update` re-serialises all four
state files on every note. Measured: scifact's 5,183 notes take five and a half minutes. scidocs, at
five times the size, takes upwards of two hours; fiqa is eleven times larger again and msmarco
seventeen hundred times.

So a realistic tier-A run is three of its four corpora:

```bash
make bench dataset="nfcorpus scifact arguana"
```

This is a prerequisite to fix, not a parameter to tune. Until it is, the bench measures the ceiling
rather than pretending it is not there.

**English only.** There is a single global analysis chain, so a mixed-language corpus would silently
mis-score. Everything in the table above is English.

## Evaluation methodology

### The pipeline

Datasets are inputs and live in `data/`; everything a run produces lives in `target/benchmarks/`.
Both are gitignored.

| Stage | Reads | Writes |
|---|---|---|
| `download_beir.py` | the BEIR archive | `data/raw/<name>/` |
| `beir_to_tarn.py` | `data/raw/<name>/` | `data/vault/<name>/*.md`, `data/eval/<name>/` |
| `run_search.py` | the vault, via the **binary** | `runs/<run-id>/{manifest.json, run.jsonl}` |
| `evaluate.py` | `run.jsonl` + qrels | `runs/<run-id>/metrics.json` |
| `evaluate_ragas.py` | `run.jsonl` + retrieved text | `runs/<run-id>/ragas_metrics.json` |
| `report.py` | every run | `report.md` + `<version>/report.md` |

`mcp_client.py` (a minimal MCP stdio client), `paths.py` and `provenance.py` are shared, not stages.

One run never overwrites another: each gets `runs/<UTC timestamp>-<dataset>-<tarn commit>/`.

**The two input stages skip work they have already done**, so re-running the pipeline measures the
binary rather than rebuilding the corpus underneath it. `download_beir.py` skips a dataset already in
`data/raw/`; `beir_to_tarn.py` skips one whose vault and eval manifest are both complete — it keys on
`checksums.json`, which it writes last, so an interrupted adapt is redone rather than trusted. Delete
`data/vault/<name>` or `data/eval/<name>` to rebuild just that dataset, or `make bench cmd=clean` to
remove `data/` and `target/benchmarks/` entirely. A rebuild clears the vault first: a corpus re-cut
into fewer notes must not leave the notes it dropped behind for Tarn to index.

### Queries go through the real binary

`run_search.py` spawns the shipped `tarn-mcp` and speaks MCP over stdio, exactly as an agent does. It
does not call `TarnCore::search`. Everything between that function and a `tools/call` is part of
retrieval quality — `SearchQuery::parse` turning `tag:` and `folder:` prefixes into hard filters, the
`limit` that caps sections before grouping, the RRF-scaled `score_threshold`, the note grouping
itself — and a library-level bench would score a path no client takes.

Five choices in how queries are issued, each of which would corrupt the result if made differently:

**No settle-time sleep, and there must not be one.** Tarn attaches the stdio transport only after
`start_sync`'s synchronous review pass completes, so a successful `initialize` response *is* the
index-ready signal. The harness times the handshake rather than sleeping through it, then asserts
readiness by comparing `tarn://vault/info`'s `note_count` — which reports *indexed* counts, not
storage counts — against the corpus size. A partial index otherwise scores near-zero on everything
and reads like a regression in Tarn.

**`limit` is 100, not Tarn's default of 20.** It caps sections *before* they are grouped into notes,
so notes returned ≤ limit. The default would silently cap scoring below the k=100 cutoff.

**`score_threshold` stays at 0.0.** It is compared against the fused reciprocal-rank score (k=60),
not a 0–1 relevance scale as the parameter description claims. Each contributing ranking pipeline can
add at most `1/(60+1)` ≈ 0.0164. Any "sensible" threshold returns nothing at all.

**The generated `# {title}` heading is load-bearing.** Tarn indexes sections delimited by headings,
so a BEIR document with an empty title would produce a note with no heading. The adapter falls back
to the doc id, which guarantees one section per note.

**These corpora exercise BM25 alone, not the hybrid.** BEIR documents carry no tags, and the
adapter invents none, so `tarn://vault/info` reports a `tag_count` of 0 and the tag-similarity scorer
contributes nothing. RRF still runs, but it fuses a single list: measured on nfcorpus, every
top-ranked result scores exactly `1/61` = 0.01639, the one-pipeline maximum. Read every number here
as a measurement of lexical ranking. Tarn's tag scorer needs a tagged corpus to say anything about,
and none of the ten datasets is one.

**Only judged queries are issued.** BEIR ships every split's queries in one file — scifact has 1,109,
of which 300 are judged in `test`. An unjudged query cannot be scored, so issuing it is pure cost and
inflates an "unjudged" count that reads like a plumbing bug.

Tarn's returned order is preserved throughout. The index returns pre-sorted results, so re-sorting
would measure the harness rather than the engine.

### How results are organised

Reports are split by Tarn version, and within a version by configuration.

```text
target/benchmarks/
  report.md                        entry point: most recent run per dataset, a row per version
  0.9.1/
    report.md                      one version in full: configurations, history, per-run detail
    runs/<run-id>/                 the raw artifacts every report is derived from
    state/<features>/<dataset>/    the index tarn persisted, and the binary it was built by
```

Index state is keyed by version **and** cargo features because Tarn records neither in what it
persists — its `IndexMeta` carries a note count and a timestamp, nothing identifying the build or the
tokenizer. Point two builds at one `--index-path` and the second reloads the first's index, finds no
file changes, and skips reindexing. With a features difference that is not merely stale but wrong: a
stemmed BM25 index answering naively-tokenized queries. Separate directories make it
unrepresentable rather than detectable.

Splitting by version is what keeps the files bounded. Runs accumulate for as long as the bench is
used, and a single file holding all of them grows until nobody opens it. A version report covers one
version and then stops changing — which is also the unit anyone actually compares, since a score is
only meaningful next to the build that produced it.

Within a version, runs are grouped by **configuration**: the cargo features and the search parameters
(`limit`, `token_limit`, `score_threshold`, `rendered`) — the things that change what comes back.
Holding the version fixed and varying one of them is how a tuning question gets answered. Does a
larger `limit` buy recall, and at what latency? What does a token
budget cost in nDCG? Each dataset gets a table with one row per configuration, best nDCG@10 first,
and the history table records which configuration produced each run.

A worked example: running scifact at Tarn's default `limit=20` alongside the harness default of 100
leaves nDCG@10 identical at 0.6618 but drops Recall@100 from 0.9014 to 0.8385 — a configuration
simply cannot fill a cutoff deeper than the number of results it asked for.

The summary tables show the **most recent** run, not the best one, so they name the configuration
that produced it. Otherwise a deliberately degraded experiment would read as Tarn's headline number.

### Reproducibility

Every run writes `manifest.json` before scoring. A metrics table without provenance is a number
nobody can defend: when nDCG@10 moves, the manifest is what distinguishes "Tarn's ranking changed"
from "the binary was built without `stemming`" from "upstream re-cut the corpus".

| Pinned | Why |
|---|---|
| `tarn.version` | from `Cargo.toml` — see the note below |
| `tarn.commit`, `dirty` | a version alone cannot separate two builds of 0.9.1 |
| `tarn.features`, `profile` | `stemming` changes tokenization and therefore every BM25 score |
| `dataset.sha256` | BEIR ships no upstream version, so content **is** the version |
| `params` | `limit` and `score_threshold` change what comes back at all |
| `harness`, `machine` | latency figures are meaningless without them |
| `timing.index_ready_seconds` + `cold_start` | a warm start reloads JSON, a cold one builds the index; orders of magnitude apart, so the number is always tagged |

`report.py` marks any history row whose dataset fingerprint differs from the latest, rather than
letting a re-cut corpus read as a regression in Tarn.

> **`serverInfo` is not Tarn's identity.** The obvious version source would be the initialize
> handshake, but rmcp fills it with `Implementation::from_build_env()`, which resolves `CARGO_PKG_*`
> at *rmcp's* compile time — so Tarn advertises itself as `rmcp 1.2.0`. The manifest reads
> `Cargo.toml` instead and keeps the advertised value under `tarn.server_info`, because it is what a
> real MCP client sees.

## Metrics

Computed by `pytrec_eval` — the standard TREC evaluation tool — at k = 5, 10, 20, 100. That is BEIR's
own reporting convention, so scores are comparable to published baselines, at k=10 in particular.

**Recall@k** — the fraction of *all* relevant documents that appear in the top k. The metric that
matters most for an engine feeding an agent's context window: a document the agent never sees cannot
help it, however good the agent's reasoning. Low recall@100 means the document is not findable; high
recall@100 with low recall@10 means it is findable but not ranked.

**Precision@k** — the fraction of the top k that are actually relevant. The noise metric: every
irrelevant section in the top k either crowds out a relevant one or burns context budget for nothing.
Precision and recall trade off against each other by construction, which is why the two composite
metrics below exist.

**MRR (Mean Reciprocal Rank)** — 1/rank of the first relevant result, averaged over queries. Answers
"how far down before the first right answer". Most meaningful where a query has one clearly-correct
document, which is why it is the headline for msmarco specifically (its qrels are built that way) and
less informative for scifact or hotpotqa, where several documents are genuinely relevant.

**nDCG@k (normalised Discounted Cumulative Gain)** — rewards relevant results the closer they sit to
rank 1, and where relevance is graded rather than binary (nfcorpus, trec-covid) additionally rewards
a highly-relevant document over a marginal one at the same rank. The single number to watch if you
watch only one: the most information-dense of the five, and what BEIR leaderboards headline.

**MAP@k (Mean Average Precision)** — averages precision at every rank a relevant document appears,
then averages over queries. Where nDCG cares about getting the *first* good result near the top, MAP
rewards ranking *many* good results well — the complementary view for datasets with several valid
supporting documents per query (scifact, hotpotqa).

### What retrieval costs

Ranking quality is half the question. These are the other half, and they are recorded on every run.

**Indexing**, in the run manifest: `notes_indexed` and `tag_count` (read from `tarn://vault/info`, so
they are index counts rather than a directory listing), `state_bytes` with a per-file breakdown,
`state_bytes_per_note`, and `notes_per_second`.

That last one is recorded for **cold starts only**. On a warm start the handshake measures
deserialising the persisted files, and dividing note count by that would report an indexing rate the
indexer never achieved.

Measured on nfcorpus: 3,633 notes in 235 s — 15 notes/s — producing 58.5 MB of state, about 17 KB
per note, of which `bm25.json` is 97%.

**Retrieval**, in `metrics.json`: `tokens_per_query` (mean, p50, p95), `notes_per_query`,
`sections_per_query`, and `queries_per_second`.

`tokens_per_query` is the one to watch. Tarn indexes sections so an agent can read a passage instead
of a file, and this is the number that says whether that pays off — it is context window spent, per
search, before the agent has reasoned about anything. At `TOP_K=100` on nfcorpus it is 17,532 tokens.
`TOKEN_LIMIT` exists to bound it, and the configuration table puts the two halves of that trade side
by side: what a budget saves in tokens against what it costs in recall.

**Not measured: the number of indexed sections.** `VaultInfo` exposes a note count and a tag count
only, and `Index::count()` is never surfaced over MCP. Reading `sections.json` directly would tie the
bench to Tarn's on-disk format for one number, which is not worth it.

### Two scorers, two views of one run

`evaluate_ragas.py` imports `parse_hits` from `evaluate.py`, so both read the same hit list from the
same search. They are layered, not alternatives.

| | `pytrec_eval` | ragas `NonLLM*` context metrics |
|---|---|---|
| Compares | `doc_id` against BEIR qrels | retrieved *text* against reference *text* |
| Ground truth | human relevance judgments | text of the qrel-relevant documents |
| Exactness | exact | approximate — rapidfuzz distance at a 0.5 threshold |
| Needs an LLM | no | no — that is what `NonLLM` means |
| Catches | wrong documents, bad ranking | right document, **wrong or unreachable section** |

The second view exists because Tarn indexes **sections**, not notes. A hit is a section, mapped back
to its parent note's doc id to score against document-level qrels. If Tarn returns the right note but
the wrong section of it, `pytrec_eval` records a perfect hit — the doc id matched. That failure is
invisible to it by construction.

The retrieved side is fetched from the running server via `resources/read`, not from disk. Reading
local files for both sides would compare files to files and measure nothing about Tarn. The
*reference* side does come from the vault, because it is ground truth and must not depend on Tarn.
Sections that will not dereference are counted and reported rather than silently dropped, since they
depress these scores while leaving the doc-id metrics untouched.

Read ragas's numbers as a signal, not a verdict: a string-distance approximation standing next to an
exact measurement.

### Chunking granularity

BEIR passages are short enough that each becomes one note with one section, so document-level qrels
line up with Tarn's hits directly. A long-document dataset — full Wikipedia articles with headings,
say — would need `evaluate.py` taught to roll section-level hits up to their parent document before
scoring. That is also the point at which the text-level cross-check stops being a tripwire and starts
being a measurement.

## Extending to full RAG evaluation

Once Tarn's retrieved sections are handed to an answering model, `run.jsonl` extends into a
ragas-standard evaluation dataset (`user_input`, `retrieved_contexts`, `response`) by adding one
stage that records the model's answer. That unlocks ragas's LLM-judged metrics — `Faithfulness`,
`AnswerRelevancy`, `LLMContextPrecisionWithReference`. Premature until then, for the reason at the
top: generation quality would confound the retrieval quality this exists to isolate.
