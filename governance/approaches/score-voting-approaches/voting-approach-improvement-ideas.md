---
description: >-
  Ways to let voters show disagreement and how strongly they feel, without
  giving bad actors an advantage.
---

# Ideas for improving score voting

The [recommended starting point for score voting](./) is simple and hard to exploit, but voters cannot register disagreement or show how strongly they feel. The ideas below address both.

<br>

## A decision disapproval option

Letting voters use their voting power to disapprove individual proposals is a problem when points are given per proposal, because bad actors would simply disapprove every competing proposal. Voting power should therefore not be attached to disapprovals of individual proposals.

Instead, voters could disapprove the decision as a whole rather than approving any proposal. This suits voters who think the decision is not relevant or important, or that the proposals submitted are not good enough. Both are valid reasons to prefer abandoning a decision. If the decision is disapproved, the network could abandon it, or hold the vote again once better proposals have been submitted.

The disapproval could succeed if it receives more voting power than any proposal. Alternatively, a higher threshold could be set, such as a majority of more than 50%.

<br>

**Low game theory risk**

To vote against the whole decision, bad actors would also have to disapprove their own proposals, and a decision disapproval only succeeds if enough voting power agrees. Bad actors could disapprove every decision out of malice, but they could cause similar harm by voting for poor proposals. Crucially, a disapproved decision gives bad actors no extra money or influence over the network.

<br>

## More expressive voting

<br>

**An informational disapproval option**

When points are given per proposal, a disapproval option with voting power lets bad actors vote down every proposal but their own, using their voting power both for themselves and against everyone else. A disapproval option could still be offered with no effect on the outcome. It then becomes a way for voters to show that they disagree with a proposal, which others can take into account in future decisions once the results are published.

<div align="left"><figure><img src="../../.gitbook/assets/approval-disapproval-options.png" alt="" width="563"><figcaption></figcaption></figure></div>

<br>

**Confidence levels**

A single point per proposal does not let voters show how strongly they feel. Voters could instead choose from several levels of confidence. Each level applies the same voting power, but shows how confident the voter is. Approval could be split into "Strongly approve", "Approve" and "Somewhat approve", each applying the voter's full voting power. The informational disapproval option could be split the same way, into "Somewhat disapprove", "Disapprove" and "Strongly disapprove". A simpler version could offer just "Approve" and "Strongly approve".

<div align="left"><figure><img src="../../.gitbook/assets/approval-disapproval-confidence-variant-options.png" alt="" width="563"><figcaption></figcaption></figure></div>

<br>

**Optional feedback**

Voters could also be asked, optionally, why they approved or disapproved a proposal. Not every voter will want to give feedback, but those who do could provide very useful insight.

Common reasons for approving could include:

* High impact potential
* Good value for money
* Strong supporting evidence
* Strong expertise
* Detailed information

Common reasons for disapproving could include:

* Limited impact potential
* Too expensive
* Weak supporting evidence
* Lack of expertise
* Limited information
* Overly complex
* Infeasible
* High risk

Each decision should set out its own list of likely reasons, so that voters can give their opinions quickly. This information could be very valuable to proposers, helping them see what to improve and why other proposals succeeded. An "Other" option with a text box would let voters give their own feedback.

<figure><img src="../../.gitbook/assets/approval-disapproval-feedback-examples.png" alt=""><figcaption></figcaption></figure>

<br>

**Limiting misuse of disapprovals**

An informational disapproval option stops bad actors voting down competing proposals, but they might still use it to make proposals look bad in the results, hoping that similar proposals are less likely to be chosen in future. One way to reduce this is to publish how people voted without revealing their voting power or wallet addresses. A voter who approved one proposal and disapproved all the others would immediately look suspicious. Publishing this data makes it easier to spot patterns, and to tell malicious voters from constructive ones.

The main concern is privacy. With too few voters, people might be able to work out who voted which way. The more voters there are, and the more varied their voting, the less this matters.
