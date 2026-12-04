# Marcelix — Product architecture

[Marcelix](https://www.marcelix.com) connects AI creation, social publishing, source-based remixing and creator economics. This note describes its public product contract, not its private implementation or deployment topology.

## 1. Creation and publication are different operations

A new generation starts private. The creator can inspect it, regenerate, download, save it to My Assets or deliberately publish it. A public post becomes a network object with its own author, discovery metadata and supported remix paths.

```mermaid
flowchart TD
    A[Create or remix] --> B[Review compatible inputs and quote]
    B --> C[Submit generation]
    C --> D{Outcome}
    D -->|Successful| E[Private result]
    D -->|Confirmed failure| F[Reserved credits returned]
    D -->|Uncertain| G[Check existing job]
    E --> H[Publish]
    E --> I[Download or save to My Assets]
    E --> A
    H --> J[Feed, profile and tags]
    J --> K[Fast or Studio Remix when supported]
    K --> B
```

A failed job delivering no usable result creates no creator reward. An uncertain result is not a reason to submit duplicates; inspect the existing job first.

## 2. Independent creative permissions

| Dimension | Product meaning |
| --- | --- |
| Private or public | Controls whether a creation becomes visible to others |
| Studio compatibility | Determines whether a supported editable source-based workflow exists |
| Fast permission and compatibility | Both creator permission and a suitable reviewed workflow are needed |
| Prompt visibility | Controls public disclosure of original prompt text |
| Asset access | Personal references remain separate from the published artifact |
| Reward eligibility | Determined by the actual successful paid reuse and applicable policy |

A post may be public without supporting Fast. A supported Studio path may still be available. Neither a public caption nor an original prompt automatically becomes the executable Fast instructions.

## 3. References and operation compatibility

My Assets organizes reusable files into personal categories and collections. Each selected file counts individually against operation limits; an @ mention binds a particular file. Direct uploads do not require creating an asset collection.

```mermaid
flowchart LR
    A[Saved files] --> C[Individual references]
    B[Direct uploads] --> C
    C --> D[Operation inputs]
    E[Model and settings] --> D
    D --> F{Compatible?}
    F -->|Yes| G[Price quote]
    F -->|No| H[Resolve marked inputs]
    H --> D
```

When switching models, draft inputs are preserved and incompatible inputs require attention. Reference roles, frames, keyframes, Motion, Edit and audio depend on the selected operation.

## 4. Provenance and rewards

Consider a lineage A → B → C, where B remixes A and C remixes B. Each published derivative retains its source relationship. A qualifying paid remix of B rewards B's creator, not automatically every ancestor. Publication of the derivative and reward settlement are separate concerns.

| Concern | Public surface |
| --- | --- |
| Generation | Private result and job status |
| Discovery | Public feed, tags, profiles and posts |
| Reuse | Supported Fast or Studio entry points |
| Attribution | Direct source relationship |
| Economics | Pending and available rewards, conversion and transfer status |

## 5. Engineering design constraints

These are conceptual correctness requirements for a system of this kind, not claims about private code:

- Preserve authorization boundaries between public output and private references.
- Keep operation compatibility explicit rather than silently discarding inputs.
- Distinguish confirmed failure from uncertain completion.
- Prevent duplicate financial effects when operations are retried.
- Preserve the provenance of purchased, promotional and converted credits.
- Reconcile actual generation costs before releasing rewards.
- Prevent reward value from being spent and withdrawn twice.

## Related documentation

[Main README](../README.md) · [Rewards and payouts](./rewards-and-payouts.md) · [Prompt privacy and model layers](./prompt-privacy-and-model-layers.md) · [Discovery and moderation](./discovery-tags-and-moderation.md)

Public references: [Help](https://www.marcelix.com/help), [My Assets guide](https://www.marcelix.com/blog/use-my-assets-to-create-faster), [Prompt vs. edit direction](https://www.marcelix.com/blog/prompt-vs-edit-direction).

Updated 4 December 2026. Live product behavior and policies take precedence.
