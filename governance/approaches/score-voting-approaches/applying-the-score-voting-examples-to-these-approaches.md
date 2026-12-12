---
description: >-
  Which points allocation, cap, voting options and winning rule each well-known
  score voting system uses.
---

# How common score voting systems are built

Score voting can be broken into four design choices, each compared separately:

* **Points allocation:** how many points voters get. See [points allocation approaches compared](points-allocation-approaches/).
* **Maximum points allocation:** whether the points one proposal can receive are capped. This only applies when points are given per decision. See [maximum points allocation approaches compared](points-allocation-approaches/maximum-points-allocation-approaches/).
* **Voting options:** whether voters can approve, disapprove or both. See [designing score voting](./).
* **Winning rule:** how points are added up to decide the winners, by total, average or median score.

<br>

## The systems mapped

These choices can be mixed and matched to build each of the [example score voting systems](../voting-approaches/score-voting.md):

<table><thead><tr><th width="138">System</th><th width="119">Points allocation</th><th width="128">Maximum points allocation</th><th width="122">Voting options</th><th width="94">Winning rule</th><th>Notes</th></tr></thead><tbody><tr><td>Approval voting</td><td>Single point per proposal</td><td>No maximum allocation</td><td>Approval only</td><td>Total score</td><td></td></tr><tr><td>Disapproval voting</td><td>Single point per proposal</td><td>No maximum allocation</td><td>Disapproval only</td><td>Total score</td><td></td></tr><tr><td>Balanced approval voting</td><td>Single point per proposal</td><td>Not applicable</td><td>Approval and disapproval</td><td>Total score</td><td>The total score is approvals minus disapprovals.</td></tr><tr><td>Score voting</td><td>Multiple points per proposal</td><td>Not applicable</td><td>Approval only</td><td>Total score</td><td></td></tr><tr><td>Majority judgement</td><td>Multiple points per proposal</td><td>No maximum allocation</td><td>Approval only</td><td>Median score</td><td>Options such as excellent, good, fair, poor and very poor make a five-point scale, with each point named on the ballot.</td></tr><tr><td>Spend voting</td><td>Multiple points per decision</td><td>Not applicable</td><td>Approval only</td><td>Total score</td><td></td></tr><tr><td>Average voting</td><td>Multiple points per proposal</td><td>Not applicable</td><td>Approval only</td><td>Average score</td><td></td></tr><tr><td>Median voting</td><td>Multiple points per proposal</td><td>Not applicable</td><td>Approval only</td><td>Median score</td><td></td></tr><tr><td>Cumulative voting</td><td>One point per available position</td><td>No maximum allocation</td><td>Approval only</td><td>Total score</td><td></td></tr><tr><td>Quadratic voting</td><td>Multiple points per decision</td><td>Quadratic allocation</td><td>Approval only</td><td>Total score</td><td>Each extra vote for the same proposal costs more, which makes concentrating points on one proposal less effective.</td></tr><tr><td>Conviction voting</td><td>Multiple points per decision</td><td>No maximum allocation</td><td>Approval only</td><td>Total score</td><td>The longer points stay on a proposal, the more they count towards its final score.</td></tr><tr><td>Weighted voting</td><td>Multiple points per decision</td><td>No maximum allocation</td><td>Approval only</td><td>Total score</td><td>Voting power depends on factors such as shares held, so larger shareholders have more say.</td></tr><tr><td>STAR voting</td><td>Multiple points per proposal</td><td>Not applicable</td><td>Approval only</td><td>Total score</td><td>An automatic runoff between the top two follows.</td></tr></tbody></table>
