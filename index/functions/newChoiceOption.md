[**@drincs/pixi-vn**](../../index.md)

***

[@drincs/pixi-vn](../../modules.md) / [index](../index.md) / newChoiceOption

# Function: newChoiceOption()

> **newChoiceOption**\<`T`\>(`text`, `label`, `props`, `options?`): [`ChoiceOptionInterface`](../interfaces/ChoiceOptionInterface.md)

Defined in: [src/narration/classes/ChoiceMenuOption.ts:24](https://github.com/DRincs-Productions/pixi-vn/blob/f23b19de5082f4b4e25f9d3eca6e269b8cca5408/src/narration/classes/ChoiceMenuOption.ts#L24)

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

```ts
newChoiceOption("Hello", HelloLabel, {})
```
