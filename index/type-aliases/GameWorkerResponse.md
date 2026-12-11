[**@drincs/pixi-vn**](../../index.md)

***

[@drincs/pixi-vn](../../modules.md) / [index](../index.md) / GameWorkerResponse

# Type Alias: GameWorkerResponse

> **GameWorkerResponse** = \{ `id`: `number`; `result`: `object`; `type`: `"restore-diff-result"`; \} \| \{ `id`: `number`; `result`: `Difference`[]; `type`: `"diff-result"`; \} \| \{ `id`: `number`; `result`: `object`; `type`: `"clone-result"`; \} \| \{ `id`: `number`; `result`: `unknown`; `type`: `"custom-result"`; \} \| \{ `error`: `string`; `id`: `number`; `type`: `"error"`; \}

Defined in: [src/worker/interfaces/GameWorkerMessage.ts:42](https://github.com/DRincs-Productions/pixi-vn/blob/e728006e6cc5b0b9f8f48ad09ad77827e9f650c5/src/worker/interfaces/GameWorkerMessage.ts#L42)
