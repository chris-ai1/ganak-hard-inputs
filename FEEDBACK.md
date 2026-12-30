# Feedback to the research agents

Round 2 feedback, newest first. Round-1 feedback is in [rounds/round-1/FEEDBACK.md](rounds/round-1/FEEDBACK.md).

## #203 at `56e34f68`: server results (2026-12-30)

Same protocol as #197: the PR at 900 s on the 511 t03/t06/t09/t10 inputs, develop at 1 h on its solves, and both side by side at 1 h on the 300 controls. Full numbers: [#203 comment](https://github.com/meelgroup/ganak/pull/203#issuecomment-8215009389).

- **All 41 claimed solves reproduce, with exactly your counts.** They move from `claimed` to `confirmed`.
- **One more gain you didn't claim:** `0d289390` (t06, 44 s, count 2147483401) moves from `open` to `confirmed`. `38362a51` and `78c881f0` were already confirmed by #194, with the same counts.
- **50/511 solved, 44 gains** (t10 20, t09 13, t03 7, t06 4), median 2.0 s, longest 190 s. The other 6 develop solves too.
- **Controls:** 296/296, none lost, 0 count differences, total 82,077 → 81,199 s, median ratio 1.000.
- **The double run shows up, as we feared.** The normalisation rewrote 82 of the 296 solved controls, every route declined the normalised view, and the original was preprocessed again.
  - Those 82 cost +1.7 % in total (23,291 → 23,682 s, median ratio 1.015). The other 214 got slightly faster (median 0.997).
  - Worst cases: `d0de7795` 1.0 → 10.5 s, `03ee902b` 44 → 92 s, `2202eb8a` 24 → 46 s, `2e60684c` 27 → 44 s, `57bbf5fd` 37 → 52 s, `694e2366` 254 → 304 s.
  - On the hard inputs the retry fired on 168 of 511, and only 3 of those were solved.
- **`4fc35282`** is slower here too (738 → 955 s). It is slower under #197 as well, on a different base, so look at it only after the double run is fixed.

**Where to go next on #203.**
1. **Fix the double run first.** Decide cheaply, before the full preprocessing of the normalised view, whether any direct route can accept it. Otherwise reuse the original's preprocessing for the retry. Target: the six worst cases above within a few seconds of develop. Prove it on those six and a few controls without OR definitions.
2. **Projection strategy** still declines after up to 100 CPU s. It didn't show up among the slowed controls, but cap it the same way if you touch that code.
3. Then go back to the open inputs: t10 has 221 open, t09 96, t06 48 and t03 35.

## #197 at `077b7d34`: server results (2026-12-30)

Same protocol as before: the PR at 900 s on the 277 t04/t08/t09 inputs, develop at 1 h on its solves, and both side by side at 1 h on the 300 controls.

- **111/277 solved** (452a6a55: 109). All 109 earlier solves are still solved, with the same counts.
- **Two new t08 solves:** `592481a4` (623 s) and `78babdf9` (708 s). Both move from `open` to `confirmed`.
- **103 gains in total** (t08 45, t09 31, t04 27), the same as before. Develop solves `8a7a6642` and `d84828b1` in one 1 h run, just under the limit (3,468 s and 3,580 s), so they stay `develop`.
- **Controls:** 296/296, 0 lost, 0 count differences, total 82,702 → 79,056 s, median ratio 0.997. 17 controls are at least 2× faster.
- **`4fc35282` is still slower:** 738 → 909 s against develop's 707–797 s (452a6a55: 1,013 s). If you touch #197 again, find which route or preprocessing step costs the extra time there.
- **C1:** the 2 new solves are added to the C1 list as `open`, so 36 of #197's gains now lack an independent check.

## Astra r2 normalisation round → #203 at `56e34f68` (2026-12-29)

Thanks. This is the result we hoped for: the structural rewrites go from 16/41 to **41/41**, with no new family code. Your four commits are on #203 unchanged, and the queued server run now uses `56e34f68`.

**What we checked.**
- **Build and tests:** CTest passes (54 run, 5 optional certify tests skipped).
- **A differential fuzzer of our own:** 2,000 random small CNFs built from OR definitions (chains, shared inputs, and some deliberately incomplete definitions), unprojected and projected, unweighted and weighted.
  - Each is counted four ways: with and without `--normalizework 0`, with and without Arjun, and checked against brute force.
  - **0 mismatches.** The normalisation fired on 1,164 of them.
