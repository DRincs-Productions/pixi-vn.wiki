[**@drincs/pixi-vn**](../../README.md)

***

[@drincs/pixi-vn](../../README.md) / [index](../README.md) / CloseChoiceOptionInterface

# Interface: CloseChoiceOptionInterface

Defined in: [src/narration/interfaces/StoredChoiceInterface.ts:18](https://github.com/DRincs-Productions/pixi-vn/blob/813ff9b73315ac4104347e96283da0282e312af8/src/narration/interfaces/StoredChoiceInterface.ts#L18)

## Extends

- `Omit`\<`ChoiceInterface`, `"label"` \| `"type"` \| `"closeCurrentLabel"`\>

## Properties

### autoSelect?

> `optional` **autoSelect?**: `boolean`

Defined in: [src/pixi-vn.d.ts:65](https://github.com/DRincs-Productions/pixi-vn/blob/813ff9b73315ac4104347e96283da0282e312af8/src/pixi-vn.d.ts#L65)

If this is true and if is the only choice, it will be automatically selected, and call/jump to the label.

#### Inherited from

`Omit.autoSelect`

***

### closeCurrentLabel?

> `optional` **closeCurrentLabel?**: `boolean`

Defined in: [src/narration/interfaces/StoredChoiceInterface.ts:27](https://github.com/DRincs-Productions/pixi-vn/blob/813ff9b73315ac4104347e96283da0282e312af8/src/narration/interfaces/StoredChoiceInterface.ts#L27)

If true, the current label will be closed

***

### oneTime?

> `optional` **oneTime?**: `boolean`

Defined in: [src/pixi-vn.d.ts:57](https://github.com/DRincs-Productions/pixi-vn/blob/813ff9b73315ac4104347e96283da0282e312af8/src/pixi-vn.d.ts#L57)

If this is true, the choice can only be made once.

#### Inherited from

`Omit.oneTime`

***

### onlyHaveNoChoice?

> `optional` **onlyHaveNoChoice?**: `boolean`

Defined in: [src/pixi-vn.d.ts:61](https://github.com/DRincs-Productions/pixi-vn/blob/813ff9b73315ac4104347e96283da0282e312af8/src/pixi-vn.d.ts#L61)

If this is true, the choice can see only if there are no other choices. For example, all choices are one-time choices and they are already selected.

#### Inherited from

`Omit.onlyHaveNoChoice`

***

### props?

> `optional` **props?**: `any`

Defined in: [src/pixi-vn.d.ts:73](https://github.com/DRincs-Productions/pixi-vn/blob/813ff9b73315ac4104347e96283da0282e312af8/src/pixi-vn.d.ts#L73)

Properties to be passed to the label and olther parameters that you can use when get all the choice menu options.

#### Inherited from

`Omit.props`

***

### text

> **text**: `string` \| `string`[]

Defined in: [src/pixi-vn.d.ts:45](https://github.com/DRincs-Productions/pixi-vn/blob/813ff9b73315ac4104347e96283da0282e312af8/src/pixi-vn.d.ts#L45)

Text to be displayed in the menu

#### Inherited from

`Omit.text`

***

### type

> **type**: `"close"`

Defined in: [src/narration/interfaces/StoredChoiceInterface.ts:23](https://github.com/DRincs-Productions/pixi-vn/blob/813ff9b73315ac4104347e96283da0282e312af8/src/narration/interfaces/StoredChoiceInterface.ts#L23)

Type of the label to be opened
