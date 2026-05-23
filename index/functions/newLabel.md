[**@drincs/pixi-vn**](../../index.md)

***

[@drincs/pixi-vn](../../modules.md) / [index](../index.md) / newLabel

# Function: newLabel()

> **newLabel**\<`T`\>(`id`, `steps`, `props?`): [`Label`](../classes/Label.md)\<`T`\>

Defined in: [src/narration/decorators/newLabel.ts:15](https://github.com/DRincs-Productions/pixi-vn/blob/5e0d54c95bb348c9641872531a9c74bf6144c042/src/narration/decorators/newLabel.ts#L15)

Creates a new label and registers it in the system.
**This function must be called at least once at system startup to register the label, otherwise the system cannot be used.**

## Type Parameters

### T

`T` *extends* `object` = \{ \}

## Parameters

### id

`string`

The id of the label, it must be unique

### steps

[`LabelSteps`](../type-aliases/LabelSteps.md)\<`T`\> \| (() => [`LabelSteps`](../type-aliases/LabelSteps.md)\<`T`\>)

The steps of the label

### props?

[`LabelProps`](../interfaces/LabelProps.md)\<[`Label`](../classes/Label.md)\<`T`\>, `number`\>

The properties of the label

## Returns

[`Label`](../classes/Label.md)\<`T`\>

The created label