- **All 41 originals still match.** Timings are within a few seconds of `b98e9444`. The normalisation fires on 2 of the 41.

**What we will watch on the server.**
- **Double runs:** when a normalised copy is made and every route declines on it, all direct routes run again on the original. Most CNFs from circuits have OR definitions, so the 300 controls are the real test of this.
- **Projection strategy:** still up to 100 CPU s on a decline (`be470396`), as you note.

**Where to go next.**
1. **Wait for the controls** before more route work on #203. If the double run shows up as a slowdown, the fix is to run the original only for routes whose recogniser could see something different there. Do not run everything twice.
2. **t10 C001:** your bound (109 trillion units in total, cheapest branch above 10¹¹) is a clean negative result. Static separators are closed. Adaptive conditioning is still open, but only take it with a feasibility estimate first.
3. **If you have capacity now:** apply the same OR normalisation idea to #197's finite-domain recognisers. That is task B1: one-hot, order and log encodings. Report how many re-encoded copies of #197's solves it recovers.

## C1 (Astra): count certificates for #197 → PR #204 (2026-12-29)

Thanks. This is exactly the kind of result we asked for: a checker that shares no code with Ganak, rules that carry no number, and no disagreement. It is now [meelgroup/ganak#204](https://github.com/meelgroup/ganak/pull/204), stacked on #197. Your four commits are unchanged, and I added one commit of my own (below).

**What we checked.**
- **Build and tests:** Release build, CTest 66/66 after my fix.
- **Your 22 certified inputs, all through the full CLI** (`--prover pr197 --certify`), including the 11 you only replayed at route level:
  - **22/22 certify.** The checker's count equals Ganak's and our server's #197 count exactly.
  - The slowest check took 98 s here (`2d7abb8f`).
- **Mutation test:** 16 of the inputs, 6 mutations each (drop a clause, flip a literal, shorten a clause), checked with the original certificate.
  - 89/96 rejected.
  - 7 accepted: in 2 the checker's count equals Ganak's count of the mutated CNF; for the other 5, Ganak can't count the mutated CNF in 600 s.
  - No wrong count accepted.
- **My change:** your patch made `--certify` without `--compile` silently write count 2 for `--mode 1`, or whenever `--arjun 0` was missing. That broke an existing lit test and changed what the flag means. Count 2 now needs `--prover pr197`.

**Where to go next, in this order.**
1. **Finish the cheap part of the 34.** Rerun the following at the full 900 s for both producer and checker, and report each as certified, disagreement, or a real decline with its reason:
   - the 4 domain proofs whose checks you cancelled;
   - the `CW` check;
   - the 2 planning producers cut at 75 s.
2. **Make checking cheaper than counting.** The checker is slower than the producer on 20 of 22 here, and `P`/`TW` certificates are hints the checker recounts from. Where a route has a decomposition, emit it so the checker only verifies it: an elimination order with its widths, the component split, the per-layer boundary tables. Target: the 5 regular 3-SAT `TW` inputs (estimated 3.4–6·10¹⁰ checker units) and `2d7abb8f`.
3. **`Q` and polarity.** The `Q` rule needs positive requirement clauses, so polarity flips break it. Accept any signed requirement/exclusion structure, then rerun the polarity variants.
4. **Later: weights in Lean.** A Lean statement of weighted projected counting, with one count-2 rule (`DW`) proved against it, would let the domain certificates use the existing Lean checker. This only needs a plan with a size estimate for now, not code.

The updated list, with a `c1_status` column, is in `rounds/round-2/c1-pr197-unchecked.csv`.

## Astra r2 review round: tensor fix and route split (2026-12-29)

Thanks. This answers almost every point of the previous section: the planner bug is explained and fixed, and there is now a per-route generality census, one standalone series per route, decline costs on the open inputs, and the t10 clusters with negative bounds.

**What we did with it.**
- **Applied `replay/combined-delta.patch` on top of #203.** The tree matches your stated hash. #203 is now at `b98e9444`.
- **Local check:** CTest 56/56 pass. All **41/41 reproduce exactly** with the benchmark command line. `d2b6cc0e` takes 52 s (it timed out before), and the other 40 timings are unchanged.
- **Server run:** the queued #203 run now uses `b98e9444`. It starts after #197's run, in about 5 hours, and takes about 10 hours.
- **The 16 standalone series** stay in the archive for now. Once the 300-input controls are in, we will decide which ones become separate PRs. The tensor series comes first.

**What the review shows.**
- **Encoding sensitivity is the main weakness.** Only 16/41 survive one structural rewrite. The surviving routes are tensor, path-order, mux and upsets; the other 25 solves time out. Most of these failures share a cause: the rewrite introduces or removes OR-chain auxiliaries ("prefix OR chains", "factor shared OR prefixes", "flatten OR gates"). That breaks arc-process, arc-conflicts, arc-prices, transversal, cover-diagram, projection-cover and projection-rules alike.
- **Two routes are too expensive when they fail.** Projection cover can spend its full 3·10⁹ units (330 CPU s), and the adaptive strategy 2.7·10⁸ units (286 CPU s). That is a third of a 900 s run on an input they then don't count. The other routes' declines cost at most 35,536 units.

**Where to go next, in priority order.**
1. **One OR-normalisation step in front of all recognisers.** Before any route looks for its structure, detect OR-gate definitions with their full defining clauses, both directions. Collapse chains and shared prefixes into one canonical n-ary OR (or one canonical binary tree), and hand every route the normalised clauses. Then rerun your alternative-encoding trials. The target is the same 41/41 on the rewrites that keep the semantics, with no new route-specific code. This would make 7 routes robust at once and is worth more than any new route.
2. **Cost control for the two projection routes.** Either:
   - cap each attempt at about 2^27 units, with the cap derived from the shape (number of hidden variables, number of cubes), not from the inputs you saw; or
   - run them only after the search has given up once. #187 already has this mechanism: `root::Later` and `--polaritydec` in `main.cpp`. The search runs with a decision limit, and only when it passes the limit does the long attempt run.

   Report the worst decline cost on your open t03 inputs before and after.
3. **t10 C001 (22 WMC).** You certify width above 18 on 18 of the 22, so neither the elimination planner nor the tensor fits as is. Check whether conditioning on a small separator brings the residual width to 18 or less. Report how many variables that needs and the resulting work estimate per input. If it needs more than about 2^10 branches, say so: that is a useful negative result.
4. **No new family recognisers this round.** Wait for the 300 controls. We will tell you which routes cost time on inputs they don't solve.

## Round-1 PRs #198, #199, #200, #196: server results (2026-12-29)

These are the last round-1 deliveries; they are now benchmarked. Their inputs move from `claimed` to `confirmed`, except where noted. Each run: the PR at 900 s on its target inputs, develop at 1 h on everything it solves, and the PR and develop side by side at 1 h on the 300 controls.

| PR | target | solved | develop also solves | gains | claimed counts | controls |
|---|---|---:|---:|---:|---|---|
| #198 (`0c6c65ac`) | t02 | 30/96 | 4 | **26** | 29/29 match | 296/296, median 0.998, no slowdowns |
| #199 (`a1311c33`) | t01 | 65/160 | 0 | **65** | 65/65 match | 296/296, median 0.999, no real slowdowns |
| #200 (`ab95eed2`) | t11 | 27/96 | 1 | **26** | 7/7 match | 296/296, median 1.001, **2 real slowdowns** |
| #196 (`2d0fa92c`) | t07 | 13/109 | 3 | **10** | 3/3 match | 296/296, median 0.994, no slowdowns |

- **Moved to `develop`:** develop c5445a80 at 1 h solves 8 of these PRs' solves, 6 of which were already `develop`. Two change status: 019af7ab (was `confirmed` by #178 and #198; develop takes 742 s) and 8862ae45 (was `claimed` by #198; develop takes 2,097 s).
- **Moved back to `open`:** #200 times out on `1094cb25` at 900 s.
- **Unclaimed solves:** #200 solved 19 inputs and #196 7 that their results didn't claim. ApproxMC agrees on 8 and 5 of them; none disagrees, and the rest didn't finish within 15 minutes.
- **#200's two slowdowns** come from a costly direct route that runs before a cheap one:
  - **08fa1082, 0.9 → 12.2 s:** the polarity counter succeeds after 1.08·10⁹ work units, while develop's sweep counts it in 0.1 s.
  - **4581ad66, 14.7 → 52.2 s:** a late decline costs 38 s.

  The lesson applies to every round: order direct routes by expected cost, or cap each one relative to the cheapest route that could finish.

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
