<p align="center">
  <a href="https://www.marcelix.com"><img src="./assets/logo-512.png" alt="Marcelix" width="112" /></a>
</p>

<h1 align="center"><a href="https://www.marcelix.com">Marcelix</a></h1>

<p align="center"><strong>Social media for the generative AI era.</strong></p>
<p align="center">Create original work. Make it remixable. Share in the value it creates.</p>

<p align="center">
  <a href="https://www.marcelix.com"><img alt="Product — Live" src="https://img.shields.io/badge/Product-Live-22c55e?style=flat-square"></a>
  <a href="https://www.marcelix.com/models"><img alt="Models — 16 listed" src="https://img.shields.io/badge/Models-16%20listed-6366f1?style=flat-square"></a>
  <a href="https://www.marcelix.com/creator-rewards-policy"><img alt="Creator share — 80% of positive distributable profit" src="https://img.shields.io/badge/Creator%20share-80%25%20of%20positive%20profit-0ea5e9?style=flat-square"></a>
  <a href="https://github.com/hajar-eddal"><img alt="Independent development" src="https://img.shields.io/badge/Development-Independent-64748b?style=flat-square"></a>
</p>

<p align="center">
  <a href="https://www.marcelix.com">Explore</a> ·
  <a href="https://www.marcelix.com/full-guide">Creator guide</a> ·
  <a href="https://www.marcelix.com/models">Models</a> ·
  <a href="https://www.marcelix.com/creator-rewards-policy">Rewards policy</a> ·
  <a href="https://www.marcelix.com/about">About</a>
</p>

---

## 01 — A different model for social media

Generative AI has changed how media is produced. The way media is distributed, reused and credited has not changed nearly as much.

A compelling image or video can reach thousands of people, inspire new work and travel across multiple platforms without leaving a durable connection to its origin. Even when people can reproduce a creative effect, the process often requires rebuilding prompts, collecting references and configuring generation tools independently.

**Marcelix is an independent AI-native social platform that connects creation, distribution, participation and creator economics in one product.** Its central design decision is to make a published creation a starting point for further creation, not just an endpoint for consumption.

The aim is to make generative media participatory by default where the creator permits it, without requiring creators to surrender their private instructions or references to the public.

| Conventional content workflow | Marcelix's design |
| --- | --- |
| Generate elsewhere, export, then upload | Creation and publishing within one platform |
| Discover a visual, manually reconstruct its recipe | Start from a supported source through Remix |
| Treat visibility and reuse as one decision | Separate publishing, remix permissions and prompt exposure |
| Rely on captions or external links for credit | Preserve an explicit connection to the remixed post |
| Measure attention alone | Connect qualifying paid reuse to creator rewards |

## 02 — Public documentation and scope

