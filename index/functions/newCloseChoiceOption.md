[**@drincs/pixi-vn**](../../index.md)

***

[@drincs/pixi-vn](../../modules.md) / [index](../index.md) / newCloseChoiceOption

# Function: newCloseChoiceOption()

> **newCloseChoiceOption**(`text`, `options?`): [`CloseChoiceOptionInterface`](../interfaces/CloseChoiceOptionInterface.md)

Defined in: [src/narration/classes/CloseChoiceOption.ts:24](https://github.com/DRincs-Productions/pixi-vn/blob/a12416379d7410c5c0b8d3192fb8a6bcfd036107/src/narration/classes/CloseChoiceOption.ts#L24)

In addition to `newChoiceOption`, you can use `newCloseChoiceOption` to create a closing option.
This closes the choice menu and continues with the `steps`, without calling any `label`.

## Parameters

### text

`string` \| `string`[]

The text displayed in the choice menu.

### options?

`ChoiceMenuOptionCloseOptions`

An object with the `choice`'s options

## Returns

[`CloseChoiceOptionInterface`](../interfaces/CloseChoiceOptionInterface.md)

## Example

```ts
newCloseChoiceOption("Return")
```
