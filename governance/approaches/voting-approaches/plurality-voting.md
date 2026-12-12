---
description: >-
  The proposal with the most votes wins, even without a majority. Score: 9 out
  of 15.
---

# Plurality voting

<div align="left"><figure><img src="../../.gitbook/assets/plurality-voting.png" alt="" width="150"><figcaption></figcaption></figure></div>

With plurality voting, the proposal with the most votes wins, whether or not it has a majority.

<br>

## Example voting systems

* **First-past-the-post (FPTP):** the proposal with the most votes wins, even without a majority.
* **Block voting:** voters have as many votes as there are positions to fill, and the proposals with the most votes fill them.
* **Single non-transferable vote (SNTV):** each voter casts one vote in a decision with several positions, and the proposals with the most votes fill them.
* **Limited voting:** each voter has fewer votes than there are positions to fill, and the proposals with the most votes fill them. This is also a form of proportional voting.

<br>

## Scores

| Factor                                  | Score           | Why                                                              |
| --------------------------------------- | --------------- | ---------------------------------------------------------------- |
| Binary decision suitability             | 1               | With two options and one winner, it becomes majority voting      |
| Single selection decision suitability   | 4               | Quick and simple, but cannot show how strongly people feel       |
| Multiple selection decision suitability | 4               | Voters back the proposals they choose without reviewing them all |
| **Total**                               | **9 out of 15** |                                                                  |

<br>

## Binary decision suitability: Very low

With only two options and one winner, plurality voting becomes majority voting, so it is not a suitable choice for a binary decision. Time and complexity are therefore not relevant.

<br>

## Single selection decision suitability: High

* **Accuracy and expressiveness:** some decisions, such as setting a tax rate, coin supply, inflation rate or lock-up period, could have many possible numeric options. There is often no right answer, only trade-offs and preferences, so a majority may be hard to reach. Plurality voting works well when there are many options and preferences vary widely. Its weakness is that it ignores how strongly people feel, and sometimes a proportional outcome would serve better than a single winner.
* **Time required to take part:** this should be the quickest approach, because no majority is needed. Voters choose the options they prefer, and a single round produces an outcome.
* **Voting complexity:** one of the least complex approaches. Voters simply say yes or no to each proposal, with no ranking or scoring, and complexity barely grows as the number of options increases.

<br>

## Multiple selection decision suitability: High

* **Accuracy and expressiveness:** voters can choose any proposals they support, but can only show which ones, not how strongly they support them.
* **Time required to take part:** voters only choose the options they prefer, without needing to rank or understand every proposal.
* **Voting complexity:** complexity grows only in line with the number of options. Voters need only read the proposals they want to review, when they have time.
