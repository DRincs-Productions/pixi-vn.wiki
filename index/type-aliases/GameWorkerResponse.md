[**@drincs/pixi-vn**](../../index.md)

***

[@drincs/pixi-vn](../../modules.md) / [index](../index.md) / GameWorkerResponse

# Type Alias: GameWorkerResponse

> **GameWorkerResponse** = \{ `id`: `number`; `result`: `object`; `type`: `"restore-diff-result"`; \} \| \{ `id`: `number`; `result`: `Difference`[]; `type`: `"diff-result"`; \} \| \{ `id`: `number`; `result`: `object`; `type`: `"clone-result"`; \} \| \{ `id`: `number`; `result`: `unknown`; `type`: `"custom-result"`; \} \| \{ `error`: `string`; `id`: `number`; `type`: `"error"`; \}

Defined in: [src/worker/interfaces/GameWorkerMessage.ts:42](https://github.com/DRincs-Productions/pixi-vn/blob/d99cdb87a9bb921e115ab5e0622111e850dd9484/src/worker/interfaces/GameWorkerMessage.ts#L42)
