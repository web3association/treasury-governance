---
description: >-
  How three ways of capping the points one proposal can receive score, and why a
  fixed maximum suits voting at scale.
---

# Maximum points allocation approaches compared

When points are given per proposal, voters have the same number of points for every proposal. When they are given per decision, voters receive one set of points to share across all the proposals, and a rule is needed on whether to cap how many points one proposal can receive.

With no cap, voting is simple and quick to understand, but it creates a serious opening for bad actors: they can concentrate all their points on one proposal while honest voters spread theirs across several. Quadratic allocations and fixed maximums both reduce this risk, but each affects how expressive, simple and quick voting is, and each leaves some risk behind.

<br>

## The three approaches

* [**No maximum allocation**](no-maximum-allocation.md)**.** Voters can put all their points on one proposal or spread them across several.
* [**Quadratic allocation**](quadratic-allocation.md)**.** Each extra point on the same proposal costs more than the last, rising quadratically.
* [**Fixed maximum allocation**](fixed-maximum-allocation.md)**.** Voters can give each proposal up to a set number of points.

<br>

## Scores

Each approach is scored out of 5 on four factors, all treated as very important, giving a maximum total of 20. [How maximum points allocation approaches are scored](maximum-proposal-allocation-factors-for-consideration.md) explains each factor.

<figure><img src="../../../../.gitbook/assets/maximum-points-allocation-approaches.png" alt=""><figcaption></figcaption></figure>

| Approach                 | Accuracy and expressiveness | Voting complexity | Time required | Game theory risk | Total |
| ------------------------ | --------------------------- | ----------------- | ------------- | ---------------- | ----- |
| No maximum allocation    | 5                           | 5                 | 4             | 1                | 15    |
| Quadratic allocation     | 4                           | 2                 | 4             | 2                | 12    |
| Fixed maximum allocation | 3                           | 4                 | 4             | 3                | 14    |

<br>

## Main findings

<br>

**No maximum is simple and quick, but easy for bad actors to exploit**

Voters can allocate their points exactly as they like, which makes this the simplest approach. But whenever honest voters spread their points across several proposals, bad actors gain an edge by putting all of theirs on one.

<br>

**Quadratic allocation reduces some risk but adds complexity**

Bad actors gain less from concentrating their points. But if honest voters concentrate their points, or spread them too thinly, bad actors can still exploit that. Voters also have to keep thinking about how their voting power shrinks each time they add points to the same proposal, so anyone who wants to show a strong preference loses voting power.

<br>

**A fixed maximum reduces risk but limits expressiveness**

Voters cannot show a preference stronger than the cap, and are encouraged to give the maximum to every proposal they support. Bad actors can no longer concentrate all their points on one proposal and must spread them across several. Some risk remains when honest voters spread their points too thinly. A fixed maximum is simpler to understand than a quadratic allocation and reduces the risk slightly further. Although it scores slightly lower overall than no maximum, it suits voting systems for very large numbers of people, where simplicity and resistance to abuse matter most.
