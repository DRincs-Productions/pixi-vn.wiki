[**@drincs/pixi-vn**](../../README.md)

***

[@drincs/pixi-vn](../../README.md) / [index](../README.md) / StepLabelType

# Type Alias: StepLabelType\<T\>

> **StepLabelType**\<`T`\> = (`props`, `info`) => [`StepLabelResultType`](StepLabelResultType.md) \| `Promise`\<[`StepLabelResultType`](StepLabelResultType.md)\>

Defined in: [src/narration/types/StepLabelType.ts:21](https://github.com/DRincs-Productions/pixi-vn/blob/813ff9b73315ac4104347e96283da0282e312af8/src/narration/types/StepLabelType.ts#L21)

StepLabel is a function that will be executed as the game continues.

## Type Parameters

### T

`T` *extends* `object` = \{ \}

## Parameters

### props

[`StepLabelPropsType`](StepLabelPropsType.md)\<`T`\>

### info

#### labelId

`string`

The id of the label.

## Returns

[`StepLabelResultType`](StepLabelResultType.md) \| `Promise`\<[`StepLabelResultType`](StepLabelResultType.md)\>
