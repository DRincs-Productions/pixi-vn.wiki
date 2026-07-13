[**@drincs/pixi-vn**](../../../../index.md)

***

[@drincs/pixi-vn](../../../../modules.md) / [index](../../../index.md) / [Game](../index.md) / start

# Function: start()

> **start**\<`T`\>(`label`, `props`): `Promise`\<[`StepLabelResultType`](../../../type-aliases/StepLabelResultType.md)\>

Defined in: [src/index.ts:282](https://github.com/DRincs-Productions/pixi-vn/blob/9468d76f92be3d03fef1cc0388dbc41f1483d65b/src/index.ts#L282)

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
