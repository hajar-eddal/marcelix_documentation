<p align="center">
  <a href="https://www.marcelix.com"><img src="./assets/logo-512.png" alt="Marcelix" width="112" /></a>
</p>

<h1 align="center"><a href="https://www.marcelix.com">Marcelix</a></h1>

<p align="center"><strong>Social media for the generative AI era.</strong></p>
<p align="center">Create original work. Make it remixable. Share in the value it creates.</p>

<p align="center">
  <a href="https://www.marcelix.com"><img alt="Product: Live" src="https://img.shields.io/badge/Product-Live-22c55e?style=flat-square"></a>
  <a href="https://www.marcelix.com/models"><img alt="Models: 16 listed" src="https://img.shields.io/badge/Models-16%20listed-6366f1?style=flat-square"></a>
  <a href="https://www.marcelix.com/creator-rewards-policy"><img alt="Creator share: 80% of positive distributable profit" src="https://img.shields.io/badge/Creator%20share-80%25%20of%20positive%20profit-0ea5e9?style=flat-square"></a>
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

## 01. The vision: lasting value for AI artists

Marcelix was founded by Hajar Eddal to give AI artists recognition, creative agency and a direct share in the economic value of their original work.

Creating meaningful AI art takes more than access to a generation model. It takes taste, experimentation, visual direction and the ability to develop ideas people remember. On conventional social platforms, an original concept can spread widely while the person behind it receives little credit or economic benefit.

**Marcelix is building a new generation of social media around durable AI art.** An artwork is not just a finished file competing for attention. It can become a reusable creative concept, a recognizable series, a source of inspiration and a continuing opportunity for its creator to earn.

### Create. Remix. Earn.

```mermaid
flowchart LR
    A[Original creative idea] --> B[Publish on Marcelix]
    B --> C[Discovery and recognition]
    C --> D[Community makes personal versions]
    D --> E[Source attribution]
    D --> F[Creator rewards from qualifying paid remixes]
    E --> G[Growing creative identity]
    F --> H[Withdraw or reinvest in new art]
    G --> C
    H --> A
```

| Creator need | Marcelix's approach |
| --- | --- |
| Recognition | Profiles, attribution and a visible relationship between originals and derivatives |
| Creative control | Separate publication, prompt privacy and supported remix permissions |
| Accessibility | Fast Remix for supported personalized workflows and Studio for deeper creative direction |
| Sustainable creative activity | 80% of positive distributable profit from qualifying paid remixes |
| Long-lived artistic identity | Recurring creative worlds, series, tags, followers and community participation |

Our goal is to give AI artists lasting recognition, creative control and a fair share of the economic value created by their original ideas. Inspiration should strengthen the original creator's identity rather than erase it.

Read the founder's vision: [Why Marcelix Was Built for AI Creators](https://www.marcelix.com/blog/why-marcelix-was-built) and [How to Make Money With AI-Generated Content in 2027](https://www.marcelix.com/blog/make-money-with-ai-content-in-2027).

## 02: Public documentation and scope

