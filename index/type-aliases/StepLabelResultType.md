[**@drincs/pixi-vn**](../../index.md)

***

[@drincs/pixi-vn](../../modules.md) / [index](../index.md) / StepLabelResultType

# Type Alias: StepLabelResultType

> **StepLabelResultType** = `StepLabelResult` \| `void` \| `string`

Defined in: [src/narration/types/StepLabelType.ts:15](https://github.com/DRincs-Productions/pixi-vn/blob/f55707110b4a4bd56fb1c8547285a9aea26fda31/src/narration/types/StepLabelType.ts#L15)

Result of a [StepLabelType](StepLabelType.md) execution.

- `StepLabelResult`: a structured result consumed by the narration engine.
- `void`: the step completed without returning an explicit result.
- `string`: a simple token or message interpreted by higher-level logic.

Prefer returning a well-typed [StepLabelResult](../interfaces/StepLabelResult.md) for anything that
needs to be consumed programmatically. Use plain strings only where a
lightweight, convention-based signal is sufficient and clearly documented
by the surrounding game logic.
