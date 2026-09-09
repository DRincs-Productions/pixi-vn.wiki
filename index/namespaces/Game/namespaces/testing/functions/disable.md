[**@drincs/pixi-vn**](../../../../../../index.md)

***

[@drincs/pixi-vn](../../../../../../modules.md) / [index](../../../../../index.md) / [Game](../../../index.md) / [testing](../index.md) / disable

# Function: disable()

> **disable**(): `void`

Defined in: [src/index.ts:706](https://github.com/DRincs-Productions/pixi-vn/blob/75114a0ff5238663903fe7419b4b6c9f5c3e3e41/src/index.ts#L706)

Disables a session started with [enable](enable.md): removes the error handler and, if it's
still the current value, deletes `window[windowKey]`. No-op if testing isn't enabled.

## Returns

`void`
