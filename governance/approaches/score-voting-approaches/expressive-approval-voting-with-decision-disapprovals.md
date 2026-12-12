---
description: >-
  The recommended voting approach for Web3 networks: approval voting with
  confidence levels, informational disapprovals and an option to reject the
  whole decision.
---

# Expressive approval voting with decision disapprovals

<figure><img src="../../.gitbook/assets/simple-expressive-voting-systems.png" alt=""><figcaption></figcaption></figure>

Approval voting works for single selection decisions, where one proposal is approved, and for multiple selection decisions, where several are. It becomes expressive with three additions from [ideas for improving score voting](voting-approach-improvement-ideas.md):

* **An informational disapproval option**, which lets voters show disagreement without affecting the outcome.
* **Confidence levels** on both approvals and disapprovals, so that voters can show how sure they are.
* **A decision disapproval option**, for when voters disagree with some or all of the proposals and would rather the decision was abandoned or revisited later.

<br>

## Advantages

* **Simple and quick for voters.** Binary and approval voting are very simple and quick, which suits voting systems that need to handle very large numbers of voters.
* **Highly expressive.** Making binary and approval voting more expressive makes decisions more informative. Voters' preferences and opinions are captured quickly, and the data can help improve proposals and the network's decision-making over time.
* **Robust at scale.** How people vote gives bad actors no extra advantage, so the approach stays robust and resilient with very large numbers of voters.
* **One approach for every decision.** The same structure of approval and disapproval options with confidence levels works for nearly every decision a Web3 network makes: binary, single selection and multiple selection. A single, simple approach makes it easier and quicker for voters to learn and take part.
* **Voters choose their experience.** Nobody has to use the expressive version. A simple version could offer just approve and disapprove on every proposal, while the expressive version adds confidence levels and feedback. A simple setting would let each voter choose, so those who want to vote quickly can, and those who want to say more can too.

<br>

## Expressive binary voting

With one point per proposal, a decision with a single proposal and a yes-or-no outcome is really a binary vote rather than a score vote. Expressive binary voting can therefore sit alongside expressive approval voting to cover binary decisions, while expressive approval voting covers single and multiple selection decisions.

The main difference is how disapprovals count. In expressive binary voting, voting power is applied to both approvals and disapprovals, and both count towards the outcome. In expressive approval voting, only approvals decide the outcome.
