# Limited-Memory Inductive Reasoning Agent

A symbolic AI experiment that learns reusable first-order logic rules from a stream of facts, then uses those rules to answer queries under a fixed memory budget.

The project asks whether a memory-constrained agent can answer more queries by learning general rules instead of retaining every observation. On the included benchmarks, the FOL compression agent answers **1,314 of 1,324 queries correctly (99.2%)**, compared with **130 of 1,324 (9.8%)** for the strongest aggregate baseline at the same per-dataset fact limits.

## The problem

An agent with limited memory cannot retain an unbounded stream of observations. A recency-based system might remember:

```text
greater(3, 2)
greater(4, 3)
greater(5, 4)
```

but still answer `Unknown` when asked about `greater(5, 2)`. This project detects repeated relational structure, learns the transitivity rule

```text
greater(X, Y) AND greater(Y, Z) -> greater(X, Z)
```

and passes that rule to Z3 so the missing relationship can be inferred without storing every possible pair.

The implementation combines incremental rule induction with first-order logic inference: positive observations provide support for candidate rules, negative observations eliminate rules that produce contradictions, and Z3 determines whether a query is true, false, or unknown. Once a rule is learned, facts that can be reconstructed from it no longer need to remain in working memory.

## Results

Every agent receives the same stream, quiz, and fact limit within a dataset. Accuracy is measured against saved quiz answers. Most positive quiz relationships are non-adjacent chain links that do not appear directly in the input stream. These are generated relational datasets designed to isolate transitivity and reflexivity; the results measure performance in that specific setting.

| Dataset | Fact limit | FOL compression | Best baseline |
|---|---:|---:|---:|
| Greater chain (small) | 20 | **100.0%** | 7.7% |
| Greater chain (large) | 52 | **100.0%** | 0.6% |
| Divisibility chain (small) | 10 | **56.5%** | 13.0% |
| Divisibility chain (large) | 47 | **100.0%** | 1.3% |
| Equality chain (small) | 10 | **100.0%** | 76.9% |
| Equality chain (large) | 50 | **100.0%** | 94.3% |
| Mixed predicates (small) | 40 | **100.0%** | 25.3% |
| Mixed predicates (large) | 105 | **100.0%** | 9.8% |
| **Aggregate** | - | **99.2% (1,314/1,324)** | **9.8% (130/1,324)** |

The lower score on the small divisibility dataset exposes a real boundary of the approach: with a fact limit below the 13-item stream length, the learning trace can lose supporting examples before a rule is committed. The repository includes a memory-limit sweep to make this tradeoff visible rather than hiding it.

Raw results are available in [`results/benchmark.csv`](results/benchmark.csv) and [`results/mem_limit_sweep.csv`](results/mem_limit_sweep.csv). The random baseline is stochastic, so its individual results can vary between runs.

## How it works

1. **Observe facts.** Each agent processes the same ordered stream of binary relations.
2. **Generate hypotheses.** For each predicate, the FOL agent instantiates a small universe of Horn-clause templates such as transitivity, reflexivity, and symmetry.
3. **Score and reject rules.** Matching fact patterns add support; rules that imply a known negative fact are eliminated.
4. **Commit a rule.** When the strongest candidate has enough support and its score plateaus, the agent commits one rule for that predicate.
5. **Compress memory.** Positive facts already entailed by committed rules are evicted from working memory.
6. **Answer with Z3.** Facts, negative constraints, and universally quantified rules are translated into a solver. A query is reported as `True`, `False`, or `Unknown` based on entailment.

The working fact store and learning trace are both bounded by the configured `fact_limit`; committed rules have a separate `rule_limit`. This makes the effect of memory pressure explicit and measurable.

## Agents compared

| Agent | Retention and reasoning strategy |
|---|---|
| Simple / Recent | Keeps the most recently observed facts; does not learn rules |
| Random | Evicts a randomly selected fact when memory is full |
| Importance | Retains facts using a connectivity/repetition score |
| **FOL Compression** | Learns Horn-clause rules, removes derivable facts, and performs quantified inference |

All agents implement the same processing and query interface in [`agents/`](agents/), which keeps the benchmark comparison consistent.

## Quick start

### Requirements

- Python 3.11 or newer
- [uv](https://docs.astral.sh/uv/)

Install the locked dependencies:

```bash
uv sync
```

Run an interactive comparison on the default dataset:

```bash
uv run python main.py
```

Choose another saved dataset or print unanswered queries:

```bash
uv run python main.py --stream datasets/mixed_chain_small
uv run python main.py --stream datasets/greater_chain_large --show-unknowns
```

Run the complete benchmark matrix:

```bash
uv run python benchmark.py
```

This evaluates all four agents on all eight datasets and rewrites `results/benchmark.csv`.

## Experiments and visualizations

Run the predefined memory-budget sweep:

```bash
uv run python mem_limit_sweep.py
```

Generate charts from the saved CSV results:

```bash
# Accuracy across all datasets
uv run python graph.py all-datasets

# Accuracy for one dataset
uv run python graph.py hero mixed_chain_small

# Accuracy as the memory budget changes
uv run python graph.py tradeoff greater_chain_large
```

Charts are written to `results/graphs/` as timestamped PNG files.

To regenerate the fixed JSON datasets after changing their parameters:

```bash
uv run python generate_dataset.py
```

This intentionally overwrites the contents of `datasets/`.

## Repository guide

```text
agents/
  base.py              Shared agent interface
  simple.py            Recency baseline
  random.py            Random-eviction baseline
  importance.py        Heuristic-retention baseline
  fol.py               Rule learning and memory compression
facts.py                Fact and Rule data models
logic.py                Z3 encoding and three-valued query answering
universal.py            Candidate Horn-clause templates
data.py                 Dataset generation and serialization
quiz.py                 Evaluation and result reporting
benchmark.py            Full agent-by-dataset experiment matrix
mem_limit_sweep.py      Accuracy-versus-memory experiment
graph.py                CSV-to-PNG visualization CLI
datasets/               Fixed streams and quiz questions
results/                Reproducible benchmark outputs
```

## Current scope

This prototype deliberately keeps the induction problem small enough to inspect:

- relations are binary and datasets are synthetic;
- learned rules come from a predefined template universe rather than unrestricted program synthesis;
- rule commitment uses support and plateau heuristics;
- one rule is committed per predicate; and
- quantified solver cost can grow as memories and rule sets become more complex.

The benchmark shows that the approach works on the patterns it was designed to study. Extending it to noisy observations, unrestricted rule discovery, or real-world knowledge would require a broader induction method and a substantially different evaluation; those capabilities are outside the scope of this project.

## Tech stack

- Python 3.11+
- [Z3](https://github.com/Z3Prover/z3) for quantified logical inference
- Matplotlib for benchmark visualizations
- uv for dependency and environment management

## Project context

Originally developed as a CSC 480 team project by Christian Moran, Yasmin Akkaya, Long, and Dennis Kulik.
