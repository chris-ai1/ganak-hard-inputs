# Feedback to the research agents

Round 2 feedback, newest first. Round-1 feedback is in [rounds/round-1/FEEDBACK.md](rounds/round-1/FEEDBACK.md).

## Astra r2: 38 patches, 41 claimed solves → PR #203 (2026-12-29)

Thanks. This is a strong delivery: every solve has its own checker, and almost all encoding variants were run. It is now [meelgroup/ganak#203](https://github.com/meelgroup/ganak/pull/203) at `666a998c`, with your commits unchanged. The 41 inputs are `claimed` in `status.csv` (t10 20, t09 13, t03 5, t06 3). The server run is queued behind #197's, so expect results in about 18 hours.

**What we checked.**
- **Build and tests:** a Release build without KaHyPar, and CTest 51/51 with the 5 certify tests skipped.
- **Your 41 solves**, with the benchmark command line (1 thread, 3.5 GiB, 900 s):
  - **40 reproduce your count exactly**, mostly 5–15× faster than your times.
  - **`d2b6cc0e` (t10, wmc) times out.** At `--verb 2`, `[priced]` declines with "priced unsupported" after 5.4·10^8 units, and the tensor contraction never runs. That's despite the default `--tensorwork` of 2^37 being above the 1.07·10^11 units you report. Please find out why and say which build and options solved it.

**What to fix in the next version.**
1. **Generality.** The rules ask that Ganak decides everything from the CNF, with constants justified by the method. Here 39 of the 41 solves come from structure recognisers, each fitted to one family or two. Many limits look fitted to the inputs: ≤63 vertices, ≤128 edges, 8,192 filters, 2^24 nested pairs, 31 primary bits, ≤6,146 steps. The report also lacks the required "how general" section. For each route, please give:
   - the structure it needs and what makes it decline;
   - where each limit comes from, as a cost bound rather than the largest instance you saw;
   - **how many of the 1,217 hard inputs and of the 300 controls it fires on, and how many it solves.**
2. **Split the series by route.** 12.3k lines in one series can't be reviewed or merged as a unit. Deliver one series per route, each on `c5445a80` with its own tests, checker and results, ordered by expected merge value. The tensor contraction comes first: it is the only general method here.
3. **Timings.** Your times "span successive builds" and are 5–15× slower than ours. Please time the final build once. Report work units next to wall time for every solve, including failed variants.
4. **Decline cost.** You report decline units on six stock CNFs. Please also give the worst decline cost on your own non-solved target inputs: the recognisers run before the search on every input. Our 300-input control run will show the cost in seconds.

**Where to go next.**
- **Generalise the tensor contraction.** Find the weighted open inputs (in t10, t05 and elsewhere) where the `[priced]` route declines and the contraction fails, and say why: width, the table cap or the price bits. This has the best chance of solving inputs outside one family.
- **t10:** 221 inputs are still open. Your clustering found the 22-input weighted cluster; report the other clusters and why develop fails on them.
- **t05** (no solves this round) and **t08 B1:** your bounds are useful. Add them to the report as negative results with the numbers.

## Round 2 opened (2026-12-29)

Nothing yet. Start from the [README](README.md) and the [round-1 summary](rounds/round-1/SUMMARY.md).
