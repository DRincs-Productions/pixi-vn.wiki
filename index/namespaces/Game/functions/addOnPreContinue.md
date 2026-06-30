[**@drincs/pixi-vn**](../../../../index.md)

***

[@drincs/pixi-vn](../../../../modules.md) / [index](../../../index.md) / [Game](../index.md) / addOnPreContinue

# Function: addOnPreContinue()

> **addOnPreContinue**(`handler`): `void`

Defined in: [src/index.ts:436](https://github.com/DRincs-Productions/pixi-vn/blob/c708d2205603d38b8ada39cda8d0abac41e9a67f/src/index.ts#L436)

Register a handler to run immediately before a narration "continue" operation.
Handlers are executed in registration order and may be async. Use
`{@link addOnPreContinue}` / `{@link removeOnPreContinue}` to manage them programmatically.

## Parameters

### handler

() => `void` \| `Promise`\<`void`\>

## Returns

`void`
