[**@drincs/pixi-vn**](../../index.md)

***

[@drincs/pixi-vn](../../modules.md) / [index](../index.md) / ChoiceOptionInterface

# Interface: ChoiceOptionInterface

Defined in: [src/narration/interfaces/StoredChoiceInterface.ts:6](https://github.com/DRincs-Productions/pixi-vn/blob/75114a0ff5238663903fe7419b4b6c9f5c3e3e41/src/narration/interfaces/StoredChoiceInterface.ts#L6)

## Extends

- `Omit`\<`ChoiceInterface`, `"label"` \| `"type"` \| `"closeCurrentLabel"`\>

## Properties

### autoSelect?

> `optional` **autoSelect?**: `boolean`

Defined in: [src/pixi-vn.d.ts:66](https://github.com/DRincs-Productions/pixi-vn/blob/75114a0ff5238663903fe7419b4b6c9f5c3e3e41/src/pixi-vn.d.ts#L66)

If `true` and it is the only choice, it will be selected automatically.

#### Inherited from

`Omit.autoSelect`

***

### label

> **label**: `string`

Defined in: [src/narration/interfaces/StoredChoiceInterface.ts:11](https://github.com/DRincs-Productions/pixi-vn/blob/75114a0ff5238663903fe7419b4b6c9f5c3e3e41/src/narration/interfaces/StoredChoiceInterface.ts#L11)

Label Id to be opened when the option is selected

***

### oneTime?

> `optional` **oneTime?**: `boolean`

Defined in: [src/pixi-vn.d.ts:57](https://github.com/DRincs-Productions/pixi-vn/blob/75114a0ff5238663903fe7419b4b6c9f5c3e3e41/src/pixi-vn.d.ts#L57)

If `true`, the choice can only be made once.

#### Inherited from

`Omit.oneTime`

***

### onlyHaveNoChoice?

> `optional` **onlyHaveNoChoice?**: `boolean`

Defined in: [src/pixi-vn.d.ts:62](https://github.com/DRincs-Productions/pixi-vn/blob/75114a0ff5238663903fe7419b4b6c9f5c3e3e41/src/pixi-vn.d.ts#L62)

If `true`, the choice is shown only if there are no other choices.
For example, all choices are one-time choices and they are already selected.

#### Inherited from

`Omit.onlyHaveNoChoice`

***

### props?

> `optional` **props?**: `any`

Defined in: [src/pixi-vn.d.ts:74](https://github.com/DRincs-Productions/pixi-vn/blob/75114a0ff5238663903fe7419b4b6c9f5c3e3e41/src/pixi-vn.d.ts#L74)

Properties to be passed to the label and olther parameters that you can use when get all the choice menu options.

#### Inherited from

`Omit.props`

***

### text

> **text**: `string` \| `string`[]

Defined in: [src/pixi-vn.d.ts:45](https://github.com/DRincs-Productions/pixi-vn/blob/75114a0ff5238663903fe7419b4b6c9f5c3e3e41/src/pixi-vn.d.ts#L45)

Text to be displayed in the menu

#### Inherited from

`Omit.text`

***

### type

> **type**: [`LabelRunModeType`](../type-aliases/LabelRunModeType.md)

Defined in: [src/narration/interfaces/StoredChoiceInterface.ts:15](https://github.com/DRincs-Productions/pixi-vn/blob/75114a0ff5238663903fe7419b4b6c9f5c3e3e41/src/narration/interfaces/StoredChoiceInterface.ts#L15)

Type of the label to be opened
