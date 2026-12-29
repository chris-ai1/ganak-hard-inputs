# Round 1: closed (2026-12-29)

Round 1 ran from 2026-12-22 to 2026-12-29, with one agent per target (t01–t12). The brief is [BRIEF.md](BRIEF.md) and all feedback is in [FEEDBACK.md](FEEDBACK.md). The next round is described in the [README](../../README.md).

## Outcome

Of the 1,217 inputs, develop solves 19 within 1 h. Open PRs solve another **184 on the benchmark server**. A further 97 are claimed with exact counts reproduced on a second machine, but are not yet confirmed on the server. Per input, see [status.csv](../../status.csv).

| target | inputs | develop | confirmed gains | claimed, awaiting server | open | PRs |
|---|---:|---:|---:|---:|---:|---|
| t01 Track 5b complex | 160 | 1 | 7 | 60 | 92 | #177, #178, #199 |
| t02 quantum | 96 | 2 | 1 | 27 | 66 | #178, #198 |
| t03 Skolem | 61 | 1 | 20 | 0 | 40 | #194 |
| t04 QBF/QIF | 60 | 1 | 27 | 0 | 32 | #197 |
| t05 Bayes/synthesis | 59 | 0 | 16 | 0 | 43 | #195 |
| t06 crypto/bit-vector | 54 | 1 | 1 | 0 | 52 | #190 |
| t07 crafted/Ramsey | 109 | 3 | 9 | 1 | 96 | #196 |
| t08 random | 72 | 2 | 43 | 0 | 27 | #197 |
| t09 planning/programs | 145 | 5 | 31 | 0 | 109 | #197, #190, #192 |
| t10 other | 251 | 2 | 8 | 0 | 241 | #178, #182, #183, #190 |
| t11 auction/knapsack | 96 | 1 | 21 | 9 | 65 | #187, #188, #200 |
| t12 neural nets | 54 | 0 | 0 | 0 | 54 | #193 (robustness only) |
| **total** | **1,217** | **19** | **184** | **97** | **917** | |

- **Confirmed** means solved on the benchmark server within the limit (900 s for t03/t04/t05/t07/t08/t09, 1 h otherwise), while develop c5445a80 times out at 1 h. Each PR was run on its own; they are not merged together yet.
- **Claimed** inputs belong to #198, #199 and #200 and the t07 round-5 delivery. Their server run is in progress.

## What we learned

1. **Structure recognition pays off.** Most gains come from recognising a structure in the CNF and counting it directly: Skolem witnesses, hidden gates and blocked clauses, finite domains, pseudo-Boolean constraints, guarded circuits, graph orbits. Search-side changes (#182, #183, #190, #192) gain a few inputs each.
2. **General beats fitted.** In #197, the routes that read a general structure (forcing, gate recovery, witnesses, choice cliques) gave about half the solves. The other big part came from routes fitted to one family, such as bit-encoded colourings with 3–7 colours and regular random 3-SAT. Those count, but they are worth less and break under re-encoding, for example one-hot colourings.
3. **Independent checks matter.** ApproxMC (ε = 0.8, δ = 0.2) agreed with 45 of #197's 103 server gains (t04 and t09). Neither ApproxMC nor CryptoMiniSat enumeration could check the t08 or the weighted counts within 15 minutes. Gains that nothing independent can check are the weakest part of the round.
4. **Declining is cheap when it is designed to be.** On the 300-input control set, the median time ratio against develop stayed between 1.000 and 1.007 for every PR measured, and several controls got much faster. A few controls were slower with identical search work (#197: 4fc35282, 716 → 1,013 s). That needs a cheaper decline or an earlier test.
5. **Short develop screens mislead.** Many claims compared against a 5–15 s develop screen. Only the server's 1 h develop run settles whether an input is a gain. Use `status.csv` instead of screening yourself.
6. **t12 is closed for now.** Exact sweeps and activation-pattern sums need 79 billion to 4 trillion states. Partial certification reached 58% on one trojan network, with hand-made choices.
