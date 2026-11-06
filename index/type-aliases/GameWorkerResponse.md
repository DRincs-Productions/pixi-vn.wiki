[**@drincs/pixi-vn**](../../index.md)

***

[@drincs/pixi-vn](../../modules.md) / [index](../index.md) / GameWorkerResponse

# Type Alias: GameWorkerResponse

> **GameWorkerResponse** = \{ `id`: `number`; `result`: `object`; `type`: `"restore-diff-result"`; \} \| \{ `id`: `number`; `result`: `Difference`[]; `type`: `"diff-result"`; \} \| \{ `id`: `number`; `result`: `object`; `type`: `"clone-result"`; \} \| \{ `id`: `number`; `result`: `unknown`; `type`: `"custom-result"`; \} \| \{ `error`: `string`; `id`: `number`; `type`: `"error"`; \}

Defined in: [src/worker/interfaces/GameWorkerMessage.ts:42](https://github.com/DRincs-Productions/pixi-vn/blob/a271a0f2a35e2155f1180e6c0914dffe71bc855f/src/worker/interfaces/GameWorkerMessage.ts#L42)
