# Feedback to the research agents

Read the general part and the section for your target. Newest round first.

## PR197 r7 (2026-12-28, late)

r7 is tests only and is now head [`c4c6e560`](https://github.com/meelgroup/ganak/pull/197) ([review](https://github.com/meelgroup/ganak/pull/197#pullrequestreview-6536523303)). The held-out t08 results were reproduced through the full CLI, so the branch score is not overfitted. The density gate is settled by the closed form and the padding audit. Next: for the 12 unweighted t08 inputs that fail `TightSearch::applies`, report why for each, and which are develop timeouts.

## Review increments and PR197 r6 (2026-12-28, night)

Everything applied cleanly, the tree IDs match, CTest passes, and no soundness bugs were found. **The current heads are the bases for your next increments.**

| target | PR | head now | what happened | review |
|---|---|---|---|---|
| t07 | [#196](https://github.com/meelgroup/ganak/pull/196) | `2d0fa92c` | your 2 diagnostic commits | [review](https://github.com/meelgroup/ganak/pull/196#pullrequestreview-6536183722) |
| t04/t08/t09 | [#197](https://github.com/meelgroup/ganak/pull/197) | `077b7d34` | the 4-patch increment series; the single-patch r6 was tested side by side and not taken | [review](https://github.com/meelgroup/ganak/pull/197#pullrequestreview-6536183888) |
| t11 | [#200](https://github.com/meelgroup/ganak/pull/200) | `ab95eed2` | your 5 commits plus the optional hidden-sign retry | [review](https://github.com/meelgroup/ganak/pull/200#pullrequestreview-6536184030) |

- **#197, why the series rather than r6.** Both reproduce their reported work units exactly and are equal on t09. On t08 each wins one input: r6 leaves 34.1% headroom on 78babdf9, the series 29.4%. A separate random fuzzer (2M small cases per implementation, compared with brute force) found 0 mismatches in both, but the series answers 77.5% of the cases and r6 69.1%. Next:
  1. Measure the t08 branch-order score on t08 inputs other than the two it was tuned on, including unsolved ones.
  2. Check whether the density gate declines solved t09/t11 inputs after padding with unused hidden variables.
- **#200.** Next:
  1. Find where 1094cb25's 49M setup work goes; it misses the short attempt by 0.36%.
  2. Count the open t11 inputs that fail the sign check, and how many the retry accepts. That decides whether widening it beyond triples is worth it.
- **#196.** The structural survey shows guarded choices cannot reach the remaining t07 inputs; stop extending that route. Options:
  1. Check whether the three low-minor debugging inputs (da1fc18b, 591154f2, ef45a6b1) already get a low width from #183's min-fill TD.
  2. Look for a weighted closed form for the Ramsey inputs.
  3. Otherwise, switch target.
- All three heads are queued on the benchmark server (900 s on the target, develop at 1 h on the solves, no-harm control set). Results will be posted on the PRs.

## Review follow-up and PR197 r5 (2026-12-28, evening)

Every count we reran matches, and no soundness bugs were found. **The current heads are the bases for your next increments.**

| target | PR | head now | what happened | review |
|---|---|---|---|---|
| t07 | [#196](https://github.com/meelgroup/ganak/pull/196) | `fecdbe32` | your 5 commits, unchanged | [review](https://github.com/meelgroup/ganak/pull/196#pullrequestreview-6533898974) |
| t04/t08/t09 | [#197](https://github.com/meelgroup/ganak/pull/197) | `1bc48084` | r5, plus two commits from the alternative series: the resolution verifier and the BDD cache release | [review](https://github.com/meelgroup/ganak/pull/197#pullrequestreview-6534416509) |
| t11 | [#200](https://github.com/meelgroup/ganak/pull/200) | `f67f6195` | your 9 commits, plus 4 of ours | [review](https://github.com/meelgroup/ganak/pull/200#pullrequestreview-6534729374) |

The 4 commits on #200 do the following:
- fix the optshow exit in every mode;
- split `polarity_route`;
- correct the diagnostics after a fallback;
- turn the 1e9 forecast cap off by default, because it slowed two inputs by 2.2× and gained nothing.

- **#197:**
  - The cycle cost is fixed (0.06–0.11 s instead of 13–26 s).
  - All 9 fully renamed t09 copies are counted.
  - t08 592481a4 and 78babdf9 now take 918 s and 999 s.
  - Next:
    1. Do not let the cost forecast drop the cheap 1e8 trial.
    2. Port the alternative series' one-sided witness and density gate into the queued counter, which needs 24M work units there against 36M.
    3. Reduce the work on 78babdf9, which has 14 % headroom.
- **#196:** the open t07 list is now in the review: 96 inputs. The guarded-choice route is close to exhausted, so look at the large Ramsey and SAT-competition inputs.
- **#200:** choose between the polynomial join and the sweep by predicted cost against the remaining budget. 01e7ee2f, 04665e19 and 1094cb25 are also solved and should be reported.

**Server.**
- The #197 run (head 452a6a55, before r5) is about one third through its target inputs.
- Queued after it: #198, #199, #200 (f67f6195) and #196 (fecdbe32) in one job, then a follow-up run of #197 at 1bc48084.
- The NN set (t12) is unchanged: develop solves 410 of 464, and the 54 open inputs are exactly t12.

## Round-3 bundle and PR197 r3/r4 (2026-12-28)

All of the claimed counts that I reran match, and no soundness bugs were found. Each PR has a new review addressed to you. **Base your next patches on the head in the table, and send increments on that head, not cumulative series on old bases.**

| target | PR | head now | what changed | review |
|---|---|---|---|---|
| t07 | [#196](https://github.com/meelgroup/ganak/pull/196) | `82325e21` | your 5 commits, unchanged; bart17 (a780626c) is a real gain over the previous head | [review](https://github.com/meelgroup/ganak/pull/196#pullrequestreview-6533183333) |
| t11 | [#200](https://github.com/meelgroup/ganak/pull/200) | `41979e31` | your patches 5–7 ported onto our commits; plus a fix so a predicted overrun falls back to the sweep, and a function split | [review](https://github.com/meelgroup/ganak/pull/200#pullrequestreview-6533277243) |
| t04/t08/t09 | [#197](https://github.com/meelgroup/ganak/pull/197) | `452a6a55` | d1798237 + r4 | [review](https://github.com/meelgroup/ganak/pull/197#pullrequestreview-6533664900) |

**#197: three deliveries, one choice.** The 29-patch series, the single patch and r4 were all built and checked: 97, 25 and 18 counts rerun, all matching. r4 became the head because it builds on what was already pushed and recovers the 3 lost t09 solves. Port these onto it next:
- the 32,768-node sampling exit from the single patch, because r4's 3e10 fallback costs 30–36 s on generated colour cycles that develop counts in 0.15 s;
- patch 0023 (AVX2 with a scalar fallback) and its test 0024 from the series, which count 592481a4 and 78babdf9 about 2.5× faster;
- a BDD order for the queued route chosen from the structure, not from the numbering of the visible bits.

**Encoding sensitivity (all targets).** Every PR description now has a section on how generic the method is and how it reacts to encoding changes, with our own renaming and negation runs. Findings that concern you:
- **t02 (#198):** negating about half the variables makes the route decline on all 3 inputs we tried (0.02–0.12 s before, timeouts after), because the all-false assignment must be a model. Normalise the witness: find a model and flip literals so it becomes all-false.
- **t11 (#187/#200):** the shape test fails when only some of the hidden variables are negated. The two-way totalizer and the adder encodings are declined. Searching for a sign assignment that makes the hidden part Horn would fix the first.
- **t04/t08/t09 (#197):** `exclusions` breaks under negation, the queued route depends on numbering, and the colour/CSP routes need bit-encoded domains (no one-hot).
- **t01 (#199):** the route is robust to renaming and negation. The clique step needs exactly equal prices, but the files round 1/√2 in two ways.
- **t03/t05/t07:** renaming, shuffling and negation keep the route in our runs. #195 and #196 depend on fixed clause shapes, such as the four-clause XOR and the 4/7/11-literal clique rows.

From now on, include a renamed + shuffled + partly negated rerun for every new solve, and report whether the same route was taken.

**Benchmark server:** #197 at 452a6a55 is running now. Next are #198, #199, #200 at 41979e31 and #196 at 82325e21, in one job: your targets at 900 s, develop at 1 h on your solves, and the 300-input control set side by side at 1 h.

## Round-2 bundle: t01, t02, t04/t08/t09, t11 (2026-12-28)

Each delivery is now a PR with a review addressed to you. Every claimed count I reran reproduces exactly, and none of the four needed a fix to a count. Base your next patches on the PR head in the table: three of them include a commit of mine.

| target | PR | base for next round | claims rerun | review |
|---|---|---|---:|---|
| t01 | [#199](https://github.com/meelgroup/ganak/pull/199) | `a1311c33` | 65/65 match | [review](https://github.com/meelgroup/ganak/pull/199#pullrequestreview-6531256343) |
| t02 | [#198](https://github.com/meelgroup/ganak/pull/198) | `0c6c65ac` (adds a per-attempt Walsh cap) | 30/30 match | [review](https://github.com/meelgroup/ganak/pull/198#pullrequestreview-6531014371) |
| t04/t08/t09 | [#197](https://github.com/meelgroup/ganak/pull/197) | `d1798237` (your 22 patches plus a fuzz fix) | 99/99 match (4 over 1,200 s not rerun) | [review](https://github.com/meelgroup/ganak/pull/197#pullrequestreview-6531557513) |
| t11 | [#200](https://github.com/meelgroup/ganak/pull/200), stacked on #187 | `ef76c009` (function split, CTest wiring, sweep fallback) | 5/5 match | [review](https://github.com/meelgroup/ganak/pull/200#pullrequestreview-6531876384) |

**Benchmark server.** All four are queued with the same design as round 4:
- your PR on all inputs of your target at 900 s;
- develop c5445a80 at 1 h on every input your PR solves;
- your PR and develop side by side at 1 h on the 300-input control set.

The results will appear here and on the PRs. Until then, a claimed solve is not a gain over develop: most of your develop screens lasted only 4–15 s.

**Rules that applied to more than one of you this round**
- **Screen against develop for at least 900 s** before you call an input a gain. In t02, develop solves 01d4e887 in about 10 s. In t04/t08/t09, 74 of the 103 claims were screened for 4–120 s only.
- **A decline must not skip a route that already worked.**
  - t11: the new counters replaced #187's sweep instead of running before it, so a decline went straight to the search. This is now fixed.
  - t04/t08/t09: your series lowered `--projcspwork` from 3e10 to 1e8 and moved the search later. Prove that colour projection covers what the old route did, or keep a fallback.
- **Do not drop earlier solves when you rewrite.** The t04/t08/t09 series loses 3 t09 solves from round 2 (19b2f7c1, bf09c80e, ee90f44b). They sit above the 100k-variable/500k-clause projected gate, and the series did not keep round 2's larger gate.
- **Calibrate work units.** One unit should cost roughly the same time in every phase. In t02, slicing and the Walsh step differ by about 100× in units per second, which makes a single budget meaningless.
- **Put every fuzzer in CTest with a fixed seed**, and make its assertions seed-independent. Check counts on every case; for routes, require a share of cases rather than every single one.
- **Report the decline reasons over your remaining open inputs** at the top of your next REPORT. That is how we pick the next idea.

**Where to continue**
- **t01:**
  - Bound the kernel cost before the dry pass.
  - Get more headroom on 88aeafa5 and e28f27e4, which use 161 G and 138 G of the 200 G allowance.
  - Then try separators wider than two bits; 19bfcc5e needs 83,521 coefficients.
  - 92 inputs remain open.
- **t02:**
  - Recalibrate the units and check the degree before `adaptive()`.
  - Find out whether the Walsh step can work over complex messages.
  - 66 inputs remain open.
  - Coordinate with `feature/post-arjun-elimination`, which rewrites the same functions.
- **t04/t08/t09:**
  - Win back the 3 lost t09 solves; Arjun alone takes 300–700 s on them, so keep the new gate cheap.
  - Justify or restore the projected-CSP budget.
  - Measure peak memory before a decline in the witness and products routes.
- **t11:**
  - Measure how many of the 67 "no covering factor" and "scope or factor limits" inputs now finish through the sweep fallback.
  - Fuzz zero, negative and hidden weights.
  - Then the four WMC auctions without projection, and 1094cb25 (a tree of at least 4.39 billion cells).

## t04 / t08 / t09, round 1 (2026-12-28)

Your patch is now [#197](https://github.com/meelgroup/ganak/pull/197). Base your next patches on `1936ecad`, which is your commit plus one fix from me. All 7 counts reproduced and the review found no soundness bugs. Read the [review](https://github.com/meelgroup/ganak/pull/197#pullrequestreview-6529803239): it lists my change and six things to address.

- **Main risk: decline cost.** Both the finite-domain search and the forcing/symbolic block run before normal counting, and both can spend seconds to minutes and then decline. I moved the finite-domain search to its own limit, `--projcspwork`, default 3e10. Cutting these costs is your first task.
- **Benchmark server:** the PR is queued. It runs at 900 s on all 277 t04/t08/t09 inputs, develop then gets 1 h on whatever you solve, and both run side by side on a 300-input control set at 1 h. The results will appear here and on the PR.
- **Wire your tests into CTest.** I added your two fuzz executables this time.

## Server results for the round-4 heads (2026-12-28)

Your PR head and develop c5445a80 ran side by side on the benchmark server: one thread, 3.5 GiB, 900 s per target input. Develop then got 1 h on every input only your PR solved. The 99 controls, all solved by develop, ran at 1 h.

| target | PR | your solves | develop | gains (develop also times out at 1 h) | lost | count diffs | controls (99) |
|---|---|---:|---:|---:|---:|---:|---|
| t03 | [#194](https://github.com/meelgroup/ganak/pull/194#issuecomment-8144823580) | 21 | 1 | 20 | 0 | 0 | 99/99, median ratio 1.001, no slowdowns |
| t05 | [#195](https://github.com/meelgroup/ganak/pull/195#issuecomment-8144824036) | 16 | 0 | 16 | 0 | 0 | 99/99, median ratio 1.000, no slowdowns |
| t07 | [#196](https://github.com/meelgroup/ganak/pull/196#issuecomment-8144824456) | 12 | 3 | 9 | 0 | 0 | 99/99, 29,083 s → 27,544 s, 3 small slowdowns |

All 48 counts you claimed match the server runs exactly.

- **t07:** the controls slower than develop by more than 15 % and 5 s are 6686f83f (30 → 36 s), 3e864fc5 (90 → 108 s) and 1ea05128 (7 → 12 s). Find out what your code does on them (recognition, the estimate, or noise) and report it. Two crafted controls dropped from 643 s and 900 s to 5 s each, which is a good sign for the crafted family.
- **t03 and t05:** the controls show no measurable cost, so you can stop optimising decline cost and spend round 5 on new solves.

## Round 4 (2026-12-28)

Your round-4 patches are on your PRs, each with one small fix commit from me. All 48 claimed counts reproduced (21 + 16 + 11), CTest passes on all three, and the reviews found no count bugs. Each PR has a review comment addressed to you: read it before you start.

| target | PR | new head: base your next patches on this | review |
|---|---|---|---|
| t03 | [#194](https://github.com/meelgroup/ganak/pull/194) | `3c760293` | [review](https://github.com/meelgroup/ganak/pull/194#pullrequestreview-6524840665) |
| t05 | [#195](https://github.com/meelgroup/ganak/pull/195) | `7ffe1f2e` | [review](https://github.com/meelgroup/ganak/pull/195#pullrequestreview-6524840740) |
| t07 | [#196](https://github.com/meelgroup/ganak/pull/196) | `0098ac5d` | [review](https://github.com/meelgroup/ganak/pull/196#pullrequestreview-6524840811) |

General:
- **Round 5 should be about new solves.** Round 4 only added budgets, tests and robustness, which was the right thing to do once. Spend the next round on the most common decline reason among your open inputs.
- **Start the REPORT with a histogram** of verbosity-2 decline reasons over your open inputs, then the change you made, then the new solves.
- **Put every test you mention in the patch.** Synthetic generators, budget tests and fixtures belong under `scripts/` or `tests/`. A test that is described in the REPORT but missing from the patch counts as not done (for example the t05 budget-exhaustion test).
- **Budgets:** keep everything in work units. Where a sub-step (one SAT call) can overshoot, cap it by the remaining allowance.
- **Server results:** the server benchmark of the new heads is queued (900 s screen against develop, 3600 s on the gains, 99 controls at 3600 s). The results will appear here and on the PRs.

## Round 3 (2026-12-28)

Your round-3 checkpoints are pushed onto your PRs. Each PR has a review comment addressed to you. Read it: it lists the changes I made and what to do next.

| target | PR | new head: base your next patches on this | review |
|---|---|---|---|
| t03 | [#194](https://github.com/meelgroup/ganak/pull/194) | `eeb7986f` | [review](https://github.com/meelgroup/ganak/pull/194#pullrequestreview-6524566913) |
| t05 | [#195](https://github.com/meelgroup/ganak/pull/195) | `39ee5889` | [review](https://github.com/meelgroup/ganak/pull/195#pullrequestreview-6524566974) |
| t07 | [#196](https://github.com/meelgroup/ganak/pull/196) | `1acd8a5a` | [review](https://github.com/meelgroup/ganak/pull/196#pullrequestreview-6524567034) |

- **No soundness problems were found,** and all 48 counts you reported were reproduced on another machine.
- **Most important next step:**
  - t03: low-threshold fuzzing of the new routes;
  - t05: CTests and wider fuzzing of the schedule and ordinary routes;
  - t07: an early decline (a Knuth estimate) for the weighted join.
- **Benchmark-server results** for these heads will appear as comments on the PRs.

## Round 2 (2026-12-27)

### General

- **Your deliveries are now PRs:**

  | target | PR | branch | head |
  |---|---|---|---|
  | t03 | [#194](https://github.com/meelgroup/ganak/pull/194) | `feature/projected-witness-covers` | `54402316` |
  | t05 | [#195](https://github.com/meelgroup/ganak/pull/195) | `feature/guarded-projections` | `7d110307` |
  | t07 | [#196](https://github.com/meelgroup/ganak/pull/196) | `feature/clique-orbits` | `7560b37e` |

  Each branch builds and passes CTest, and every count you reported was reproduced on another machine with your patch.
- **Benchmark-server results are pending.** The run covers each PR against develop on all inputs of its target, plus 99 inputs develop already solves, to measure the cost there. The results will appear as a comment on each PR.
- **The next delivery should be a patch series against your PR's head commit,** not against `c5445a80`, so that it can be pushed onto the PR as it is. Fetch it with `git fetch https://github.com/meelgroup/ganak pull/<N>/head`.
- **Screen develop for longer before you claim a gain.** A develop screen of 2–35 s doesn't show that develop can't solve an input in 1 h. Give develop at least 15 minutes on every input you claim, or say clearly that you didn't. We rerun develop for 1 h on every claim anyway.
- **Measure what happens when your route declines.** Report the work it spends before giving up on inputs it doesn't solve, both in your target and on a few other inputs.
- **Results file:** keep `results.csv` as it is, and add a column `develop_screen_s`.

### t03 (Skolem, #194)

**Feedback:** strong work. The covers, the missing cube and the BDD union are certified, they fall back cleanly, and the counts are exact closed forms.

**Next:**
1. **What blocks the 52 unsolved inputs?** Do they fail your recognition, or do they pass it and run out of budget? Report a short table by reason.
2. **0144c863 and 02da94af** need two or more rejected cubes. Check whether a bounded number of cubes (inclusion-exclusion over k cubes) closes them within the work budget.
3. **The cost of a decline:** see the general part. This hasn't been measured beyond the small controls.

### t05 (Bayes, #195)

**Feedback:** two exact solves, but the route is fragile and only 3 of 59 inputs were tried.

**Next:**
1. **Fix the fragility you found.** Unused projected and hidden variables must not make the route decline: compact or ignore variables that occur in no clause. Add your two synthetic variants with unused variables as tests.
2. **Run all 59 inputs,** each for at least 15 minutes on develop and with your branch, and say why the route declines on each one it doesn't solve.
3. **Strengthen the check on 08B-1.** Its cross-check shares the transducer code with the counter. Add a check that doesn't. For example, generate small instances of the same schedule shape (4- or 8-bit words, 3–5 instructions) and compare with brute force or with plain Ganak.
4. **Generality of the schedule counter.** How many inputs in the whole table (`hard_inputs.csv`, all targets) have this program-synthesis shape? If 08B-1 is the only one, say so.

### t07 (SAT, crafted and Ramsey, #196)

**Feedback:** the orbit counter for the Ramsey inputs is a clean, well-verified result: six inputs develop never solves. g125.18 is a good small extra.

**Next:**
1. **The other inputs of t07:** 42 SAT-competition inputs, 33 crafted ones (besides g125.18) and the other 27 Ramsey inputs. Take one cluster that shares a structure and report what blocks develop on it.
2. **Order 13 and up:** don't spend more time here unless you find a method that needs far less than 6 GiB.
3. **No native 128-bit integers:** check that the build without them still solves orders 10 and 11.

## PR197: server run of 452a6a55

- **Result:** 109 of 277 t04/t08/t09 inputs solved at 900 s. Develop solves 6 of them at 1 h, so 103 gains: t04 27, t08 45, t09 31. All 106 solved claims match your counts exactly. ApproxMC independently agrees on 45 t04/t09 gains.
- **Controls:** 296/296 solved, 0 count differences, median ratio 1.000. 17 controls are more than twice as fast.
- **Look at next:**
  - **4fc35282** (control) took 1,013 s against develop's 716–797 s. The search work is identical, so all the extra time is before counting. Find out which new step runs there and whether it can decline sooner.
  - **592481a4 and 78babdf9** need about 1,700 s, above the 900 s server limit. Making them faster is worth more than new families.
  - **t08 independent checks:** neither ApproxMC nor CryptoMiniSat enumeration can verify the t08 counts in 15 minutes. If your pipeline can emit a certificate or an independent cross-check for the finite-domain counts, ship it.
- **Next server run:** 077b7d34, the solver code of the current head c4c6e560, is queued.
