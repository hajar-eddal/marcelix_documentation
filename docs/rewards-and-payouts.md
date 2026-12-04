# Marcelix: Creator rewards and payouts

Marcelix gives AI artists a way to build durable creative value. Original images and videos can become reusable concepts that continue earning rewards through qualifying paid remixes, with the source creator receiving 80% of positive distributable profit.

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

### Model-specific earnings: $7.37 million at one million paid remixes

Marcelix's earnings calculator illustrates how the economics of different creative formats can vary substantially. The founder's published calculator examples use these two configurations:

| Configuration | 1,000 paid remixes | 10,000 paid remixes | 100,000 paid remixes* | 1,000,000 paid remixes* |
| --- | ---: | ---: | ---: | ---: |
| Nano Banana Pro, 1K image | $104 | $1,040 | $10,400 | $104,000 |
| Seedance 2.5, 1080p, 30-second video | $7,372 | $73,721 | $737,210 | **$7,372,100** |

*The last two columns extend the published 10,000-remix calculator estimates at the same configuration and reward rate.

```mermaid
xychart-beta
    title "Seedance 2.5: creator rewards at scale (USD)"
    x-axis ["10K", "100K", "500K", "1M"]
    y-axis "Creator rewards ($)" 0 --> 8000000
    bar [73721, 737210, 3686050, 7372100]
```

For the Seedance 2.5 example, the implied creator reward is approximately $7.3721 per eligible paid remix:

$$
\frac{73{,}721}{10{,}000}\times 1{,}000{,}000=7{,}372{,}100
$$

The significance is the economic lifetime of the creative idea. A creator develops a distinctive video concept once, publishes it, and earns from qualifying paid participation as others make their own versions. More expensive generation configurations can have different reward amounts from image workflows. These are model-specific calculator estimates before withdrawal fees, not historical earnings.

Explore the [Marcelix Creator Rewards calculator](https://www.marcelix.com/creator-rewards) and the founder's [published model examples](https://medium.com/%40hajareddal/how-to-make-money-with-ai-generated-images-and-videos-db8145970435).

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
