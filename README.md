# Hard model counting inputs for Ganak research

These are 1,217 inputs that Ganak's `develop` branch does not count within 1 hour. They are meant for research agents that work on [meelgroup/ganak](https://github.com/meelgroup/ganak) in parallel, one target each. This README is the full brief: you need nothing else.

## Goal

Get more of these inputs counted **exactly by Ganak within 1 hour**: one thread, 3.5 GiB of address space, starting from the CNF. A new solve is what counts. Speedups on inputs that are already solved only matter if they don't come at the cost of solves.

## Pick your target

If you were given an agent number N, take target `tN`. Otherwise pick one and say which.

| target | inputs | families (task: count) | related work already in Ganak or in open PRs |
|---|---:|---|---|
| `t01-track5b-complex` | 160 | MCC track 5b, complex weights (wmc: 160) | #177 counts exact rational and complex weights as integers (+4 solves) |
| `t02-quantum` | 96 | quantum circuits (wmc: 86), quantum other (mc: 10) | in develop since #175 |
| `t03-skolem` | 61 | Skolem-function counting (pmc: 38, mc: 14, wmc: 7, pwmc: 2) | none |
| `t04-qbf-qif` | 60 | QBF counting (pmc: 26, pwmc: 2), QIF programs (wmc: 23, pwmc: 7, mc: 2) | none |
| `t05-bayes` | 59 | Bayesian networks (pmc: 20, mc: 19, wmc: 11, pwmc: 9) | none |
| `t06-crypto-bitvector` | 54 | crypto hashes (pmc: 34, mc: 5, pwmc: 2), bit-vector (mc: 13) | #190 solves 1 of these |
| `t07-sat-crafted-ramsey` | 109 | SAT competition (mc: 33, wmc: 5), MaxSAT Ramsey proofs (mc: 33), crafted (mc: 13, wmc: 13, pwmc: 5) | none; develop solves none of the Ramsey inputs |
| `t08-random` | 72 | random graph colouring (pwmc: 18, wmc: 18, pmc: 11, mc: 3), random CSP (mc: 14, wmc: 5) | #190 solves 1 of these |
| `t09-planning-programs` | 145 | circuits, program reliability, conformant planning, SATLIB inductive inference, path analysis | #178 (low treewidth) may cover some |
| `t10-other` | 251 | everything else, for example MCC 2026, subgraph counting, algebra | pick one cluster that shares a structure and say which; #190 solves 4 of these |
| `t11-auction-knapsack` | 96 | auction (pmc: 46, pwmc: 5, wmc: 4), knapsack (pmc: 37, pwmc: 4): pseudo-Boolean constraints encoded as CNF | #187 counts these encodings directly and solves 20 more than develop; #188. See the note below |
| `t12-nn` | 54 | binarised neural networks: trojan (42), two-block fairness (12) | #172 (in develop) solves the other NN inputs; #193. See the note below |

