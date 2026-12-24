---
id: 317489d1-2cef-4c07-9a93-e457f03b3093
title: How Have POP Rewards Changed? — From PoW Mining to the Popsicle Upgrade
description: >-
  We’ll examine how mining rewards—which started at 50 POP per block—have
  evolved in Popsicle, moving from a fixed-coefficient PoS model. We’ll compare
  the total daily rewards and the annual return for validators based on the same
  staking amount.
date: '2026-12-24T12:37:42+09:00'
published: true
category: 토크노믹스
tags:
  - Popsicle
locale: en
sourcePath: content/posts/2026-12-24-pop-rewards-pow-to-popsicle.md
sourceHash: 93a49938f7ae2545aab8b2d95aa0d6318992627467dd832215562696e106ae6f
sourceLocale: ko
translationSchemaVersion: markdown-xml-v4
translationSource: deepl
translatedAt: '2026-12-24T04:47:34.177Z'
cover: /uploads/covers/pop-rewards-pow-to-popsicle.webp
---
At 4:32 a.m. on December 24, 2026 (KST), Popsicle was implemented on the Popcateum mainnet. However, the reward multiplier was 6,400 both immediately before and after the fork. At [Epoch 11,000, when the fork began](https://popcornscan.popcateum.org/epochs/11000), the active staked amount used for reward calculations was 428,127 POP. This is the range where users continue to receive the same rewards under the new policy.

**Popsicle adjusts the reward multiplier based on how much POP is staked on the network.** The difference becomes apparent when the staked amount increases. For example, if 500 million POP is staked, the total daily base reward calculated using the previous method would be approximately 2.04 million POP. With Popsicle applied, the reward for the same staked amount is 61,200 POP.

Why does this difference occur? Let’s examine how the criteria for determining rewards have changed since the days of mining POP.

## How much was paid per block during the PoW era?

During the Proof-of-Work (PoW) era, miners received a fixed amount of POP each time they added a block to the main chain. Initially, it was 50 POP, but starting with [block 4,000,000, when Popcorn was implemented](https://github.com/popcateum/go-popcateum/blob/9eb1be56addeb728ca37345aa4d8d44c07268ff9/params/chainspecs/popcateum.json#L14), it was reduced by 40% to 30 POP.

| PoW block range | POP per block | POP per 10,000 blocks |
| --- | ---: | ---: |
| 1–3,999,999 | 50 | 500,000 |
| 4,000,000–8,999,999 | 30 | 300,000 |

Even though the reward per block was the same, the total mining reward varied depending on how many blocks were generated per day. In fact, during the final 24 hours of PoW, 15,635 blocks—from [block 8,984,365](https://popcatscan.popcateum.org/block/8984365) to [block 8,999,999](https://popcatscan.popcateum.org/block/8999999)—were recorded on the main chain.

**15,635 blocks × 30 POP = 469,050 POP per day**

The PoW baseline in the graph below represents this daily base reward. At that time, if a block mined during the same period but forked from the main chain was referenced by another block, both miners were paid [uncle rewards and inclusion rewards](https://github.com/popcateum/go-popcateum/blob/9eb1be56addeb728ca37345aa4d8d44c07268ff9/consensus/ethash/consensus.go#L586-L617). These additional rewards and transaction fees were excluded from the comparison.

## Why did the yield decrease as the staked amount increased in the pre-Popsicle PoS era?

Starting with [block 9,000,000](https://github.com/popcateum/go-popcateum/blob/9eb1be56addeb728ca37345aa4d8d44c07268ff9/params/popcateum.go#L22), the main chain transitioned to Proof-of-Stake (PoS). Validators stake POP and perform roles such as proposing blocks or voting on blocks proposed by other validators in exchange for rewards.

Here, **active staked amount** refers to the sum of the valid balances of validators currently participating in validation. It does not include POP held in wallets or staked funds awaiting activation.

In the [base reward calculation formula](https://github.com/popcateum/poprysm/blob/v7.3.5/beacon-chain/core/altair/reward.go#L15-L68) prior to Popsicle, the reward coefficient was fixed at 6,400. The base reward per 1 POP staked was proportional to this coefficient divided by the square root of the total active staked amount.

For example, let’s assume that while the total staked amount quadrupled from 10 million POP to 40 million POP, your staked amount remained the same.

| Active stake (POP) | Daily total (POP) | Daily reward per POP |
| ---: | ---: | ---: |
| 10,000,000 | 288,000 | 0.0288 |
| 40,000,000 | 576,000 | 0.0144 |

While the base reward paid out by the entire network doubles, the staked funds that share this reward quadruple. **My share is cut in half, while the network’s overall issuance burden increases.** This is why it is difficult to judge how quickly the total supply will grow based solely on a single validator’s rate of return.

## Why Popsicle Changed the Reward Multiplier

We wanted to provide sufficient rewards to early participants while also reducing the burden of new issuance once more POP is staked for validation. In particular, it is difficult to predict in advance when and how much previously mined POP will be staked. If we set a fixed date to reduce rewards, the initial reward period could end before existing miners and new validators have had sufficient time to participate.

We also considered halving the multiplier each time the staked amount reached a certain multiple. In this case, the moment the threshold was exceeded, rewards for existing validators would also be cut nearly in half. Therefore, we decided to retain the existing square root formula and **gradually adjust the multiplier based on the current active staked amount**.

The horizontal axis of the graph below represents active staked amount. 100M refers to 100 million POP.

![The reward coefficient in the existing PoS is fixed at 6,400, while Popsicle applies 4,159 at 200 million POP, 1,491 at 300 million POP, and 193 starting at 500 million POP.](/uploads/posts/pop-rewards/factor.svg)

- **Initial Phase: Up to 40 million POP** The existing multiplier of 6,400 is maintained. This standard remains in effect even if it takes time for existing miners to return or new validators to join.
- **Growth Phase, from over 40 million POP to less than 500 million POP** The coefficient is lowered slowly at first and more rapidly in the middle range. As the POP approaches 500 million, the rate of decrease slows down again.
- **Stability Phase, 500 million POP and above** The coefficient is fixed at 193. From this point on, if the staked amount increases further, the total reward will rise again according to the square root formula, while the reward per 1 POP will decrease.

Although shown as a curve in the graph, the actual coefficient decreases by 1. The [Popsicle Consensus Specification](https://github.com/popcateum/consensus-specs/blob/3101f2460d50417b85edc67a35daffb04fb376c0/specs/popcateum/popsicle.md) converts the growth phase to a range from 0 to 1 and applies 1.5 to the square to determine the rate at which the coefficient decreases. To ensure all nodes obtain the same result, this curve has been pre-calculated based on the [6,207 staking reference value](https://github.com/popcateum/consensus-specs/blob/3101f2460d50417b85edc67a35daffb04fb376c0/specs/popcateum/thresholds.txt). Due to rounding, the exact point where the coefficient first drops from 6,400 to 6,399 is **48,163,004 POP**.

## How much does the daily reward change for the same staking amount?

In the graph below, the blue dashed line and the green solid line show the results of applying different PoS rules to the same staking amount. The horizontal orange line represents the base reward for the last 24 hours of PoW. The value of 1.0M on the vertical axis represents 1 million POP per day.

![Comparison of daily base rewards. Under the existing PoS system, the reward continues to increase as the staking amount rises, while Popsicle pays approximately 950,000 POP around 150 million POP and then decreases to 61,200 POP at 500 million POP. The final day of PoW yields 469,050 POP.](/uploads/posts/pop-rewards/daily.svg)

Let’s look at the range where the staked amount doubles from 100 million POP to 200 million POP. Under the existing method, the daily base reward increases from approximately 910,000 POP to 1,290,000 POP. With Popsicle, it decreases from approximately 890,000 POP to 840,000 POP. In this range, **the rate at which the coefficient decreases is faster than the rate at which the square root of the staked amount increases.**

| Active Stake (POP) | Popsicle factor | Pre-Popsicle (POP/day) | Popsicle (POP/day) |
| ---: | ---: | ---: | ---: |
| 428,127¹ | 6,400 | 59,591 | 59,591 |
| 10,000,000 | 6,400 | 288,000 | 288,000 |
| 40,000,000 | 6,400 | 576,000 | 576,000 |
| 100,000,000 | 6,225 | 910,710 | 885,825 |
| 200,000,000 | 4,159 | 1,287,900 | 836,910 |
| 300,000,000 | 1,491 | 1,577,340 | 367,470 |
| 400,000,000 | 391 | 1,821,420 | 111,240 |
| 500,000,000 | 193 | 2,036,250 | 61,200 |

¹ The first row shows calculations based on the assumption that the active staked amount from the epoch in which the fork occurred is maintained for one day. The remaining rows present hypothetical scenarios based on staking amounts. These figures may differ from actual daily payout records or future staking projections.

## If the coefficient is fixed at 500 million POP, will the rate of return also be fixed?

**Even if the multiplier is fixed, the rate of return will continue to fluctuate.** 500 million POP is the baseline at which the coefficient was designed to target a base reward rate of around 4.5% per year. At this point, applying a coefficient of 193 results in an annual simple interest rate (APR) of approximately 4.47%. For example, if you maintain an effective balance of 1,000 POP for one year, the base reward would be approximately 44.68 POP.

| Active Stake (POP) | Pre-Popsicle APR | Popsicle APR |
| ---: | ---: | ---: |
| 10,000,000 | 1,051.20% | 1,051.20% |
| 40,000,000 | 525.60% | 525.60% |
| 100,000,000 | 332.41% | 323.33% |
| 200,000,000 | 235.04% | 152.74% |
| 300,000,000 | 191.91% | 44.71% |
| 400,000,000 | 166.20% | 10.15% |
| 500,000,000 | 148.65% | 4.47% |
| 2,000,000,000 | 74.32% | 2.23% |

The last row is an example where the deposit amount is assumed to be four times 500 million POP to illustrate the effect of the square root. In both cases, the coefficient is 193. The total daily base reward doubles from 61,200 POP to 122,400 POP, while the APR is halved from approximately 4.47% to 2.23%. **Even during the stabilization period, the lower bound of the APR is not guaranteed.**

### Calculation Basis for the Chart

According to the [Poprysm v7.3.5 Mainnet Settings](https://github.com/popcateum/poprysm/blob/v7.3.5/config/params/popcateum.yaml#L33-L39), one slot is 6 seconds, and one epoch consists of 32 slots. There are 450 epochs per day, totaling 164,250 epochs over 365 days. We applied integer square roots and division in the same order as in [Basic Reward Calculation](https://github.com/popcateum/poprysm/blob/v7.3.5/beacon-chain/core/altair/reward.go#L47-L68).

- The **total daily base reward** is calculated by multiplying the base reward per epoch per 1 POP by the total active deposit amount and 450. In the table, values are rounded to the nearest 1 POP.
- **APR** is the simple annualized rate of return calculated by converting the base reward per 1 POP per epoch to a 365-day period. It assumes that rewards are not reinvested and that both the total active staked amount and my valid balance remain constant.
- **Actual payout** varies depending on the validator’s voting performance, block proposal opportunities, participation in the synchronization committee, penalties, and other factors. The table is based on the base reward when a validator performs all assigned tasks normally and does not reflect transaction fees, operational costs, or POP price fluctuations.

## Expected Questions and Answers

### Do existing validators need to stake POP again?

No. According to the [Popsicle Upgrade Guide](https://github.com/popcateum/poprysm/blob/v7.3.5/tools/popsicle/README.md), existing staked funds and validator keys will remain in use. The same reward rules will apply on Gloas thereafter.

### If the staked amount decreases, will the reward multiplier increase again?

Yes. The [value used to calculate the coefficient](https://github.com/popcateum/poprysm/blob/v7.3.5/beacon-chain/core/altair/popsicle.go) is the active staked amount for each epoch. For example, if the staked amount decreases from 500 million POP to 400 million POP due to validators leaving, the coefficient will increase from 193 to 391.

### If rewards decrease, does the total POP supply also decrease?

If the reward decreases, the amount of newly issued POP will decrease accordingly. Changes in the total supply must be evaluated by considering factors such as new issuance and burn rates over the same period. Popsicle does not fix the maximum supply or the annual inflation rate.

Hosting service used for this post: Codex · AI model: GPT-6.
