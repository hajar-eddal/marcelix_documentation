# Marcelix — Creator rewards and payouts

Marcelix rewards qualifying paid creative reuse rather than passive attention. Participation is optional; earnings are variable, not wages or guaranteed income.

## 1. When a remix earns

A successful remix must use eligible purchased-credit funding, remix another creator's published work and satisfy the applicable rules. Free welcome credits, historical promotional bonuses and converted reward credits do not generate new reward entitlement. Self-remixes, failed jobs and invalid or refunded payments do not qualify.

Purchased credits are consumed before promotional credits in the current flow. For mixed funding, only eligible purchased revenue counts while the entire actual generation cost is deducted.

## 2. Profit sharing

Let $R$ be eligible purchased-credit revenue and $C$ actual AI generation cost, both in USD.

$$
P=\max(0,0.8R-C)
$$

$$
W_{\mathrm{creator}}=0.8P,\qquad W_{\mathrm{platform}}=0.2P
$$

The first 20% of eligible revenue is an allowance for payment and operations. The remaining positive margin after generation cost is split 80:20. The creator receives 80% of that margin, **not 80% of gross sales**.

```mermaid
flowchart LR
    A["$1 eligible revenue"] --> B["$0.20 allowance"]
    A --> C["$0.20 AI cost (example)"]
    A --> D["$0.60 positive profit"]
    D --> E["$0.48 creator"]
    D --> F["$0.12 Marcelix"]
```

| Eligible revenue | Actual AI cost | Creator reward | Platform share |
| ---: | ---: | ---: | ---: |
| $1.00 | $0.20 | $0.48 | $0.12 |
| $1.00 | $0.60 | $0.16 | $0.04 |
| $1.00 | $0.80 | $0 | $0 |
| $1.00 | $1.10 | $0 | $0 |

Examples assume eligible successful activity. A zero reward does not imply that the underlying generation has no cost.

## 3. Earnings at different scales

Suppose a creative concept averages **$0.40 per qualifying paid remix**. This hypothetical amount is not a fixed rate or actual creator result.

| Qualifying paid remixes | Illustrative gross creator rewards |
| ---: | ---: |
| 100 | $40 |
| 1,000 | $400 |
| 10,000 | $4,000 |
| 100,000 | $40,000 |
| 1,000,000 | $400,000 |
| 5,000,000 | $2,000,000 |
| 10,000,000 | $4,000,000 |
| 17,500,000 | **$7,000,000** |

Actual earnings may be lower, higher or zero; demand and paid participation are not guaranteed. These figures exclude withdrawal fees, corrections and taxes.

### The $7 million scale illustration

What would it take for a creator or a portfolio of creations to accumulate $7 million in rewards? At a hypothetical average of $0.40 per qualifying paid remix:

$
17{,}500{,}000 \times \$0.40=\$7{,}000{,}000
$

```mermaid
xychart-beta
    title "Hypothetical creator reward scaling — millions of USD"
    x-axis ["1M", "5M", "10M", "17.5M"]
    y-axis "Rewards (USD millions)" 0 --> 7
    bar [0.4, 2, 4, 7]
```

| Average reward per eligible paid remix | Paid remixes needed to reach $7M |
| ---: | ---: |
| $0.10 | 70,000,000 |
| $0.20 | 35,000,000 |
| $0.40 | 17,500,000 |
| $0.80 | 8,750,000 |

This is a mathematical scale illustration, not an actual payout, a forecast, an estimated conversion rate, or a claim that any creator has reached this amount. It extrapolates the $0.40 illustrative average in the [public earning guide](https://www.marcelix.com/blog/earn-money-from-ai-creations). Every counted remix must be successful, eligible and funded by qualifying purchased credits; its actual reward is calculated individually from positive distributable profit. Gross creator rewards are shown before applicable fees, corrections and taxes. Views and free remixes do not count toward this scenario.

## 4. From reward to available balance

```mermaid
stateDiagram-v2
    [*] --> Pending
    Pending --> Available: Seven days and final cost confirmed
    Pending --> Adjusted: Valid correction
    Available --> Converted: Use for generation
    Available --> Held: Confirm transfer request
    Held --> TransferredToWhop: Confirmed processing
    Held --> Available: Released if appropriate
    Available --> Adjusted: Applicable reversal
    Converted --> [*]
    TransferredToWhop --> [*]
```

A pending reward is not immediately usable. The minimum seven-day period, final billing confirmation and any required review must be satisfied. Refunds, disputes and policy corrections may affect balances, including amounts already used.

## 5. Two uses of one balance

| | Convert for creation | Transfer to Whop |
| --- | --- | --- |
| Value | One reward credit represents $0.01 | Same reward value |
| Conversion | 1:1 to generation credits | Minimum 2,500 available reward credits ($25) |
| Example: 2,500 reward credits | 2,500 generation credits | $25 before fees |
| Result | Cannot later be cashed out or generate new rewards | Subject to account readiness, quote and review |

Historical reward points remain separately governed by their original terms.

## 6. Whop transfer and external withdrawal

1. Open Creator Rewards and choose the withdrawal setup. Connect your own Whop account even if your earnings are zero.
2. Complete required verification on Whop's secure pages. Never send identity documents or bank details to support.
3. Check the available balance, verified email, account readiness and transfer availability.
4. Choose whole reward credits, review the quote and explicitly confirm once.
5. Track the request while funds are held and reviewed. Only one request may be open.
6. After confirmed transfer, check the connected Whop balance and separately request an available external withdrawal.

The current estimated transfer fee is 3%, rounded up to a cent. At $25 the illustrative fee is $0.75 and the amount reaching Whop is $24.25, before separate external withdrawal fees. The actual receipt records processed amounts; the accepted reward deduction does not increase.

The 2–4 business day review and processing target is not a guarantee. Country support, verification, fees and bank arrival depend on Whop and the destination. A transfer to Whop is not a completed bank deposit.

## 7. Practical creator tips

- Make designs people can personalize with their own authorized images or products.
- Demonstrate different versions and link the original post when sharing on Shorts, Reels or TikTok.
- Explain what reference to upload and what the remix is intended to change.
- Compare actual remix activity, not views alone. Check real settled reward values before estimating income.
- Never self-remix, coordinate artificial activity or treat free credits as cash-generating funding.
- Decide deliberately whether to reinvest available rewards or request a transfer.

Official sources: [Rewards policy](https://www.marcelix.com/creator-rewards-policy), [Help](https://www.marcelix.com/help), [Earning guide](https://www.marcelix.com/blog/earn-money-from-ai-creations), [Whop guide](https://www.marcelix.com/blog/creator-rewards-and-whop-payments), [First post to bank account](https://www.marcelix.com/blog/from-your-first-ai-post-to-your-bank-account).

[Return to README](../README.md)

Updated 4 December 2026. Current live rules and accepted quotes govern actual transactions.
