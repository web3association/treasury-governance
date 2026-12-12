---
description: >-
  How five families of voting systems score across different kinds of decision,
  and why score voting works best.
---

# Voting approaches compared

The voting approach a network adopts affects how accurately votes capture what people think, and how freely voters can express their preferences. It also affects how long voting takes and how complex each decision is. The focus here is on approaches suited to Web3 networks used around the world. The larger a network becomes, the more important it is to keep voting simple, because taking part has a real cost for voters, and complex voting raises the risk of poor decisions.

Every approach here can be built on-chain as part of a network's governance process, so they are not compared on how hard they are to run. That matters much more for [voting power approaches](../voting-power-approaches/), where execution complexity varies widely.

<br>

## The five approaches

Some of these approaches overlap, and many voting systems belong to more than one.

* [**Plurality voting**](plurality-voting.md)**.** The proposal with the most votes wins, even without a majority.
* [**Majority voting**](majority-voting.md)**.** A proposal must win a majority of votes, in the first vote or a later round.
* [**Proportional voting**](proportional-voting.md)**.** The outcome is shared out in proportion to the votes each proposal receives.
* [**Preference voting**](preference-voting.md)**.** Voters rank proposals in order of preference instead of choosing just one.
* [**Score voting**](score-voting.md)**.** Voters give each proposal a score, showing how strongly they feel about it.

<br>

## Scores

Each approach is scored out of 5 on how well it suits three kinds of decision, all treated as very important, giving a maximum total of 15. [How voting approaches are scored](voting-factors-for-consideration.md) explains each one.

<figure><img src="../../.gitbook/assets/voting-approaches.png" alt=""><figcaption></figcaption></figure>

| Approach            | Binary decisions | Single selection decisions | Multiple selection decisions | Total |
| ------------------- | ---------------- | -------------------------- | ---------------------------- | ----- |
| Plurality voting    | 1                | 4                          | 4                            | 9     |
| Majority voting     | 5                | 3                          | 1                            | 9     |
| Proportional voting | 1                | 1                          | 2                            | 4     |
| Preference voting   | 1                | 4                          | 2                            | 7     |
| Score voting        | 5                | 5                          | 5                            | 15    |

<br>

## Main findings

<br>

**Plurality voting is simple and can suit multiple selection decisions**

Voters simply pick the proposals they support. That simplicity is its main strength, but it cannot capture how strongly people feel.

<br>

**Majority voting suits binary decisions but struggles with more options**

A yes-or-no decision naturally produces a majority, so majority voting works well for simple decisions where a majority outcome is expected and required. The more options there are, and the more proposals can be selected, the harder it is for each to reach a majority. In multiple selection decisions, voters cannot be expected to read and understand every proposal.

<br>

**Proportional voting only suits specific decisions**

Few of the example Web3 decisions suit a proportional outcome. Choosing groups of contributors or delegated representatives could, but this tends to centralise decisions within those groups.

<br>

**Preference voting works when there are only a few options**

Ranking proposals can identify the most preferred one very accurately. It suits single selection decisions with a limited number of options that are not too hard to compare.

<br>

**Score voting is expressive and works for every kind of decision**

Score voting lets voters show how strongly they feel about each option, which is useful even for a yes-or-no decision. The main care needed is keeping the scoring simple to understand, as it is slightly more complex than plurality voting. Because it works for every kind of decision, a network could use a similar approach throughout, and fewer voting approaches make it easier and quicker for people to take part. [Designing score voting](../score-voting-approaches/) works through how to set it up.
