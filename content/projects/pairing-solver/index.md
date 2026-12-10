---
title: "pairing-solver"
description: "Finding the Lowest Strategy-Based Margin for an Options Book"
weight: 1
tags: ["optimization", "options", "margin", "cpp", "linear-programming", "wasm", "lean4"]
summary: "Realtime C++20 solver that splits an options book into FINRA and Cboe margin structures at the lowest total requirement."
ShowToc: false
---

[Playground](playground.html) ·
[Source code](https://github.com/brmurrell3/pairing-solver) ·
[Proofs](https://github.com/brmurrell3/pairing-solver/blob/main/docs/proofs.md) ·
[Benchmark tables](https://github.com/brmurrell3/pairing-solver/blob/main/docs/benchmarks.md) ·
[Report (PDF)](pairing-solver-report.pdf)

An account that holds options must keep margin against them. FINRA Rule
4210(f)(2) and Cboe Rule 10.3 let offsetting positions be margined together as
spreads, straddles, covered calls, collars and boxes, each at a lower
requirement than its legs held alone. The rules say which structures are
allowed, but not how to split a book into them. The same book can usually be
split many ways, with different totals.

pairing-solver finds the split with the lowest total requirement and reports
it leg by leg. It is a C++20 library with its own simplex and branch-and-bound
solver, built only from public rule texts and published papers.

## One group instead of many spreads

The usual approach matches legs into named spreads one at a time. The rules
also allow any balanced set of calls and puts on one underlying to be
margined as a single group at its maximum possible loss. That is never worse,
and often much better:

<!-- The diagram is drawn for a white background, so it keeps a white card in dark mode; the link opens it full size for small screens. -->
<a href="condor.svg" style="display:block;box-shadow:none"><img src="condor.svg" alt="Four option legs: long put 90, short put 95, short call 105, long call 110. Margined as two separate vertical spreads they cost $500 each, $1,000 in total. Margined as one group they cost $500, because the payoff at expiration, drawn below, never falls below minus $500: the put side and the call side cannot both lose. The payoff is flat outside the strikes and bends only at 90, 95, 105 and 110, which are marked as the checked points." style="width:100%;padding:10px 12px;background:#fff;border-radius:var(--radius)"></a>

Three facts make this a small optimization problem, each proved in
[docs/proofs.md](https://github.com/brmurrell3/pairing-solver/blob/main/docs/proofs.md):

- **Check only the strikes.** A group's payoff bends only at its strikes, so
  its maximum loss is the worst of one linear row per strike.
- **One group per class.** Merging two valid groups gives a valid group that
  never costs more, so one group per underlying, exercise style and listing
  is enough.
- **No pairing variables.** Every short must pair with a long that expires no
  earlier. That reduces to one inequality per expiration instead of one
  variable per possible pair.

Stock, straddles, conversions and boxes are added as fixed templates priced by
the rule engine. The result is a small integer program over contract
quantities, and leaving every position standalone is always a valid answer.

## The solver

<a href="flow.svg" style="display:block;box-shadow:none"><img src="flow.svg" alt="Two rows of steps. Load a book, once per book: positions and rule set, then the model, then dual simplex and branch-and-bound, then an independent rule checker, then structures and requirement. Price an order, before each order is routed: the order, then changing bounds or rebuilding the model, then re-solving from the saved basis, then the independent rule checker, then the requirement after the order. A dashed arrow shows the basis, factorization and pairing kept from loading the book and reused for each order." loading="lazy" style="width:100%;padding:10px 12px;background:#fff;border-radius:var(--radius)"></a>

- **Dual simplex** with a sparse LU basis factorization. A resize changes
  only bounds, so the book's last basis stays valid and the re-solve starts
  from it. Other orders rebuild the model, starting from the same basis.
- **Branch-and-bound** stops within 1% of its own proven lower bound by
  default, and runs exact on small books.
- **An independent checker** re-derives every structure's requirement from the
  rules, so the reported total never depends on the solver's arithmetic.

## Results

On generated books, against [HiGHS](https://highs.dev) as the reference
optimum and against a greedy pairing baseline:

| Check | Result |
|---|---|
| 3,000 small portfolios against exhaustive search | Same optimum on every one |
| 1,000 portfolios of up to 40 series against HiGHS | Within 1%, never below |
| Loading a 1,000-series book | 23.5 ms |
| One-leg order on a 1,000-series book | 3.5 to 5.5 ms median, p99 7.3 to 9.0 ms |
| Multi-leg order (4 resizes, roll, new condor), 1,000 series | 5.6 to 7.4 ms median, p99 10 to 37 ms |
| Loading a 5,000-series book | 646 ms |
| One-leg order on a 5,000-series book | 26 to 56 ms median, p99 57 to 75 ms |

<a href="orders.svg" style="display:block;box-shadow:none"><img src="orders.svg" alt="Dot-and-bar chart of order pricing time, median to 99th percentile, in milliseconds on a log scale, for six order kinds. On a 1,000-series book every kind has a median between 3.5 and 7.4 ms and a p99 between 7.3 and 37 ms, all under a dashed 50 ms line. On a 5,000-series book medians run from 21 to 56 ms and p99s from 30 to 171 ms; every kind but the roll has a p99 above 50 ms." loading="lazy" style="width:100%;padding:10px 12px;background:#fff;border-radius:var(--radius)"></a>

At 1,000 series every order kind stays inside a 50 ms budget. At 5,000
series most medians are under it (a new series takes 56 ms), but only the
roll's p99 is, and a new condor's p99 reaches 171 ms.

Against HiGHS with both stopping within 1% of optimal on the same models, the
solver is 12 to 30 times faster up to 1,000 series. At 5,000 series the
advantage shrinks to 1.7 times.

<a href="highs.svg" style="display:block;box-shadow:none"><img src="highs.svg" alt="Bar chart of the median speedup over HiGHS with both stopping within 1% of optimal: retail books 30.4 times, market-maker books of 10 series 28.1, 30 series 26.2, 100 series 11.7, 300 series 22.3, 1,000 series 21.5 and 5,000 series 1.74." loading="lazy" style="width:100%;padding:10px 12px;background:#fff;border-radius:var(--radius)"></a>

The optimum is lower than a greedy pairing by 5.6% on retail-like books, 11.0%
on market-maker books and 16.5% where some series have adjusted deliverables,
on average. The adversarial family is built to defeat greedy pairing.

<a href="savings.svg" style="display:block;box-shadow:none"><img src="savings.svg" alt="Bar chart of the mean saving of the optimum against a greedy pairing: retail 5.6%, adjusted deliverables 16.5%, market maker 11.0%, and adversarial, a constructed family, 39.2%." loading="lazy" style="width:100%;padding:10px 12px;background:#fff;border-radius:var(--radius)"></a>

Times are from an Apple M3 Max on one thread, measured for v1.3.0 on
2026-12-09. The
[benchmark tables](https://github.com/brmurrell3/pairing-solver/blob/main/docs/benchmarks.md)
have the full runs and the command that regenerates them, and
`tools/site_charts.py` draws these charts from them.

## Try it

The [playground](playground.html) runs the same solver, compiled to
WebAssembly, in the browser. It has example books from the proofs and the
Cboe manual, including the three-call book whose continuous relaxation splits
contracts into ninths, and the hardness reduction's worked example. The
library can also be called from C through a small C interface and from Python
through a standard-library wrapper.

## How hard is it in general?

Worst cases can be hard. Draft proofs in
[docs/proofs.md](https://github.com/brmurrell3/pairing-solver/blob/main/docs/proofs.md#hardness-plan-phase-4),
not yet independently reviewed, show that finding the lowest requirement is
NP-hard once butterflies and condors count as spreads. They show it is also
NP-hard for a single max-loss group, but only through strikes with many
digits. A dynamic program over strikes solves that case in time polynomial in
the contracts held and the strike range. The hard instances are constructed
worst cases, not typical books. Whether these results are new has not been
established.

The reductions behind these results, and the "check only the strikes" fact
above, are also machine-checked in Lean 4
([lean/README.md](https://github.com/brmurrell3/pairing-solver/blob/main/lean/README.md)).
That confirms each proof follows from its definitions, not that the
definitions match the rule text.
