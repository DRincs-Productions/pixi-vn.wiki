[**@drincs/pixi-vn**](../../../../README.md)

***

[@drincs/pixi-vn](../../../../README.md) / [index](../../../README.md) / [Game](../README.md) / start

# Function: start()

> **start**\<`T`\>(`label`, `props`): `Promise`\<[`StepLabelResultType`](../../../type-aliases/StepLabelResultType.md)\>

Defined in: [src/index.ts:292](https://github.com/DRincs-Productions/pixi-vn/blob/813ff9b73315ac4104347e96283da0282e312af8/src/index.ts#L292)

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
