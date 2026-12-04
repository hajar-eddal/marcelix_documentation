# Marcelix — Prompt privacy, references and model layers

Marcelix combines multiple external AI models with a unified creative workflow. This document describes user-facing controls and privacy boundaries, not internal model routing or confidential implementation.

## 1. Privacy is separate from remixability

A public creation can have hidden prompt text. A supported source-based remix does not require exposing its original private instructions or reference library. New generations start private; publication is a separate choice.

| Information | Public visibility |
| --- | --- |
| Published media, title and description | Public on the post |
| Original prompt | Depends on the creator's prompt visibility choice |
| Private asset library | Not made public by publishing a result |
| Remix instructions | Separate from public captions and guidance |

Public privacy is not a claim that generation occurs without third-party processing. See the [privacy policy](https://www.marcelix.com/privacy).

## 2. Original creation vs. Studio vs. Fast

| Workflow | What you provide | How to think about it |
| --- | --- | --- |
| Original creation | Prompt and supported references | Describe the desired scene or creative outcome |
| Studio Remix | Source and editable direction, supported settings | Describe the change relative to the existing creation |
| Fast Remix | Compatible personal media | The supported automatic workflow supplies its own instructions |

```mermaid
flowchart TD
    A[Original creation] --> B[Published source]
    B --> C[Fast when permitted and supported]
    B --> D[Studio when supported]
    E[Selected personal references] --> C
    E --> D
    F[Editable remix instructions] --> D
    C --> G[Private result]
    D --> G
```

A public description is guidance for a human reader, not automatically the execution prompt. A Fast workflow is prompt-free for the participant, not instruction-free for the generation model.

## 3. Reference roles and asset organization

My Assets supports categories, collections and individually addressable files. Direct uploads are optional alternatives. The @ picker binds an individual file, not an entire collection. Selecting a collection adds its members individually.

Example Studio edit direction:

> Keep the scene, framing and lighting of the source. Replace the main product with the product in my selected reference. Preserve the referenced product's label and shape.

For original video creation, describe a connected action with a clear beginning and outcome. When using several references, assign each a distinct visual role rather than assuming the model will interpret them as separate shots.

Use only authorized references. Inspect the generated result before publishing; exact identity, visual fidelity and motion are not guaranteed.

## 4. Model-dependent operations

| Operation | Purpose |
| --- | --- |
| Text or reference-guided image generation | Create a new image using supported instructions and references |
| Image editing | Modify existing visual content |
| Frame-guided video | Guide the temporal start or end where supported |
| Keyframes | Supply ordered visual guidance when available |
| Motion | Use compatible video to guide movement |
| Edit | Transform a supported source video |

Media type, resolution, duration, audio and reference limits depend on model and operation. When switching models, resolve any marked incompatible inputs before accepting a new price quote.

## 5. Model catalog and pricing

Marcelix displays recognizable provider model names instead of claiming to train its own foundation models. Models and capabilities evolve; the [live model catalog](https://www.marcelix.com/models) and the actual Create interface are authoritative. The dated model snapshot in the [main README](../README.md#11--model-independent-creative-experience) is not a compatibility matrix.

Use the exact quote shown for your selected model and inputs. A short or lower-resolution test may be useful when supported, but it is not always cheaper across different operations. Do not repeatedly submit a job with an uncertain outcome.

## 6. A practical reference workflow

1. Decide what must stay consistent and what should change.
2. Choose clear, authorized files and organize recurring references in focused collections.
3. Use individual @ bindings where the interface supports them.
4. Check compatibility and price before generating.
5. Inspect composition, lighting, text, motion and sound.
6. Save useful outputs, refine if necessary and publish deliberately.

Public references: [My Assets guide](https://www.marcelix.com/blog/use-my-assets-to-create-faster), [Prompt vs. edit direction](https://www.marcelix.com/blog/prompt-vs-edit-direction), [Help](https://www.marcelix.com/help), [Models](https://www.marcelix.com/models).

[Return to README](../README.md)

Updated 4 December 2026.
