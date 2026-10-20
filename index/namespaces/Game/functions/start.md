[**@drincs/pixi-vn**](../../../../index.md)

***

[@drincs/pixi-vn](../../../../modules.md) / [index](../../../index.md) / [Game](../index.md) / start

# Function: start()

> **start**\<`T`\>(`label`, `props`): `Promise`\<[`StepLabelResultType`](../../../type-aliases/StepLabelResultType.md)\>

Defined in: [src/index.ts:271](https://github.com/DRincs-Productions/pixi-vn/blob/9b7bc9891b24747f473d7531e803a2f85e947822/src/index.ts#L271)

Start the game with a label. This function will clear all the game data and start the narration from the specified label.

## Type Parameters

### T

`T` *extends* `object` = \{ \}

## Parameters

### label

`string` \| [`LabelAbstract`](../../../classes/LabelAbstract.md)\<`any`, `T`, `number`\>

The label to start the game with. It can be a string or a LabelAbstract instance. If it is a string, it will be used as the id of the label to start. If it is a LabelAbstract instance, it will be used directly. If the label is not found, an error will be thrown.

### props

[`StepLabelPropsType`](../../../type-aliases/StepLabelPropsType.md)\<`T`\>

The properties to pass to the label. It will be passed to the [StepLabelType](../../../type-aliases/StepLabelType.md) of the label when it is executed.

## Returns

`Promise`\<[`StepLabelResultType`](../../../type-aliases/StepLabelResultType.md)\>

The result of the label execution. It can be a [StepLabelResultType](../../../type-aliases/StepLabelResultType.md) or a Promise that resolves to a [StepLabelResultType](../../../type-aliases/StepLabelResultType.md).