This repository documents the publicly observable behavior of [Marcelix](https://www.marcelix.com): its creative tools, social discovery, remix semantics, reference handling, attribution, and reward economics.

For developers and product designers, it also explains the design problems that appear when generative AI, user-generated media and real financial balances coexist in a social product. Conceptual schemas, diagrams and numerical examples are included to make these problems easier to reason about.

This public documentation repository serves creators, developers and product designers. It contains product guides, conceptual schemas, financial models and design diagrams. The production codebase is maintained separately. See [LICENSE](./LICENSE) for repository permissions.

### Start creating on Marcelix

1. Open [Create](https://www.marcelix.com/create) and select an image or video model.
2. Describe your original creative concept and attach compatible references from My Assets or direct uploads.
3. Review the generation price and create your private result.
4. Inspect the result and publish with a recognizable title, relevant tags and your preferred prompt visibility. Enable Allow Fast Remix when the creation supports it.
5. Share your original post. Show different interpretations and invite people to personalize it through the supported Remix action.
6. Follow your creative community and track rewards in [Creator Rewards](https://www.marcelix.com/creator-rewards).

### Try a reusable creative format

| Original concept | What the audience can personalize |
| --- | --- |
| Editorial fashion portrait | Their own authorized portrait, clothing or character |
| Cinematic product campaign | Their own product or brand asset |
| Fictional animated world | Their own character or creative interpretation |
| Stylized visual transformation | Their own subject or compatible reference |

For precise changes, use Studio Remix and describe what should stay and what should change. For supported Fast Remix creations, simply choose compatible media, review the price and generate.

Read the [Full Guide](https://www.marcelix.com/full-guide) and [creator growth guide](https://www.marcelix.com/blog/earn-money-from-ai-creations).

## 03: Public product activity

Marcelix is a live platform for creators. Its public feed provides observable examples of discovery and creative reuse across multiple creator profiles.

### Public creative activity

Selected creations and their public engagement counters:

| Published creation | Displayed views | Displayed remix count |
| --- | ---: | ---: |
| Minecraft Effects | 15.8K | 33 |
| Gold Teeth Rap Portrait Effect | 15.4K | 18 |
| Euphoria Effect | 14.3K | 15 |
| Horror Reddit Stories YouTube Thumbnail | 15K | 31 |
| Netflix Best Shows YouTube Thumbnail | 13.6K | 25 |

Source: [Marcelix Explore](https://www.marcelix.com/), 4 December 2026. These are public post views and remix counts.

### Follow a real creative lineage

[Cartoon trailer: The blue Cat](https://www.marcelix.com/post/fa85a896d0d2/hajareddal-cartoon-trailer-the-blue-cat) provides a directly inspectable example. At the time of review, its page displayed 19.6K views and one published derivative creation. The original and derivative used different video models, illustrating why attribution should attach to the creative relationship rather than to a single model vendor. Historical model labels do not imply current generation availability.

```mermaid
flowchart LR
    A[Original: The Blue Cat] -->|Remix| B[Derivative trailer]
    A --> C[Original creator profile]
    B --> D[Derivative creator profile]
    B -->|References source| A
```

## 04: The creative object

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

## 05: Create, publish, discover, remix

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

The diagram describes the user-facing lifecycle.

## 06: Two remix experiences, one creative relationship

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

## 07: Multimodal references and creative continuity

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

## 08: Privacy, provenance and social discovery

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

## 09. Creator economics: how your art earns

Marcelix gives creators 80% of positive distributable profit from qualifying paid remixes of their work. Here is the complete path from the generation price to the creator's earnings.

### 1. From the full generation price to distributable profit

Every qualifying paid remix has a financial breakdown. The generation price accounts for the payment and operations allowance and the actual AI generation cost. The amount remaining is the distributable profit.

```mermaid
flowchart TD
    A["Purchased-credit revenue: $1.00"] --> B["Payment and operations allowance: $0.20"]
    A --> C["Actual AI generation cost: $0.20"]
    A --> D["Distributable profit: $0.60"]
    style A fill:#312e81,color:#fff,stroke:#312e81
    style D fill:#0f766e,color:#fff,stroke:#0f766e
```

| Transaction breakdown | Amount |
| --- | ---: |
| Eligible generation revenue | $1.00 |
| Payment and operations allowance (20%) | -$0.20 |
| AI generation cost in this example | -$0.20 |
| **Positive distributable profit** | **$0.60** |

### 2. Distributing the profit: 80% creator, 20% Marcelix

The creator receives the majority of the profit generated by the paid reuse of their work.

```mermaid
pie showData
    title Distribution of positive profit
    "Creator" : 80
    "Marcelix" : 20
```

```mermaid
flowchart LR
    P["Distributable profit: $0.60"] -->|"80%"| C["Creator reward: $0.48"]
    P -->|"20%"| M["Marcelix share: $0.12"]
    style C fill:#0f766e,color:#fff,stroke:#0f766e
    style M fill:#312e81,color:#fff,stroke:#312e81
```

Let $R$ be eligible purchased-credit revenue, $C$ the actual AI generation cost, and $P$ the positive distributable profit:

$$
P=\max(0,R-0.20R-C)
$$

$$
W_{\mathrm{creator}}=0.80P,\qquad W_{\mathrm{Marcelix}}=0.20P
$$

For a collection of $n$ qualifying paid remixes:

$$
W_{\mathrm{total}}=\sum_{i=1}^{n}0.80\max(0,0.80R_i-C_i)
$$

Purchased credits fund creator rewards. Promotional credits, welcome credits and converted reward credits are for creating, not new reward-bearing purchases. Successful remixes of another creator's work are assessed using purchased revenue and actual generation costs; mixed funding can produce a smaller reward. See the [Creator Rewards section of our Help Center](https://www.marcelix.com/help) for settlement and eligibility rules.

### 3. Creator earnings by model

| Model and generation settings | 1,000 paid remixes | 10,000 paid remixes | 100,000 paid remixes | 1,000,000 paid remixes |
| --- | ---: | ---: | ---: | ---: |
| Nano Banana Pro, 1K image | $104 | $1,040 | $10,400 | $104,000 |
| Seedance 2.5, 1080p, 30-second video | $7,372 | $73,721 | $737,210 | **$7,372,100** |

**Seedance 2.5: $7.37 million at one million qualifying paid remixes**

```mermaid
xychart-beta
    title "Seedance 2.5 creator reward scenario"
    x-axis ["10K", "100K", "500K", "1M"]
    y-axis "Creator rewards (USD millions)" 0 --> 8
    bar [0.073721, 0.73721, 3.68605, 7.3721]
```

Model-specific earnings scenarios based on the [Marcelix calculator examples](https://medium.com/%40hajareddal/how-to-make-money-with-ai-generated-images-and-videos-db8145970435), with the same settings and reward rate at each volume. Explore model settings and reward estimates on [Creator Rewards](https://www.marcelix.com/creator-rewards).

The creative opportunity is to design work that people want to personalize. An original idea can become a recognizable creative format, an ongoing series and a source of rewards through paid participation. Video and image configurations have different generation economics; select the format that best serves your creative idea and audience.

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

**Example: personalized fashion effect:** publish a distinctive voxel-fashion portrait. Show two or three different interpretations using authorized portraits, then invite viewers to personalize the original through its supported remix path. A creator-facing caption can explain which reference to select, but it does not automatically determine Fast Remix's execution instructions.

For repeatable creative work, keep a focused library of authorized references in My Assets. Review the generation quote and use a lower-cost test where appropriate before committing to a more expensive output. This helps creators conserve credits and focus on their strongest concepts.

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

The example uses the current estimated 3% transfer fee. Creators can choose reinvestment or a Whop transfer and then withdraw through an available external destination. See the live wallet for fees and status.

Read more: [Creator earnings and payouts](./docs/rewards-and-payouts.md) · [Creator growth and discovery](./docs/discovery-tags-and-moderation.md) · [Official earning guide](https://www.marcelix.com/blog/earn-money-from-ai-creations) · [First post to bank account](https://www.marcelix.com/blog/from-your-first-ai-post-to-your-bank-account).

## 10: Financial state and failure semantics

A creative economy needs more than a formula. Generations, purchased-credit balances, reward conversion and external transfers can complete at different times. A correct product must distinguish uncertain outcomes from confirmed outcomes.

The creator reward lifecycle:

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

## 11: Model-independent creative experience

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

## 12: See the product

The live application and public creator guide are the authoritative interface references. The existing repository images below illustrate the discovery and post concepts; they may depict earlier interface versions.

### Explore: discovering creative ideas

<img src="./assets/marcelix-home.webp" alt="Marcelix explore feed, repository screenshot" width="100%" />

[Open the live feed](https://www.marcelix.com)

### Post: from media to participation

<img src="./assets/marcelix-post.webp" alt="Marcelix public post page, repository screenshot" width="100%" />

[Inspect an original post and its derivatives](https://www.marcelix.com/post/fa85a896d0d2/hajareddal-cartoon-trailer-the-blue-cat)

### Studio, My Assets and creator wallet

For the latest interface walkthroughs and financial rules, use the [illustrated creator guide](https://www.marcelix.com/full-guide), [Help Center](https://www.marcelix.com/help) and [Creator Rewards Policy](https://www.marcelix.com/creator-rewards-policy). The older reward screenshot is intentionally not used as evidence of current payout terms.

## 13: Why this documentation matters to developers

Marcelix sits at the intersection of several engineering problems that are increasingly relevant to the generative AI ecosystem:

- How can a social object carry reusable creative context without exposing private user data?
- How can heterogeneous generation models coexist in a consistent user experience without hiding capability differences?
- How can derivative attribution remain meaningful across multiple generations of work?
- How can usage-based AI costs be reconciled with a creator economy without rewarding financially ineligible activity?
- How can a system represent asynchronous outcomes and prevent duplicate financial effects?

This documentation makes the product's publicly observable design available for inspection and technical discussion. Its diagrams, equations and examples provide a concrete case study rather than a description of hypothetical features alone.

Marcelix is independently developed by [Hajar Eddal](https://github.com/hajar-eddal). The mission is to build lasting creative value for AI artists: recognition of original work, meaningful community participation and a direct economic connection to paid reuse.

Engineering priorities for continued development include architecture clarity, security, generation reliability, regression testing, maintainability and scaling responsibly. These are our ongoing engineering priorities.

## 14: Documentation index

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

<p align="center"><strong>Marcelix: Create. Remix. Earn.</strong></p>
<p align="center">Make something worth discovering. Give others a way to make it their own.</p>
