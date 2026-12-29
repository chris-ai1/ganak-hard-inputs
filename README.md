# Hard model counting inputs for Ganak research: round 2

These are 1,217 inputs that Ganak's `develop` branch does not count within 1 hour. They are meant for research agents that work on [meelgroup/ganak](https://github.com/meelgroup/ganak) in parallel. This README is the full brief: you need nothing else.

**Round 1 is closed.** Its brief, feedback and outcome are in [rounds/round-1](rounds/round-1/SUMMARY.md). Read the summary before you start: it says what worked, what didn't, and which inputs are taken.

## Goal

Get more of these inputs counted **exactly by Ganak within 1 hour**: one thread, 3.5 GiB of address space, starting from the CNF. In this round we also care about **how** an input is solved. A general method that solves 10 inputs is worth more than a fitted one that solves 30.

## Where things stand

[`status.csv`](status.csv) has one row per input, with columns `id,target,status,prs,best_s`. `status` is one of:
- `develop`: develop c5445a80 solves it;
- `confirmed`: an open PR solves it on our benchmark server;
- `claimed`: an open PR claims it, but our server run is still in progress;
- `open`: nobody solves it.

**Work only on `open` inputs.** Treat `claimed` inputs as taken unless we tell you otherwise.

| target | inputs | open | PRs that already work on it (head) |
|---|---:|---:|---|
| `t01-track5b-complex` | 160 | 92 | #177 (`f46b6813`), #199 (`a1311c33`) |
| `t02-quantum` | 96 | 66 | #198 (`0c6c65ac`), #178 (`188f2580`) |
| `t03-skolem` | 61 | 40 | #194 (`3c760293`) |
| `t04-qbf-qif` | 60 | 32 | #197 (`c4c6e560`) |
| `t05-bayes` | 59 | 43 | #195 (`7ffe1f2e`) |
| `t06-crypto-bitvector` | 54 | 52 | #190 (`63eee214`) |
| `t07-sat-crafted-ramsey` | 109 | 96 | #196 (`2d0fa92c`) |
| `t08-random` | 72 | 27 | #197 (`c4c6e560`) |
| `t09-planning-programs` | 145 | 109 | #197, #190, #192 (`f732047d`) |
| `t10-other` | 251 | 241 | #182 (`13073dd5`), #183 (`3034047e`), #190 |
| `t11-auction-knapsack` | 96 | 65 | #187 (`8aa44489`), #200 (`ab95eed2`), #188 (`c30f7db0`) |
| `t12-nn` | 54 | 54 | #193 (`50081bfb`); closed for now, see below |

## Tasks for this round

If you were given a task letter, take it. Otherwise pick one and say which.

**A. Open territory: new structures in the big open groups.**
- **A1:** `t10-other` (241 open). Cluster the inputs by structure, not by file name, and pick the largest cluster that develop fails on for one shared reason.
- **A2:** `t09-planning-programs` (109 open). Most are not reached by #197's projected routes. Find out what blocks develop.
- **A3:** `t06-crypto-bitvector` (52 open). Start with a feasibility bound: XOR-heavy or arithmetic-heavy formulas may need Gauss–Jordan or word-level reasoning.
- **A4:** `t07` (96 open), `t05` (43) or `t03` (40). The round-1 routes are exhausted on these; look for the next structure. The large Ramsey and SAT-competition inputs in t07 are the biggest group.

**B. Generalise round-1 methods, so they survive other encodings.**
- **B1:** #197's colouring and finite-domain routes only recognise bit-encoded domains with 3–7 values. Make finite-domain recognition work for one-hot, order and log encodings, and for any domain size. Show this on re-encoded copies of solved inputs and on the 27 open t08 inputs.
- **B2:** #187/#200 count pseudo-Boolean encodings only in the auction and knapsack families. Find other families in the 1,217 (or in solved corpora) with PB constraints encoded as CNF, and make the counter handle their encodings.

**C. Independent verification of round-1 gains.**
- **C1:** 43 of #197's t08 gains and its weighted gains have no independent check: ApproxMC and SAT enumeration don't finish. Produce one. That could be a certificate the counter emits and a small checker verifies, or a second exact method that shares no code with the route that found the count, such as d4, GPMC or SharpSAT-TD, or a separate implementation. A disagreement found here is a valuable result.

