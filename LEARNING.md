# Learning Rust by Building a Vector Database — Step by Step

This repo follows the course **"Vector Database from Scratch"** by Alex Chi Z.
(https://skyzh.github.io/vector-db-from-scratch/), source code Apache-2.0 (see `LICENSE`).

We go one small step at a time. Each step has:
1. **What to run** — exact commands.
2. **What's happening** — the database idea.
3. **Rust you'll learn** — the language concept behind it.
4. **Your turn** — a small thing you do before moving on.

Ticks (✅) mark finished steps.

---

## Repo map

```text
vector-db-starter/      <-- YOUR CODE GOES HERE (contains todo!() placeholders)
  core/                     vectors, metrics, indexes (IVFFlat, NSW, HNSW, PQ)
  datafusion/               SQL integration (Arrow tables + optimizer rule)
vector-db/              <-- finished reference solution. Do NOT peek; the tour runs it.
vendor/datafusion-cli/  <-- the interactive SQL shell (supplied)
xtask/                  <-- test runner: `cargo xtask test day_01::checkpoint_1`
```

`Cargo.toml` at the root is a **workspace**: one `Cargo.lock` and one `target/` folder
shared by several crates (a crate = a Rust package/library). Run any command from the repo root.

---

## Step 0 — Install / check the toolchain

```bash
rustup show          # reads rust-toolchain.toml and installs the pinned stable toolchain
cargo --version
```

**Rust you'll learn:** `cargo` is Rust's build tool and package manager.
- `cargo build` compiles, `cargo run` compiles and runs, `cargo test` runs tests,
  `cargo check` type-checks without producing a binary (fastest — use it constantly).
- `-p <name>` picks one crate in the workspace.

✅ Done.

---

## Step 1 — Product tour: run the finished database (Chapter 00)

### 1a. Launch the SQL shell

```bash
cargo run -p vector-db-from-scratch-datafusion --example sql
```

The first build takes ~3–4 minutes (it compiles DataFusion, a full SQL engine). After that it's instant.
You get a prompt; type SQL ending in `;`. Quit with `\q` or Ctrl-D.

### 1b. Paste these one at a time and read each result

**① Create a table**
```sql
CREATE TABLE points (id BIGINT NOT NULL, payload VARCHAR NOT NULL, embedding REAL[3] NOT NULL);
```
`REAL[3]` = a fixed-size array of three 32-bit floats. That column is our **vector** (an "embedding").

**② Insert 5 vectors**
```sql
INSERT INTO points VALUES
  (1, 'one',   [1.0, 0.0, 0.0]),
  (2, 'two',   [0.9, 0.1, 0.0]),
  (3, 'three', [0.0, 1.0, 0.0]),
  (4, 'four',  [-1.0, 0.0, 0.0]),
  (5, 'five',  [0.0, 0.0, 1.0]);
```

**③ Predict first!** We'll ask for the 3 vectors nearest to `[1, 0, 0]` by *cosine distance*:

```
cosine_distance(a, b) = 1 - (a · b) / (|a| * |b|)
```
- same direction → 0, perpendicular → 1, opposite → 2.

Work it out on paper before you look:

| id | vector         | cosine distance to [1,0,0] |
|----|----------------|----------------------------|
| 1  | [1, 0, 0]      | 0                          |
| 2  | [0.9, 0.1, 0]  | 1 − 0.9/√0.82 ≈ **0.0061** |
| 3  | [0, 1, 0]      | 1                          |
| 4  | [−1, 0, 0]     | 2                          |
| 5  | [0, 0, 1]      | 1                          |

So the answer is 1, 2, and then **a tie** between 3 and 5.

**④ Look at the plan (how the DB will execute it)**
```sql
EXPLAIN SELECT id, payload FROM points ORDER BY cosine_distance(embedding, [1.0, 0.0, 0.0]) LIMIT 3;
```
Physical plan, read bottom-up:
```text
SortExec: TopK(fetch=3)       <- keep the 3 smallest distances
  DataSourceExec: partitions=1 <- read EVERY row of the table
```
This is a **brute-force / exact** search: compute the distance for all rows, keep the top 3.

**⑤ Run it**
```sql
SELECT id, payload FROM points ORDER BY cosine_distance(embedding, [1.0, 0.0, 0.0]) LIMIT 3;
```
→ `1 one`, `2 two`, `3 three` (3 vs. 5 is a tie, so either is legal).

**⑥ Build a vector index**
```sql
CREATE INDEX points_embedding_idx ON points USING ivfflat (embedding);
```
IVFFlat clusters the vectors into groups (here 2) around "centroids". A search only looks
inside the groups whose centroid is closest to the query → much less work on big data,
but potentially **approximate**. (You'll build this yourself on Day 2.)

**⑦ EXPLAIN the *same* query again**
```text
SortExec: TopK(fetch=3)
  VectorIndexScanExec: index=ivf_flat, metric=Cosine, query_dim=3, fetch=Some(3), ordered=false
```
The SQL didn't change, but the **optimizer** swapped the full scan for an index scan.
(You'll write that optimizer rule on Day 1.)

**⑧ Run the SELECT again**: you'll see `Vector index selected: ...` on stderr and the same 3 rows.
It's the same here because this tiny index probes both of its 2 groups, i.e. still looks at all 5 rows.

### 1c. Or run the whole tour in one go

```bash
cargo run -p vector-db-from-scratch-datafusion --example sql <<'SQL'
CREATE TABLE points (id BIGINT NOT NULL, payload VARCHAR NOT NULL, embedding REAL[3] NOT NULL);
INSERT INTO points VALUES (1, 'one', [1.0, 0.0, 0.0]), (2, 'two', [0.9, 0.1, 0.0]), (3, 'three', [0.0, 1.0, 0.0]), (4, 'four', [-1.0, 0.0, 0.0]), (5, 'five', [0.0, 0.0, 1.0]);
EXPLAIN SELECT id, payload FROM points ORDER BY cosine_distance(embedding, [1.0, 0.0, 0.0]) LIMIT 3;
SELECT id, payload FROM points ORDER BY cosine_distance(embedding, [1.0, 0.0, 0.0]) LIMIT 3;
CREATE INDEX points_embedding_idx ON points USING ivfflat (embedding);
EXPLAIN SELECT id, payload FROM points ORDER BY cosine_distance(embedding, [1.0, 0.0, 0.0]) LIMIT 3;
SELECT id, payload FROM points ORDER BY cosine_distance(embedding, [1.0, 0.0, 0.0]) LIMIT 3;
SQL
```

### 1d. Your turn — experiments (no code yet)
1. Add a 6th row `(6, 'six', [2.0, 0.0, 0.0])`. Where does it rank? Why? (Hint: cosine ignores length.)
2. Query `[0.0, 1.0, 0.0]` instead. Predict, then check.
3. Try `ORDER BY cosine_distance(...) DESC`. Does `EXPLAIN` still show the index? It shouldn't: the index
   only knows "nearest first", so the optimizer must fall back to the exact scan. That safety rule is your Day 1 job.
4. Add `WHERE id > 1`. Index or no index? Why might filtering *after* an approximate top-3 give a wrong answer?

---

## Step 2 — Read the code you'll be working in (Rust tour)

Open `vector-db-starter/core/src/metric.rs`. It's fully written. Read it line by line:

```rust
#[derive(Debug, Clone, Copy, PartialEq, Eq)]
pub enum Metric { Euclidean, Cosine, Dot }
```
- `enum` — a type that is exactly one of several variants.
- `#[derive(...)]` — auto-generate trait impls: `Debug` (printable with `{:?}`), `Clone`/`Copy`
  (cheap to duplicate), `PartialEq`/`Eq` (comparable with `==`).
- `pub` — visible outside this module.

```rust
impl Metric {
    pub fn distance(self, left: &[f32], right: &[f32]) -> f32 {
        match self { Self::Euclidean => ..., Self::Cosine => ..., Self::Dot => ... }
    }
}
```
- `impl` — attach methods to a type.
- `&[f32]` — a **slice**: a borrowed view into a run of `f32`s. "Borrowed" means the function
  can read it but doesn't own it. This is the core of Rust's **ownership** model.
- `match` — must handle *every* variant; the compiler checks it.
- `left.iter().zip(right).map(...).sum::<f64>()` — iterator chain: walk both vectors in lockstep,
  multiply pairs, add them up. No index variables, no off-by-one bugs.
- `f64::from(*left)` — `*` dereferences the `&f32` to an `f32`; then widen it to `f64` for accuracy.

Then open `vector-db-starter/core/src/lib.rs` and find:
- `pub enum VectorError { EmptyDataset, DimensionMismatch { expected, actual }, ... }` — errors are just enums.
- `pub type Result<T> = std::result::Result<T, VectorError>;` — Rust has **no exceptions**.
  A function that can fail returns `Ok(value)` or `Err(error)`.
- `pub trait VectorIndex { fn search(&self, query: &[f32], k: usize) -> Result<Vec<Neighbor>>; }` —
  a **trait** is an interface. Flat, IVFFlat, NSW, HNSW and PQ all implement it.

**Your turn:** answer these for yourself (ask me if you're unsure):
1. Why does `distance` take `self` but `search` takes `&self`? (Hint: `Metric` is `Copy`.)
2. What does `?` do in `FlatIndex::try_new(dataset, metric)?` inside `IndexConfig::build`?

---

## Step 3 — Day 1, Checkpoint 1: validate the `Dataset`  ← **YOU ARE HERE**

File: `vector-db-starter/core/src/dataset.rs`. There are three `todo!()`s.

Run the test first and watch it fail (that's expected):
```bash
cargo xtask test day_01::checkpoint_1
```
You'll see `panicked at vector-db-starter/core/src/dataset.rs:13:9` — that's the `todo!()`.

### 3a. `Dataset::try_new(vectors: Vec<Vec<f32>>) -> Result<Self>`

Rules:
- empty `vectors` → `Err(VectorError::EmptyDataset)`
- first row has length 0 → `Err(VectorError::EmptyVector)`
- any row whose length ≠ first row's length → `Err(VectorError::DimensionMismatch { expected, actual })`
- any value that is NaN or ±infinity → `Err(VectorError::NonFiniteValue { vector: row, dimension: col })`
- otherwise → `Ok(Self { vectors: vectors.into(), dimension })`

Rust tools you'll need:
- `vectors.first()` returns `Option<&Vec<f32>>` — `Some(row)` or `None`. Handle with `match` or
  `let Some(first) = vectors.first() else { return Err(...); };`
- `for (row, vector) in vectors.iter().enumerate() { ... }` — loop with an index.
- `value.is_finite()` on an `f32`.
- `vectors.into()` turns `Vec<Vec<f32>>` into `Arc<[Vec<f32>]>`. `Arc` = shared, reference-counted
  pointer, so many indexes can share one dataset without copying it.

Rename the parameter `_vectors` → `vectors` (the leading `_` just silences "unused" warnings).

### 3b. `validate_for_metric(&self, metric: Metric) -> Result<()>`
If `metric == Metric::Cosine`, every row must have non-zero norm, otherwise
`Err(VectorError::ZeroNorm { vector: row })`. Use `Metric::squared_norm(v) == 0.0`.
Return `Ok(())` (`()` is the "nothing" type) when everything's fine.

### 3c. `validate_query(&self, query: &[f32], metric: Metric) -> Result<()>`
- `query.len() != self.dimension` → `DimensionMismatch`
- any non-finite value → `NonFiniteValue { vector: self.len(), dimension: col }`
- cosine and zero norm → `ZeroNorm { vector: self.len() }`

Why `self.len()`? The tests number the query as "the row after the last stored row"
(a 2-row dataset reports the bad query as `vector: 2`). Check `core/tests/indexes.rs` to see it.

> **Tip:** write 3a, run `cargo check -p vector-db-from-scratch-core-starter`, and read the compiler
> errors slowly. Rust's errors usually tell you the exact fix. Then do 3b and 3c, and run the test.

When `cargo xtask test day_01::checkpoint_1` passes → ✅ and tell me; we'll do Checkpoint 2
(building an Arrow table: `MemTable`, `RecordBatch`, `FixedSizeListArray`).

---

## Roadmap

| Step | Course day | You build | Main Rust concepts |
|------|-----------|-----------|--------------------|
| 1    | Tour      | nothing — run it | cargo, workspaces |
| 3–7  | Day 1     | Dataset validation, Arrow table, index attachment, optimizer rule | `Result`/`?`, `Option`, `Arc`, traits, `async`, pattern matching on trees |
| …    | Day 2     | IVFFlat (k-means + inverted lists) | `Vec`, sorting, `BinaryHeap`, seeded RNG |
| …    | Day 3     | NSW graph | graphs as `Vec<Vec<usize>>`, borrowing rules, `HashSet` |
| …    | Day 4     | HNSW | multi-layer structs, generics |
| …    | Day 5     | IVF-PQ | product quantization, lookup tables |
| …    | Day 6     | SIFT1M benchmark | performance, release builds |

Test commands for every day:
```bash
cargo xtask test day_01::checkpoint_1   # one checkpoint
cargo xtask test day_01                 # whole day
cargo xtask test-through day_01         # everything up to and including this day
```
