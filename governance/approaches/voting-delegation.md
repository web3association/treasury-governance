---
description: >-
  Why Web3 networks need flexible voting delegation, and the main ways to build
  it.
---

# Designing voting delegation

Voting delegation is an important part of a voting system that meets the needs and preferences of every voter.

<br>

## Why delegation is inevitable

Ideally, everyone would vote on every decision that affects them. In practice that rarely happens: many people do not even vote in elections held every few years. Some would rather spend their time elsewhere, some disagree with the voting system, and others prefer to leave the responsibility to someone else.

Nobody can force a large population to make every decision themselves. A voter can always copy someone else's choice, and even if people were monitored as they voted, nothing stops them talking to others beforehand and copying their decisions.

A Web3 network should therefore let anyone delegate their voting power to others. Building delegation into the network itself makes voting behaviour visible. Without it, it is much harder to know whether people are voting on their own opinion or copying someone else's.

Delegation data could be very valuable for understanding governance, for example by showing what share of voting power is delegated for each type of decision.

<br>

## Why delegation needs to be flexible

A Web3 network cannot easily stop people building systems on top of it that allow voting behaviour it did not intend.

For example, if a network does not let voting power be split between options, a wallet could spread someone's coins across several wallets, so that they can put exactly the voting power they want behind each option.

The same goes for how many people someone delegates to. If someone wants to delegate to three people but the network only allows one, they can manage several wallets, each weighted towards a different person. Wrapped wallets could make managing several wallets effortless.

Web3 networks benefit from simply making it easy for people to delegate their voting power exactly as they want, whether to one person, an organisation or several people. Flexible delegation also produces valuable on-chain data showing how people actually take part in governance.

People might like to split their voting power between several people for the same decision, or to delegate to one person or group per decision. Whatever they prefer, the easier it is to see how people vote, the easier it is to understand participation and usage.

<br>

## Ways to delegate

The simplest approach is to let someone delegate all their voting power to one other person. But that gives voters little control. They might want to vote on some decisions themselves, let one person vote on others, and leave the rest to a friend they trust. Voters benefit from being able to delegate their voting power exactly as they want.

<br>

**Priority-ranked delegation**

A voter could delegate to people in order of priority. For example, they could delegate to two people but prefer the views of one. The vote of the top-priority person is used, and if they do not vote, the next person's vote is used, and so on.

A voter's own vote would usually take top priority by default. Someone who delegates to another person usually agrees with that person's decisions, which is why they chose them. When they disagree, they can cast their own vote, which takes priority. Voters then only need to step in when their view differs from their delegate's.

<br>

**Percentage-weighted delegation**

Voting power could be split between several people, such as a large share to one person and small shares to several others. This can stop any one person gaining too much voting power, because people can easily spread theirs across many people they trust and agree with.

If a delegate does not vote, the voting power they would have used could be shared among the delegates who did, in proportion to their shares. This makes sure a voter's voting power is always fully used.

<br>

**Averaged-outcome delegation**

Voting power could follow the average outcome of the people someone delegates to. If someone delegates to three people, and two vote for option A while one votes for option B, all their voting power goes to option A.

This approach needs voters to delegate to an odd number of people, and in decisions with several options there may still be no majority among the delegates. Percentage-weighted delegation avoids both problems, so it is better in many cases.

<br>

## Grouping decisions for delegation

A good delegation system lets people delegate their voting power as precisely as they want, so the finer the control over what they delegate, the better.

<br>

**Defined decision types**

The network's main job in supporting delegation is to define each type of decision clearly. In programming this is often done with an enum, where each type of decision is given a fixed value. If every governance decision has a defined type, voters can be given full control over delegating their voting power for each type.

<br>

**Single-tier groupings**

Once each decision has a defined type, types can be grouped under headings. For example, several types of decision might relate to monetary policy, and someone could group them so that people can delegate them all at once.

The network does not need to create or manage these groupings. Wallets could let people make their own groupings or use other people's. As long as decision types are clearly defined, many different groupings are possible, and they help people delegate quickly rather than choosing each decision type by hand.

<br>

**Multiple-tier groupings**

Multiple-tier groupings extend single-tier ones. For example, a large grouping of funding process decisions could contain a smaller grouping of contributor selection decisions. Groupings within groupings let people delegate even more quickly, and exactly as they prefer.