This repository documents the publicly observable behavior of [Marcelix](https://www.marcelix.com): its creative tools, social discovery, remix semantics, reference handling, attribution, and reward economics.

For developers and product designers, it also explains the design problems that appear when generative AI, user-generated media and real financial balances coexist in a social product. Conceptual schemas, diagrams and numerical examples are included to make these problems easier to reason about.

This is **not** the production source repository, an SDK, or an independently deployable implementation. Schemas and state diagrams below are explanatory abstractions rather than claims about private database tables or service topology. Repository use remains governed by [LICENSE](./LICENSE).

## 03 — Public product activity

Marcelix is a live product, not a landing-page-only concept. Its public feed provides observable examples of discovery and creative reuse across multiple creator profiles.

The following is a snapshot of public counters displayed on **4 December 2026**, not an estimate of private analytics:

| Published creation | Displayed views | Displayed remix count |
| --- | ---: | ---: |
| Minecraft Effects | 15.8K | 33 |
| Gold Teeth Rap Portrait Effect | 15.4K | 18 |
| Euphoria Effect | 14.3K | 15 |
| Horror Reddit Stories YouTube Thumbnail | 15K | 31 |
| Netflix Best Shows YouTube Thumbnail | 13.6K | 25 |

Source: [Marcelix public feed](https://www.marcelix.com/). Counters change over time. They are post-level activity indicators, not unique users, revenue, package downloads or verified paid transactions.

### Follow a real creative lineage

[Cartoon trailer — The blue Cat](https://www.marcelix.com/post/fa85a896d0d2/hajareddal-cartoon-trailer-the-blue-cat) provides a directly inspectable example. At the time of review, its page displayed 19.6K views and one published derivative creation. The original and derivative used different video models, illustrating why attribution should attach to the creative relationship rather than to a single model vendor. Historical model labels do not imply current generation availability.

```mermaid
flowchart LR
    A[Original: The Blue Cat] -->|Remix| B[Derivative trailer]
    A --> C[Original creator profile]
    B --> D[Derivative creator profile]
    B -->|References source| A
```

## 04 — The creative object

A remix-native post has more meaning than the media file it displays. It brings together creative output, an author, permissions, discovery metadata and a possible connection to earlier work.

One conceptual representation is:

```ts
// Explanatory conceptual schema, not production code or an API.
type CreativePost = {
  id: string;
  creatorId: string;
  media: { kind: "image" | "video"; uri: string };
  modelLabel: string;
  visibility: "private" | "public";
  remix: {
    sourcePostId?: string;
    studioSupported: boolean;
    fastAllowed: boolean;
    fastSupported: boolean;
  };
  promptVisibility: "public" | "hidden";
  tags: string[];
};
```

The schema illustrates an important principle: **publishing is not the same as authorizing every type of reuse, and authorizing reuse is not the same as disclosing creative instructions.**

| Concern | Design question |
| --- | --- |
| Visibility | Can this creation be discovered publicly? |
| Attribution | Who created it, and what published source inspired it? |
| Remix capability | Which source-based workflows are actually supported? |
| Fast permission | Has the creator allowed the supported Fast workflow? |
| Prompt privacy | Which instructions, if any, can a viewer read? |
| Reward eligibility | Does a particular successful paid remix qualify financially? |

These concerns should remain independently understandable even when they are presented together in a single post interface.

## 05 — Create, publish, discover, remix

```mermaid
flowchart TD
    A[AI Studio] --> B[Private generation]
    M[My Assets and direct uploads] --> A
    B --> C{Creator chooses next action}
    C -->|Refine| A
    C -->|Save reference| M
    C -->|Publish| D[Public creation]
    D --> E[Feed, tags and creator profiles]
    E --> F[Viewer discovers source]
    F --> G{Supported remix path}
    G -->|Fast available| H[Fast Remix]
    G -->|Studio supported| I[Studio Remix]
    H --> J[Private derivative]
    I --> J
    J -->|Publish if desired| D
    J --> K{Qualifying paid reuse?}
    K -->|Yes| L[Creator reward calculation]
    K -->|No| N[No creator reward]
```

Discovery turns creative output into a distribution surface. Remix turns discovery into participation. Attribution ensures that participation does not erase the source. The economic system can then reward eligible reuse independently of whether a derivative is eventually published.

The diagram is a product-level model; it does not assert a specific internal event architecture.

## 06 — Two remix experiences, one creative relationship

| | Fast Remix | Studio Remix |
| --- | --- | --- |
| Audience | People who want a personalized version with minimal setup | Creators who want explicit creative control |
| Entry | A post with the supported and permitted Fast workflow | A post with a supported Studio workflow |
| Instructions | No manual prompt required | Editable remix instructions |
| Inputs | Compatible uploads or saved media | Authorized source and compatible references |
| Settings | Managed by the supported Fast workflow | User-adjustable supported controls |
| Output | Private creation linked to the source | Private creation linked to the source |

Fast is not an alternate prompt marketplace. It reduces the number of decisions a remixer must make. Studio retains the flexibility to intentionally change the result. Public captions and original prompts are not a substitute for the controls of the chosen workflow.

**Example:** a creator publishes a cinematic character portrait. A viewer supplies a permitted personal portrait for a supported Fast remix; another viewer chooses Studio to alter its visual treatment. Both begin from the same published source, but the interactions serve different levels of creative control. Exact visual reproduction is not guaranteed.

Source: [Remix guide](https://www.marcelix.com/full-guide) and [Help Center](https://www.marcelix.com/help).

## 07 — Multimodal references and creative continuity

My Assets provides a personal library of reusable media. Collections help organize a project, while the `@` picker binds a reference to an individual file rather than to an ambiguous group of assets. Temporary uploads are also supported. Changing models preserves the draft and exposes incompatibilities for resolution instead of silently discarding them.

```mermaid
flowchart LR
    A[Personal asset collections] --> C[Individual file selection]
    B[Direct uploads] --> C
    C --> D[Bound references]
    E[Prompt or remix instructions] --> F[Creative operation]
    D --> F
    G[Selected model and workflow] --> F
    F --> H{Compatibility and quote}
    H -->|Valid| I[Submit generation]
    H -->|Needs adjustment| J[Resolve input conflict]
    J --> F
```

A useful conceptual distinction is between **what a reference represents** and **how an operation is permitted to use it**. A portrait can guide appearance, a frame can guide composition at a temporal boundary, and a video can guide motion or serve as an editing source. These roles are not universally interchangeable.

| Video operation | Intended use |
| --- | --- |
| Frame-guided generation | Establish supported temporal endpoints |
| Keyframes | Provide ordered visual guidance where supported |
| Motion | Recreate a performance using compatible motion and appearance inputs |
| Edit | Transform a supported existing media source |

A model's availability does not imply support for every input combination, duration, audio mode or resolution. See [the creator guide](https://www.marcelix.com/full-guide) for current user-facing controls.

## 08 — Privacy, provenance and social discovery

Creative privacy is a product requirement, not merely a visibility setting. A finished public output does not grant other users access to its owner's private media collection. Prompt disclosure and public media visibility must be treated separately. An authorized remix can reuse a supported public source without exposing unrelated private references.

Marcelix's [privacy policy](https://www.marcelix.com/privacy) describes processing by third-party generation services when needed to fulfill a request. Public prompt privacy should therefore not be confused with a guarantee that prompts are never processed by external providers.

### Attribution as a directed graph

A useful way to reason about creative provenance is a directed graph $G=(V,E)$, where vertices are published creations and an edge points from a derivative to the post it remixes.

```mermaid
flowchart LR
    B[Creator B: remix] -->|Source| A[Creator A: original]
    C[Creator C: remix of B] -->|Source| B
    D[Creator D: another remix] -->|Source| A
```

If $p(v)$ denotes the direct source of a derivative $v$, the recipient of a qualifying creator reward is the owner of $p(v)$, not automatically every ancestor in the graph. Historical attribution and a financial reward are related but distinct concepts.

### Discovery beyond the generation tool

Feeds, creator profiles, tags, follows, saves, comments and other social interactions give a creation an audience beyond the Studio. Tags connect related creative ideas and make repeatable formats discoverable. The long-term design opportunity is a network in which an idea can develop through multiple interpretations rather than disappearing into a stream of isolated outputs.

## 09 — Creator economics: from reuse to value

Marcelix's current policy allocates **80% of positive distributable profit to the directly remixed creator and 20% to Marcelix** for qualifying new paid remixes. This is not an 80% share of gross customer spending.

### Formal reward model

For one successful qualifying generation, let:

- $q$ = purchased credits eligible for creator rewards;
- $R=0.01q$ = qualifying revenue, in USD;
- $C$ = full actual generation cost, in USD;
- $A=0.20R$ = payment and operations allowance;
- $P$ = positive distributable profit.

$$
P=\max(0,R-A-C)=\max(0,0.8R-C)
$$

$$
W_{creator}=0.8P,\qquad W_{platform}=0.2P
$$

For an ineligible remix, the creator reward is zero. The reward formula is piecewise: the positive-profit branch applies only after the eligibility conditions are met. The break-even generation cost for a positive reward is $C<0.8R$.

### Worked examples

| Scenario | Eligible revenue | Allowance | Actual cost | Creator reward | Platform profit share |
| --- | ---: | ---: | ---: | ---: | ---: |
| Positive margin | $1.00 | $0.20 | $0.20 | **$0.48** | $0.12 |
| Smaller margin | $1.00 | $0.20 | $0.60 | **$0.16** | $0.04 |
| Break-even | $1.00 | $0.20 | $0.80 | $0.00 | $0.00 |
| Cost exceeds available margin | $1.00 | $0.20 | $1.10 | $0.00 | $0.00 |
| Mixed funding: 40 purchased credits | $0.40 | $0.08 | $0.25 | **$0.056** | $0.014 |
| Promotional-only funding | $0.00 | $0.00 | $0.25 | $0.00 | $0.00 |

Illustrative calculations, not guaranteed model prices or settled earnings. A zero positive-profit share does not mean a generation has no operating loss.

```mermaid
flowchart TD
    A[Successful remix] --> B{Qualifying purchased funding and eligible reuse?}
    B -->|No| Z[No reward]
    B -->|Yes| C[Calculate eligible USD revenue]
    C --> D[Deduct allowance and actual AI cost]
    D --> E{Positive remainder?}
    E -->|No| Z
    E -->|Yes| F[Distributable profit]
    F -->|80 percent| G[Direct source creator]
    F -->|20 percent| H[Marcelix]
```

### Repeated reuse is a variable economic opportunity

Across $n$ qualifying remixes with distinct revenues and costs, total creator earnings are:

$$
W_{total}=\sum_{i=1}^{n}0.8\max(0,0.8R_i-C_i)
$$

For example, 1,000 qualifying remixes each producing an illustrative $0.16 reward would total $160. This is arithmetic, not a forecast of demand or earnings. Model choice, settings, funding provenance and final costs affect each event.

Source of policy: [Creator Rewards Policy](https://www.marcelix.com/creator-rewards-policy). Previously accepted generations and historical balances retain their applicable original terms.


### Where every dollar goes

The following diagram illustrates a qualifying remix with $1.00 of eligible purchased-credit revenue and $0.20 of actual generation cost.

```mermaid
pie showData
    title Example allocation of $1.00 eligible revenue
    "Creator earnings" : 48
    "Marcelix profit share" : 12
    "AI generation cost" : 20
    "Payment and operations allowance" : 20
```

**$0.48 for the creator, $0.12 for Marcelix from the $0.60 positive distributable profit.** The remaining $0.40 accounts for the illustrative generation cost and applicable allowance.

### What could repeated paid remixes earn?

Imagine a creative format that produces an average creator reward of **$0.40 per qualifying paid remix**. This is an illustrative scenario from the [Marcelix earning guide](https://www.marcelix.com/blog/earn-money-from-ai-creations), not a fixed payout rate.

```mermaid
xychart-beta
    title "Illustrative creator rewards at $0.40 per qualifying remix"
    x-axis ["100", "250", "500", "750", "1000"]
    y-axis "USD rewards" 0 --> 400
    bar [40, 100, 200, 300, 400]
```

| Qualifying paid remixes | Illustrative rewards before fees and adjustments |
| ---: | ---: |
| 100 | $40 |
| 1,000 | $400 |
| 10,000 | $4,000 |
| 100,000 | $40,000 |
| 1,000,000 | $400,000 |
| 5,000,000 | $2,000,000 |
| 10,000,000 | $4,000,000 |
| 17,500,000 | **$7,000,000** |

These figures illustrate multiplication, **not actual earnings, expected demand, a guaranteed rate or an income forecast**. A million views is not a million paid remixes. Actual rewards depend on eligible revenue, actual generation cost, successful reuse and settlement; they can be zero.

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

### From a creative idea to a creator business

| Step | Practical action |
| --- | --- |
| 1. Pick a repeatable concept | Create a portrait effect, product scene, fashion treatment or short video idea that works with different subjects. |
| 2. Design for participation | Make the fixed visual concept recognizable and the intended replaceable elements clear. |
| 3. Validate the remix experience | Check the actual available workflow. Use Studio for precise edit instructions and Fast when the source supports it. |
| 4. Publish the best example | Use a descriptive title, relevant tags and a short explanation of what viewers can personalize. |
| 5. Promote the original source | Share a short original-to-remix demonstration on TikTok, Reels or YouTube Shorts, linking the original Marcelix post. |
| 6. Build a creative series | Repeat a recognizable visual direction with distinct, useful variations instead of publishing near-identical outputs. |
| 7. Learn from participation | Compare observed remixes and actual wallet rewards, not just views. Improve ideas that people genuinely want to reuse. |

**Example — personalized fashion effect:** publish a distinctive voxel-fashion portrait. Show two or three different interpretations using authorized portraits, then invite viewers to personalize the original through its supported remix path. A creator-facing caption can explain which reference to select, but it does not automatically determine Fast Remix's execution instructions.

For repeatable creative work, keep a focused library of authorized references in My Assets. Review the generation quote and use a lower-cost test where appropriate before committing to a more expensive output. This is a way to reduce unnecessary spending, not a guarantee of profitable results.

### Withdraw or reinvest?

```mermaid
flowchart TD
    A["Eligible available rewards: 10,000 reward credits ($100)"] --> B{Choose one use}
    B -->|Reinvest| C["10,000 generation credits"]
    B -->|Request transfer| D["$100 gross reward deduction"]
    D --> E["$3 estimated Marcelix transfer fee"]
    D --> F["$97 estimated Whop balance credit"]
    F --> G[Separate external withdrawal subject to Whop terms]
```

This example assumes the current 3% estimated transfer fee. Conversion and withdrawal are alternative uses of the same balance, not two payments. External fees, taxes, account eligibility, review and availability may apply. A confirmed Whop transfer is not proof of bank receipt.

Read more: [Creator earnings and payouts](./docs/rewards-and-payouts.md) · [Creator growth and discovery](./docs/discovery-tags-and-moderation.md) · [Official earning guide](https://www.marcelix.com/blog/earn-money-from-ai-creations) · [First post to bank account](https://www.marcelix.com/blog/from-your-first-ai-post-to-your-bank-account).

## 10 — Financial state and failure semantics

A creative economy needs more than a formula. Generations, purchased-credit balances, reward conversion and external transfers can complete at different times. A correct product must distinguish uncertain outcomes from confirmed outcomes.

The following is a conceptual reward lifecycle derived from the public policy, not an implementation-level state machine:

```mermaid
stateDiagram-v2
    [*] --> Pending: Qualifying successful generation
    Pending --> Available: Hold elapsed and final cost confirmed
    Pending --> Adjusted: Refund or policy correction
    Available --> Converted: Convert to generation credits
    Available --> Held: Confirm eligible withdrawal
    Held --> TransferredToWhop: Transfer confirmed
    Held --> Held: Outcome uncertain or under review
    Held --> Available: Funds released if appropriate
    Available --> Adjusted: Applicable reversal
    Converted --> [*]
    TransferredToWhop --> [*]
    Adjusted --> [*]
```

The current public wallet uses reward credits valued at one US cent. Availability requires at least seven days plus cost confirmation and any necessary review. Conversion is 1:1 into generation credits; withdrawal requests start at $25 before fees. Whop connection, transfer review, the estimated 3% transfer fee and external withdrawal are distinct steps. External payout conditions depend on the receiving account and country.

### Engineering lessons from the public contract

The following are desirable correctness properties for systems of this kind, rather than assertions about undisclosed implementation details:

| Situation | Correctness property |
| --- | --- |
| Delayed provider callback | Do not confuse uncertainty with confirmed failure |
| Retried generation or notification | One economic event must not be credited twice |
| Promotional and purchased credits mixed | Preserve the economic provenance of funding |
| Reward conversion and payout compete | Prevent the same value from being consumed twice |
| Actual cost differs from an estimate | Settle against confirmed costs and applicable terms |
| Payment reversal | Maintain traceable adjustments rather than silently rewriting history |

These constraints illustrate why architecture, testing and reliability matter in AI-native products that combine social interactions with financial value.

## 11 — Model-independent creative experience

Marcelix uses external AI generation models; it is not a foundation-model laboratory. The product's contribution is the experience and relationships around these models: compatible creative operations, reusable assets, publishing, provenance and creator economics.

As of 4 December 2026, the public [model library](https://www.marcelix.com/models) lists the following 16 entries:

| Image models | Video models |
| --- | --- |
| Recraft V4.1 | Wan3.0 |
| GPT Image 2 | Kling VIDEO 3.0 Pro |
| GPT-Image-2.5 Flare | Seedance 2.0 |
| Seedream 5.0 Flash | Seedance 2.5 |
| Seedream 5.0 Pro | Veo 3.1 Lite |
| Nano Banana 2.1 | Veo 3.1 |
| Nano Banana Pro | Kling VIDEO 3.0 Omni Pro |
| | Kling VIDEO 4.0 |
| | Gemini Omni Flash 1.2 |

The library is a catalog, not a guarantee that every model or setting is immediately available. Current compatibility and generation prices are shown in Create.

Marcelix uses prepaid, one-time credit packs rather than a recurring generation subscription. The accepted quote is important because the economic cost of a generation depends on the selected operation and its configuration. See [current pricing](https://www.marcelix.com/pricing).

## 12 — See the product

The live application and public creator guide are the authoritative interface references. The existing repository images below illustrate the discovery and post concepts; they may depict earlier interface versions.

### Explore — discovering creative ideas

<img src="./assets/marcelix-home.webp" alt="Marcelix explore feed, repository screenshot" width="100%" />

[Open the live feed](https://www.marcelix.com)

### Post — from media to participation

<img src="./assets/marcelix-post.webp" alt="Marcelix public post page, repository screenshot" width="100%" />

[Inspect an original post and its derivatives](https://www.marcelix.com/post/fa85a896d0d2/hajareddal-cartoon-trailer-the-blue-cat)

### Studio, My Assets and creator wallet

For the latest interface walkthroughs and financial rules, use the [illustrated creator guide](https://www.marcelix.com/full-guide), [Help Center](https://www.marcelix.com/help) and [Creator Rewards Policy](https://www.marcelix.com/creator-rewards-policy). The older reward screenshot is intentionally not used as evidence of current payout terms.

## 13 — Why this documentation matters to developers

Marcelix sits at the intersection of several engineering problems that are increasingly relevant to the generative AI ecosystem:

- How can a social object carry reusable creative context without exposing private user data?
- How can heterogeneous generation models coexist in a consistent user experience without hiding capability differences?
- How can derivative attribution remain meaningful across multiple generations of work?
- How can usage-based AI costs be reconciled with a creator economy without rewarding financially ineligible activity?
- How can a system represent asynchronous outcomes and prevent duplicate financial effects?

This documentation makes the product's publicly observable design available for inspection and technical discussion. Its diagrams, equations and examples provide a concrete case study rather than a description of hypothetical features alone.

Marcelix is independently developed by [Hajar Eddal](https://github.com/hajar-eddal). The ambition is to build a next-generation creative social platform where the people who originate an idea remain connected to the value created by subsequent participation.

Engineering priorities for continued development include architecture clarity, security, generation reliability, regression testing, maintainability and scaling responsibly. These are development objectives, not claims of completed audits or guaranteed performance.

## 14 — Documentation index

The supplementary notes in this repository describe the current public workflows, design principles and creator guidance in more detail. Live product policies and in-product availability take precedence.

| Repository document | Subject |
| --- | --- |
| [Architecture](./docs/architecture.md) | Conceptual product architecture |
| [Rewards and payouts](./docs/rewards-and-payouts.md) | Current profit sharing, payout lifecycle and creator earning examples |
| [Discovery, tags and moderation](./docs/discovery-tags-and-moderation.md) | Social discovery, creator growth tips and moderation |
| [Prompt privacy and model layers](./docs/prompt-privacy-and-model-layers.md) | Creative privacy, reference workflows and model abstraction |
| [Security](./SECURITY.md) | Security reporting |
| [License](./LICENSE) | Repository permissions |

### Public links

[Explore](https://www.marcelix.com) · [About](https://www.marcelix.com/about) · [Full guide](https://www.marcelix.com/full-guide) · [Models](https://www.marcelix.com/models) · [Pricing](https://www.marcelix.com/pricing) · [Creator Rewards](https://www.marcelix.com/creator-rewards) · [Rewards Policy](https://www.marcelix.com/creator-rewards-policy) · [Help](https://www.marcelix.com/help) · [Support](https://www.marcelix.com/support) · [Privacy](https://www.marcelix.com/privacy) · [Terms](https://www.marcelix.com/terms)

Product documentation snapshot: 4 December 2026. Live policies and in-product availability take precedence over illustrative examples and historical repository notes.

---

<p align="center"><strong>Marcelix — Create. Remix. Earn.</strong></p>
<p align="center">Make something worth discovering. Give others a way to make it their own.</p>
