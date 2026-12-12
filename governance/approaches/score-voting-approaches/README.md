---
description: >-
  The choices involved in setting up score voting, and the approach recommended
  for Web3 networks.
---

# Designing score voting

[Score voting](../voting-approaches/score-voting.md) scored highest of the voting approaches, but there are many ways to set it up. Breaking it into its parts, how points are given out, which options voters can choose and how winners are decided, shows which designs suit a Web3 network best. The comparisons focus mainly on decisions with several proposals, where one or more are selected.

<br>

## Allocating points

Voters could be given different numbers of points to spend on proposals, either for each proposal or for the whole decision. [Points allocation approaches compared](points-allocation-approaches/) scores seven ways of doing this. A single point per proposal came out as one of the most effective: it keeps voting simple and quick, and stops bad actors gaining an advantage from how other people vote.

<br>

## Voting options

Voting options decide how voters can use their points and voting power: to approve proposals, to disapprove them, or both. Whether points are given per decision or per proposal, allowing both approval and disapproval gives bad actors an edge, because they can vote down competing proposals. Approval-only or disapproval-only options are therefore better for voting systems that need to work for very large numbers of people.

* **Approval only.** Points can only be used to approve proposals. This is simple and quick for voters, and with a single point per proposal it gives bad actors no advantage over honest voters.
* **Disapproval only.** Points can only be used to disapprove proposals. This has similar strengths and weaknesses to approval only. It could suit decisions with more positions to fill than proposals submitted, where it is easier to reject the worst proposals than to approve a long list.
* **Approval and disapproval.** Points can be used either way. This is more expressive but takes slightly longer, because voters consider both. Its main problem is that bad actors have every reason to vote down competing proposals, which increases their influence, and honest voting does not cancel this out. It could suit decisions where voters are public, or where there is more confidence that they will not vote maliciously.

<br>

## Deciding the winners

Points can be added up in different ways to decide which proposals win. A total score with a single voting option is the most effective at preventing tactical voting, so a total score with approval-only or disapproval-only voting is preferred.

* **Total score.** With approval only, bad actors cannot harm other proposals, because every point can only raise a score. With both approval and disapproval, bad actors can lower the scores of competing proposals.
* **Average score.** With multiple points, bad actors can give a proposal the minimum score just to drag its average down.
* **Median score.** With multiple points, bad actors can give a proposal the minimum score just to drag its median down.

[How common score voting systems are built](applying-the-score-voting-examples-to-these-approaches.md) shows which of these choices well-known score voting systems use.

<br>

## Recommended approach

<br>

**Starting point**

The comparisons point to a simple starting point:

* **A single point per proposal.** Voters give one point to each proposal they approve. This is simple and quick, and stops bad actors gaining influence from how others vote, because everyone always uses their full voting power.
* **Approval only.** Voters can only approve proposals, so bad actors cannot vote down every proposal but their own.
* **Total score.** The proposals with the highest total scores win.

<br>

**Improving the starting point**

The starting point has weaknesses. Voters cannot show how strongly they feel, and there is no good way to register disagreement. [Ideas for improving score voting](voting-approach-improvement-ideas.md) explores ways to fix this.

<br>

**The final approach**

Adding those improvements to the starting point gives [expressive approval voting with decision disapprovals](expressive-approval-voting-with-decision-disapprovals.md), an approach a Web3 network could use at scale.
