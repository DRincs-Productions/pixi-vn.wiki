[**@drincs/pixi-vn**](../../index.md)

***

[@drincs/pixi-vn](../../modules.md) / [index](../index.md) / OpenedLabelsValidation

# Interface: OpenedLabelsValidation

Defined in: [src/narration/interfaces/OpenedLabelsValidation.ts:7](https://github.com/DRincs-Productions/pixi-vn/blob/cad46162d754068aadcfa103ebe3f19670625643/src/narration/interfaces/OpenedLabelsValidation.ts#L7)

Result of checking an opened-labels stack against the labels currently registered
(see `NarrationManagerStatic.validateOpenedLabels`).

## Properties

### openedLabels

> **openedLabels**: [`OpenedLabel`](OpenedLabel.md)[]

Defined in: [src/narration/interfaces/OpenedLabelsValidation.ts:19](https://github.com/DRincs-Productions/pixi-vn/blob/cad46162d754068aadcfa103ebe3f19670625643/src/narration/interfaces/OpenedLabelsValidation.ts#L19)

The checked stack, with relocated indexes applied (the given stack unchanged when
[status](#status) is `"invalid"`).

***

### status

> **status**: `"invalid"` \| `"valid"` \| `"relocated"`

Defined in: [src/narration/interfaces/OpenedLabelsValidation.ts:14](https://github.com/DRincs-Productions/pixi-vn/blob/cad46162d754068aadcfa103ebe3f19670625643/src/narration/interfaces/OpenedLabelsValidation.ts#L14)

- `"valid"`: every entry still points to the same step.
- `"relocated"`: some steps were moved (steps added or removed before them) and their
  `currentStepIndex` was updated in [openedLabels](#openedlabels).
- `"invalid"`: a label was deleted/renamed, or its current step was changed or removed.
