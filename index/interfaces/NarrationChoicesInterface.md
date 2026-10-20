[**@drincs/pixi-vn**](../../index.md)

***

[@drincs/pixi-vn](../../modules.md) / [index](../index.md) / NarrationChoicesInterface

# Interface: NarrationChoicesInterface

Defined in: [src/narration/interfaces/NarrationChoicesInterface.ts:5](https://github.com/DRincs-Productions/pixi-vn/blob/5fbc7900f9e0a0c0af061a2b8122cc78ed3425f1/src/narration/interfaces/NarrationChoicesInterface.ts#L5)

## Accessors

### list

#### Get Signature

> **get** **list**(): [`StoredIndexedChoiceInterface`](../type-aliases/StoredIndexedChoiceInterface.md)[] \| `undefined`

Defined in: [src/narration/interfaces/NarrationChoicesInterface.ts:9](https://github.com/DRincs-Productions/pixi-vn/blob/5fbc7900f9e0a0c0af061a2b8122cc78ed3425f1/src/narration/interfaces/NarrationChoicesInterface.ts#L9)

The choices to be shown in the game.

##### Returns

[`StoredIndexedChoiceInterface`](../type-aliases/StoredIndexedChoiceInterface.md)[] \| `undefined`

#### Set Signature

> **set** **list**(`data`): `void`

Defined in: [src/narration/interfaces/NarrationChoicesInterface.ts:14](https://github.com/DRincs-Productions/pixi-vn/blob/5fbc7900f9e0a0c0af061a2b8122cc78ed3425f1/src/narration/interfaces/NarrationChoicesInterface.ts#L14)

The choices to be shown in the game.

##### Throws

when a choice contains functions or class instances that cannot be serialized to JSON.

##### Parameters

###### data

[`StoredChoiceInterface`](../type-aliases/StoredChoiceInterface.md)[] \| `undefined`

##### Returns

`void`

## Methods

### select()

> **select**\<`T`\>(`item`, `props`): `Promise`\<[`StepLabelResultType`](../type-aliases/StepLabelResultType.md)\>

Defined in: [src/narration/interfaces/NarrationChoicesInterface.ts:36](https://github.com/DRincs-Productions/pixi-vn/blob/5fbc7900f9e0a0c0af061a2b8122cc78ed3425f1/src/narration/interfaces/NarrationChoicesInterface.ts#L36)

Select a choice from the choice menu, and close the choice menu.

#### Type Parameters

##### T

`T` *extends* `object`

#### Parameters

##### item

[`StoredIndexedChoiceInterface`](../type-aliases/StoredIndexedChoiceInterface.md)

The choice item selected by the player.

##### props

[`StepLabelPropsType`](../type-aliases/StepLabelPropsType.md)\<`T`\>

The props to pass to the label.

#### Returns

`Promise`\<[`StepLabelResultType`](../type-aliases/StepLabelResultType.md)\>

StepLabelResultType or undefined.

#### Throws

when the choice type is not `"call"`, `"jump"`, or `"close"`.

#### Example

```ts
narration.choices.select(item, {
    navigate: navigate,
    // your props
    ...item.props
})
    .then(() => {
        // your code
    })
    .catch((e) => {
        // your code
    })
```
