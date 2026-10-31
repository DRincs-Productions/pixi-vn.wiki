[**@drincs/pixi-vn**](../../../../index.md)

***

[@drincs/pixi-vn](../../../../modules.md) / [index](../../../index.md) / [Game](../index.md) / addOnPreContinue

# Function: addOnPreContinue()

> **addOnPreContinue**(`handler`): `void`

Defined in: [src/index.ts:616](https://github.com/DRincs-Productions/pixi-vn/blob/43f6f577a2dc95416c95d399f3371b5dbd45ca70/src/index.ts#L616)

Register a handler to run immediately before a narration "continue" operation.
Handlers are executed in registration order and may be async. Use
`{@link addOnPreContinue}` / `{@link removeOnPreContinue}` to manage them programmatically.

## Parameters

### handler

() => `void` \| `Promise`\<`void`\>

## Returns

`void`
