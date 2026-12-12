---
description: >-
  Voters give each proposal a score, showing how strongly they feel. Score: 15
  out of 15.
---

# Score voting

<div align="left"><figure><img src="../../.gitbook/assets/score-voting.png" alt="" width="150"><figcaption></figcaption></figure></div>

Score voting, also known as evaluative or cardinal voting, lets voters show how strongly they feel by giving each proposal a score. Instead of choosing one proposal or ranking them, voters rate each proposal on its own against a set scale. [Designing score voting](../score-voting-approaches/) explores how to set it up.

<br>

## Example voting systems

* **Approval voting:** voters approve as many proposals as they like, and the proposals with the most approvals win.
* **Disapproval voting (veto voting):** voters vote against as many proposals as they like, and the proposals with the fewest votes against win.
* **Balanced approval voting:** voters vote yes or no on each proposal, and the outcome is decided by net approval: yes votes minus no votes.
* **Score voting (range voting):** voters score each proposal on a scale, such as 0 to 5, and the proposals with the highest total score win.
* **Majority judgement:** voters grade each proposal, such as excellent, good, fair, poor or very poor, and the proposal with the highest median grade wins.
* **Spend voting:** voters have a number of votes to distribute as they wish, and can spend each only once. In one variant, voters choose how many votes to use.
* **Average voting:** each voter chooses a number, and the outcome is the average of all the votes.
* **Median voting:** each voter chooses a number, and the outcome is the middle value when all the votes are put in order.
* **Cumulative voting:** voters have several votes to share between one or more proposals, and the proposals with the most votes win. The number of votes is often tied to the number of positions being filled.
* **Quadratic voting:** voters have a budget of credits to buy votes for proposals. Each extra vote for the same proposal costs more: the cost is the number of votes squared.
* **Conviction voting:** voters allocate points to proposals over time, reflecting the strength of their conviction, and can change their support at any time. The proposal with the most points when a decision threshold is reached wins.
* **Weighted voting:** votes are weighted by criteria such as shares held in a company or the population of a constituency. This is also a form of plurality voting.
* **STAR voting (score then automatic runoff):** voters score each proposal, such as from 0 to 5, and the top two go to an automatic runoff, which the proposal preferred by most voters wins. This is also a form of preference voting.

<br>

## Scores

| Factor                                  | Score            | Why                                                        |
| --------------------------------------- | ---------------- | ---------------------------------------------------------- |
| Binary decision suitability             | 5                | Captures how strongly people feel with little extra effort |
| Single selection decision suitability   | 5                | Expressive, and voters can skip options they have not read |
| Multiple selection decision suitability | 5                | Voters back several proposals as strongly as they wish     |
| **Total**                               | **15 out of 15** |                                                            |

<br>

## Binary decision suitability: Very high

* **Accuracy and expressiveness:** score voting can capture how strongly someone feels about a yes-or-no decision. On a scale of 1 to 4, for example, 1 and 2 could mean disapproval and 3 and 4 approval, with 1 and 4 the strongest. It is one of the most effective ways to make voting more expressive.
* **Time required to take part:** slightly slower than a simple yes-or-no vote, since voters give a more exact opinion, but they still consider just one proposal and pick a score.
* **Voting complexity:** there is no comparing or ranking. Voters consider one proposal and choose a score. It is only slightly more complex than a yes-or-no vote, and much more expressive.

<br>

## Single selection decision suitability: Very high

* **Accuracy and expressiveness:** voters can show how strongly they feel through their scores. Score voting can work better than preference voting when the options are very different from each other and hard to rank, and voters can give several options similar scores.
* **Time required to take part:** voters score the options they choose and can ignore the rest, without comparing every proposal. They decide how much time to spend, and can still give accurate views on the proposals they had time to read.
* **Voting complexity:** stays low, because scores are added up to produce a fair outcome, and voters do not need to rank or compare every option.

<br>

## Multiple selection decision suitability: Very high

* **Accuracy and expressiveness:** voters can give their points to whichever proposals they think matter most, whether they strongly prefer one or like several equally. This should accurately determine which proposals are selected.
* **Time required to take part:** voters do not have to read every proposal to take part, and can score only those they have read. It takes slightly longer than plurality voting, because voters also show how strongly they prefer each proposal.
* **Voting complexity:** voters do not have to rank every proposal, only roughly compare them to decide their scores. They can give similar proposals equal scores, or rank them by score. It is slightly more complex than plurality voting, but more accurate and much more expressive.
