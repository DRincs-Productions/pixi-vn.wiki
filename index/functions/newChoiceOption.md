[**@drincs/pixi-vn**](../../index.md)

***

[@drincs/pixi-vn](../../modules.md) / [index](../index.md) / newChoiceOption

# Function: newChoiceOption()

> **newChoiceOption**\<`T`\>(`text`, `label`, `props`, `options?`): [`ChoiceOptionInterface`](../interfaces/ChoiceOptionInterface.md)

Defined in: [src/narration/classes/ChoiceMenuOption.ts:29](https://github.com/DRincs-Productions/pixi-vn/blob/0aa04f4766a2fbdd0413f263bd6b541baffd35d0/src/narration/classes/ChoiceMenuOption.ts#L29)

Function to create a new choice menu option.

## Type Parameters

### T

`T` *extends* [`StorageObjectType`](../type-aliases/StorageObjectType.md)

## Parameters

### text

`string` \| `string`[]

The text displayed in the choice menu.

### label

`string` \| [`Label`](../classes/Label.md)\<`T`\> \| [`LabelAbstract`](../classes/LabelAbstract.md)\<`any`, `T`, `number`\>

The `label` to call when the player selects the option.

### props

`T`

The properties passed to the `label`. If the `label` does not require parameters, pass an empty object `{}`.

### options?

`ChoiceMenuOptionOptions`

An object with the `choice`'s options

## Returns

[`ChoiceOptionInterface`](../interfaces/ChoiceOptionInterface.md)

## Example

```ts
newChoiceOption("Hello", HelloLabel, {})
```
