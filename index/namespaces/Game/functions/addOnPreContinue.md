[**@drincs/pixi-vn**](../../../../index.md)

***

[@drincs/pixi-vn](../../../../modules.md) / [index](../../../index.md) / [Game](../index.md) / addOnPreContinue

# Function: addOnPreContinue()

> **addOnPreContinue**(`handler`): `void`

Defined in: [src/index.ts:466](https://github.com/DRincs-Productions/pixi-vn/blob/f88107903d57d28c9a60b44f6c67bf32eac374e0/src/index.ts#L466)

Register a handler to run immediately before a narration "continue" operation.
Handlers are executed in registration order and may be async. Use
`{@link addOnPreContinue}` / `{@link removeOnPreContinue}` to manage them programmatically.

## Parameters

### handler

() => `void` \| `Promise`\<`void`\>

## Returns

`void`
