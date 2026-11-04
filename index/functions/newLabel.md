[**@drincs/pixi-vn**](../../index.md)

***

[@drincs/pixi-vn](../../modules.md) / [index](../index.md) / newLabel

# Function: newLabel()

> **newLabel**\<`T`\>(`id`, `steps`, `props?`): [`Label`](../classes/Label.md)\<`T`\>

Defined in: [src/narration/decorators/newLabel.ts:14](https://github.com/DRincs-Productions/pixi-vn/blob/0076fe81aecc7b42558398e9407df9c016a655a5/src/narration/decorators/newLabel.ts#L14)

Creates a new label and registers it in the system.
**This function must be called at least once at system startup to register the label, otherwise the system cannot be used.**

## Type Parameters

### T

`T` *extends* `object` = \{ \}

## Parameters

### id

`string`

A unique identifier. Used to reference the `label` in the game (must be unique).

### steps

[`LabelSteps`](../type-aliases/LabelSteps.md)\<`T`\> \| (() => [`LabelSteps`](../type-aliases/LabelSteps.md)\<`T`\>)

An array of functions to be executed in order. To create a dynamic array.

### props?

[`LabelProps`](../interfaces/LabelProps.md)\<[`Label`](../classes/Label.md)\<`T`\>, `number`\>

An object with the `label`'s options

## Returns

[`Label`](../classes/Label.md)\<`T`\>

The created label
