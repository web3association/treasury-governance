---
description: >-
  Voting power depends on how many coins a voter has staked or locked. Score:
  10.5 out of 15.
---

# Locked wealth-based

<div align="left"><figure><img src="../../.gitbook/assets/voting-power-locked-wealth-based.png" alt="" width="150"><figcaption></figcaption></figure></div>

With locked wealth-based voting power, voting power depends on how many coins a voter has locked. Locked coins could be staked coins, or coins locked for a set time for particular treasury and network decisions. This improves on plain wealth-based voting, because voters cannot buy a large number of coins to sway a vote and sell them straight afterwards.

<br>

## Scores

| Factor                           | Score              | Why                                                                |
| -------------------------------- | ------------------ | ------------------------------------------------------------------ |
| Execution and scaling complexity | 5                  | Holdings and locks are on-chain, and locking stops sudden swings   |
| Fairness for network decisions   | 3                  | Voters live with the results, but large holders keep their control |
| Fairness for treasury decisions  | 2.5                | Harder to abuse, but still counts coins held, not tax paid         |
| **Total**                        | **10.5 out of 15** |                                                                    |

<br>

## Execution and scaling complexity: Very low

All the data needed to see how many coins each wallet holds is on-chain, and locking coins is simple to add. Locking coins for important decisions removes the risk of wallets suddenly changing size before a vote. The approach can scale to a very large number of voters.

<br>

## Fairness for network decisions: Moderate

Voters whose coins are locked share in the results of their decisions, good or bad. If they cannot vote maliciously and then sell up, they have more reason to make decisions that protect and grow the value of their locked coins. Otherwise it has the same weakness as wealth-based voting: it becomes less fair as tax becomes a more important reason the network survives and grows.

<br>

## Fairness for treasury decisions: Low

Locking coins makes it harder for malicious actors to suddenly sway a treasury decision and waste the treasury's assets, so it is slightly fairer than plain wealth-based voting. It still has the same long-term problem: large holders need contribute nothing more, yet would have permanent influence over how other people's tax is spent, rather than the people who actually paid it.
