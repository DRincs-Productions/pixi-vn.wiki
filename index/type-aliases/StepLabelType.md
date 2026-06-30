[**@drincs/pixi-vn**](../../index.md)

***

[@drincs/pixi-vn](../../modules.md) / [index](../index.md) / StepLabelType

# Type Alias: StepLabelType\<T\>

> **StepLabelType**\<`T`\> = (`props`, `info`) => [`StepLabelResultType`](StepLabelResultType.md) \| `Promise`\<[`StepLabelResultType`](StepLabelResultType.md)\>

Defined in: [src/narration/types/StepLabelType.ts:21](https://github.com/DRincs-Productions/pixi-vn/blob/c708d2205603d38b8ada39cda8d0abac41e9a67f/src/narration/types/StepLabelType.ts#L21)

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