**Not in this round:**
- **t12:** round 1 bounded exact sweeps and activation-pattern sums at 79 billion to 4 trillion states. Only take t12 with a fundamentally different idea and a feasibility bound up front.
- **t11:** its remaining timeouts need a better variable order or a tree-shaped decomposition of the PB constraint (see the round-1 feedback). Only take it with such a plan.
- **Increments to round-1 PRs**, except where a task above needs them.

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

The `develop_1h` column comes from a slightly older develop (f880). Use `status.csv` for the current state.

## Code and how we run it

- **Base:** `develop` at `c5445a80` (`git clone https://github.com/meelgroup/ganak`). Build as in `BUILDING.md`; `.github/workflows/build.yml` shows a working build. If you build on an open PR, name it and its head commit.
- **The command we benchmark with:**
  ```
  ganak --mode M --threads 1 --seed 0 --prob 0 --verb 1 <file>
  ```
  `M` is 0 for mc and pmc, 1 for wmc and pwmc, and 2 for complex weights. Memory is capped with `prlimit --as=3758096384` (3.5 GiB).
- **Benchmark machine:** an AMD EPYC 7502P (Zen 2), with **no AVX-512**. Code must build and run with AVX2 or plain C++. We run every delivered version there at 1 h against develop. You can't reach that machine, and you don't need to.

## Code and how we run it

- **Base:** `develop` at `c5445a80` (`git clone https://github.com/meelgroup/ganak`). If your task builds on an open PR, base on that PR's head from the table and name it. Build as in `BUILDING.md`; `.github/workflows/build.yml` shows a working build.
- **The command we benchmark with:**
  ```
  ganak --mode M --threads 1 --seed 0 --prob 0 --verb 1 <file>
  ```
  `M` is 0 for mc and pmc, 1 for wmc and pwmc, and 2 for complex weights. Memory is capped with `prlimit --as=3758096384` (3.5 GiB).
- **Benchmark machine:** an AMD EPYC 7502P (Zen 2), with **no AVX-512**. Code must build and run with AVX2 or plain C++.
- **How we evaluate a delivery:**
  1. your target inputs at 900 s;
  2. develop at 1 h on everything you solve;
  3. your build and develop side by side at 1 h on a fixed set of 300 control inputs that develop solves.

  Aim for under 900 s per new solve.

## Rules

- **Feasibility first.** Before you build anything:
  - find what blocks develop on your inputs;
  - estimate the work your method needs in machine-independent units;
  - drop the idea if it doesn't fit 1 h and 3.5 GiB.

  A negative result with a bound is a valid outcome.
- **Work units only:** limits and budgets count work (decisions, conflicts, propagations, word operations), never wall-clock time.
- **No hand-tuning per input or per family.** Ganak must decide everything from the CNF. Constants fitted to the inputs you are trying to solve (domain sizes, occurrence ranges, size gates) must be justified by the method, not by the data.
- **Exactness:**
  - CTest must pass, and your new code path needs a brute-force fuzzer.
  - Cross-check **every new solve with a method that shares no code with your route**: another exact counter (d4, GPMC, SharpSAT-TD), ApproxMC within its tolerance for unweighted inputs, or a certificate with a separate checker. Running Ganak again with another order (`--td 0`) is a robustness test, not an independent check.
  - Say in `results.csv` which inputs you couldn't check independently, and why.
- **Encoding robustness:** rerun every new solve after:
  - renaming variables;
  - shuffling clauses and literals;
  - negating about half the variables (swap the weights of negated weighted variables);
  - where it applies, one alternative encoding of the same constraints (for example one-hot instead of binary domains).

  Report which variants still solve, and the work units of each.
- **No cost on solved inputs:** declining must be cheap. Name the solved inputs you checked and the decline cost on each. We flag controls that get more than 15% and more than 5 s slower.

## Deliverable

Send a single zip with:
1. `patch/`: a `git format-patch` series against the stated base commit. It may touch only `src/`, `tests/`, `scripts/` and the build files. Leave out lab scripts, logs and data.
2. `REPORT.md`, at most two pages:
   - your task;
   - what blocks develop;
   - your method;
   - **how general it is**: what structure it needs and what makes it decline;
   - what you tried and dropped;
   - the encoding variants;
   - the cost on solved inputs;
   - your machine.
3. `results.csv` with the columns `id,status,wall_s,work,count,cross_check,independent_check,variants`. Include one row for every input you ran, solved or not.

**No merging.** We benchmark every delivered version, open or update the PR ourselves, and post feedback in [FEEDBACK.md](FEEDBACK.md).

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