Notes on what is already known:
- **t11:** with #187, the remaining timeouts pass its shape test but run out of work budget. Its left-to-right pass over the constraint keeps 8–20 million states per layer, and tripling the budget didn't help. Solving them probably needs a better variable order or a tree-shaped decomposition. Base your work on #187 (`gh pr checkout 187`).
- **t12:** Three earlier research rounds found no new solve. An exact sweep over the input space and summing over second-layer activation patterns both need far more than 3.5 GiB (lower bounds of 79 billion to 4 trillion states). Certifying parts of the input space on one trojan network reached 58% coverage at a falling rate, and needed hand-made choices for that network. Don't repeat these. For t12, `develop_1h` is #172's result on our server ("not run" means we didn't run it), and a separate local run of develop solved none of the 54. Base your work on #193 (`git fetch origin pull/193/head`).
- Inputs where most of the search is wasted in UNSAT branches are #190's topic. They are still in the other targets, so check #190 before working on such an input.

Read the PRs named in your row before you start, so you don't redo them. The other open PRs are #182 (cache eviction), #183 (tree decomposition orders) and #192 (Arjun extend).

## Downloads

Each download link below is a release file of this repository: `https://github.com/chris-ai1/ganak-hard-inputs/releases/download/v1/<name>`.

- `hard_inputs.csv` has one row per input. Columns:
  - `id`, `target`, `family`;
  - `task`: `mc`, `pmc`, `wmc` or `pwmc`, where p means projected and w means weighted;
  - `nvars`, `nclauses`;
  - `nshow`: the number of projection variables;
  - `nweights`, `complex`: the number of weights, and whether they are complex;
  - `source`, `original_path`: the public source and the path inside its archive;
  - `develop_1h`: develop's result at 1 h (timeout, oom or error);
  - `file`: the path inside the target's tar.
- `tNN-*.tar` holds that target's inputs as `tNN-*/<id>.cnf.xz`. The tars are 4–250 MB each, and `SHA256SUMS` has their checksums.
- The files use the MCC 2024 format (`c p show`, `c p weight`). Their clauses are sorted, which doesn't change the count. The original files are in the sources listed below, at `original_path`.

The `develop_1h` results come from a slightly older develop (f880, with the original clause order). Current develop may solve a few of these inputs now. Check your target's inputs with current develop first.

## Code and how we run it

- **Base:** `develop` at `c5445a80` (`git clone https://github.com/meelgroup/ganak`). Build as in `BUILDING.md`; `.github/workflows/build.yml` shows a working build. If you build on an open PR, name it and its head commit.
- **The command we benchmark with:**
  ```
  ganak --mode M --threads 1 --seed 0 --prob 0 --verb 1 <file>
  ```
  `M` is 0 for mc and pmc, 1 for wmc and pwmc, and 2 for complex weights. Memory is capped with `prlimit --as=3758096384` (3.5 GiB).
- **Benchmark machine:** an AMD EPYC 7502P (Zen 2), with **no AVX-512**. Code must build and run with AVX2 or plain C++. We run every delivered version there at 1 h against develop. You can't reach that machine, and you don't need to.

## Rules

- **Feasibility first.** Before you build anything:
  - find what blocks develop on your target, for example from statistics, treewidth, the time spent in preprocessing against the search, or cache behaviour;
  - estimate the work your method needs on a few inputs, in machine-independent units;
  - drop the idea if the estimate doesn't fit 1 h and 3.5 GiB.

  A negative result with a bound is a valid outcome.
- **Work units only:** any limit or budget you add must count work (decisions, conflicts, propagations, word operations), never wall-clock time, so that runs are reproducible.
- **No hand-tuning per input.** Ganak must decide everything from the input itself. A method that works only with parameters chosen for one input doesn't count.
- **Exactness:**
  - CTest must pass.
  - Add a brute-force fuzzer for your new code path, as in `scripts/fuzz_*.py` or `tests/project_order.cpp`.
  - Develop has no reference count for these inputs, so cross-check every new solve with a second method. Either run Ganak with another search order, such as `--td 0`, or use another exact counter (d4, GPMC, SharpSAT-TD).
  - Shuffling clauses or literals, or renumbering variables, must not change the count.
- **No cost on solved inputs:** show that your change doesn't slow down inputs develop already solves. Name the ones you checked. A fixed overhead of about 1 s is fine.

## Deliverable

Send a single zip with:
1. `patch/`: a `git format-patch` series against the stated base commit. It may touch only `src/`, `tests/`, `scripts/` and the build files. Leave out lab scripts, logs and data.
2. `REPORT.md`, at most two pages:
   - what blocks develop on your target;
   - your method;
   - what you tried and dropped, and why;
   - the cost on solved inputs;
   - your machine.
3. `results.csv` with the columns `id,status,wall_s,count,decisions,conflicts,cross_check`. Include one row for every input of your target that you ran, solved or not.

**No merging.** We benchmark every delivered version and open the PR ourselves.

## Sources and licences

All inputs come from public collections. Credit them, and see each source for its licence:
- the Model Counting Competition archives 2020–2026 ([mccompetition.org](https://mccompetition.org/past_iterations.html), with records on Zenodo);
- Model Counting in the Wild (Zenodo 13284883);
- ADDMC benchmarks;
- the ApproxMC benchmarks (Zenodo 10449477);
- Tractables/cnfs;
- counterSharp (Zenodo 5984174);
- one input from an attacker-control benchmark set (2025).

`source` and `original_path` in `hard_inputs.csv` give each input's origin.
