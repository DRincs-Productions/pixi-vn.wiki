[**@drincs/pixi-vn**](../../README.md)

***

[@drincs/pixi-vn](../../README.md) / [index](../README.md) / newChoiceOption

# Function: newChoiceOption()

> **newChoiceOption**\<`T`\>(`text`, `label`, `props`, `options?`): [`ChoiceOptionInterface`](../interfaces/ChoiceOptionInterface.md)

Defined in: [src/narration/classes/ChoiceMenuOption.ts:24](https://github.com/DRincs-Productions/pixi-vn/blob/813ff9b73315ac4104347e96283da0282e312af8/src/narration/classes/ChoiceMenuOption.ts#L24)

Function to create a new choice menu option.

## Type Parameters

### T

`T` *extends* [`StorageObjectType`](../type-aliases/StorageObjectType.md)

## Parameters

### text

`string` \| `string`[]

### label

`string` \| [`Label`](../classes/Label.md)\<`T`\> \| [`LabelAbstract`](../classes/LabelAbstract.md)\<`any`, `T`, `number`\>

### props

`T`

### options?

`ChoiceMenuOptionOptions`

## Returns

[`ChoiceOptionInterface`](../interfaces/ChoiceOptionInterface.md)

## Example

```typescript
newChoiceOption("Hello", HelloLabel, {})
```
