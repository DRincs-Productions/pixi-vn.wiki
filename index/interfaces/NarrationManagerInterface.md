[**@drincs/pixi-vn**](../../index.md)

***

[@drincs/pixi-vn](../../modules.md) / [index](../index.md) / NarrationManagerInterface

# Interface: NarrationManagerInterface

Defined in: [src/narration/interfaces/NarrationManagerInterface.ts:16](https://github.com/DRincs-Productions/pixi-vn/blob/7defa306ed48369b7d29fdbd5eda5b6241ee2633/src/narration/interfaces/NarrationManagerInterface.ts#L16)

## Properties

### canContinue

> `readonly` **canContinue**: `boolean`

Defined in: [src/narration/interfaces/NarrationManagerInterface.ts:82](https://github.com/DRincs-Productions/pixi-vn/blob/7defa306ed48369b7d29fdbd5eda5b6241ee2633/src/narration/interfaces/NarrationManagerInterface.ts#L82)

Return if can go to the next step. It's `false` when:
- A `step` is running
- The player must "make a choice"
- The player must "enter a value"

#### Returns

True if can go to the next step.

***

### continue

> **continue**: (`props`, `options?`) => `Promise`\<[`StepLabelResultType`](../type-aliases/StepLabelResultType.md)\>

Defined in: [src/narration/interfaces/NarrationManagerInterface.ts:108](https://github.com/DRincs-Productions/pixi-vn/blob/7defa306ed48369b7d29fdbd5eda5b6241ee2633/src/narration/interfaces/NarrationManagerInterface.ts#L108)

Execute the next step and add it to the history. If a step is already running, it will put the request in the queue,
and when the step is finished, it will execute the next step.

#### Parameters

##### props

`StepLabelProps`

The props to pass to the step.

##### options?

The options.

###### runNow?

`boolean`

If true, ignore the running step, ignore the choice menu/required input and run the next step immediately.

###### steps?

`number`

The number of steps to advance. Must be a valid finite number greater than 0.
If NaN, Infinity, or a value less than or equal to 0 is provided, the implementation
will emit a warning and return early without advancing steps.

**Default**

```ts
1
```

#### Returns

`Promise`\<[`StepLabelResultType`](../type-aliases/StepLabelResultType.md)\>

StepLabelResultType or undefined.

#### Example

```ts
    function nextOnClick() {
    setLoading(true)
    narration.continue(yourParams)
        .then((result) => {
            setUpdate((p) => p + 1)
            setLoading(false)
            if (result) {
                // your code
            }
        })
        .catch((e) => {
            setLoading(false)
            console.error(e)
        })
}
```

***

### currentStepTimesCounter

> **currentStepTimesCounter**: `number`

Defined in: [src/narration/interfaces/NarrationManagerInterface.ts:27](https://github.com/DRincs-Productions/pixi-vn/blob/7defa306ed48369b7d29fdbd5eda5b6241ee2633/src/narration/interfaces/NarrationManagerInterface.ts#L27)

Counter of execution times of the current step. Current execution is also included. Starts from 1.

**Attention**: if the step index is edited or the code of step is edited, the counter will be reset.

You can restart the counter in this way:
```ts
narration.currentStepTimesCounter = 0
```

***

### dialogGlue

> **dialogGlue**: `boolean`

Defined in: [src/narration/interfaces/NarrationManagerInterface.ts:209](https://github.com/DRincs-Productions/pixi-vn/blob/7defa306ed48369b7d29fdbd5eda5b6241ee2633/src/narration/interfaces/NarrationManagerInterface.ts#L209)

If true, the next dialogue text will be added to the current dialogue text.

***

### input

> `readonly` **input**: [`NarrationInputInterface`](NarrationInputInterface.md)

Defined in: [src/narration/interfaces/NarrationManagerInterface.ts:63](https://github.com/DRincs-Productions/pixi-vn/blob/7defa306ed48369b7d29fdbd5eda5b6241ee2633/src/narration/interfaces/NarrationManagerInterface.ts#L63)

Namespace for operations on the input requested to the player.

***

### labels

> `readonly` **labels**: [`NarrationLabelsInterface`](NarrationLabelsInterface.md)

Defined in: [src/narration/interfaces/NarrationManagerInterface.ts:67](https://github.com/DRincs-Productions/pixi-vn/blob/7defa306ed48369b7d29fdbd5eda5b6241ee2633/src/narration/interfaces/NarrationManagerInterface.ts#L67)

Namespace for operations on the opened labels.

***

### queries

> `readonly` **queries**: [`NarrationQueriesInterface`](NarrationQueriesInterface.md)

Defined in: [src/narration/interfaces/NarrationManagerInterface.ts:71](https://github.com/DRincs-Productions/pixi-vn/blob/7defa306ed48369b7d29fdbd5eda5b6241ee2633/src/narration/interfaces/NarrationManagerInterface.ts#L71)

Namespace for queries about the current state of the narration.

***

### stepCounter

> `readonly` **stepCounter**: `number`

Defined in: [src/narration/interfaces/NarrationManagerInterface.ts:51](https://github.com/DRincs-Productions/pixi-vn/blob/7defa306ed48369b7d29fdbd5eda5b6241ee2633/src/narration/interfaces/NarrationManagerInterface.ts#L51)

This counter corresponds to the total number of steps that have been executed so far.

**Not is the history.stepsHistory.length - 1.**

## Accessors

### choices

#### Get Signature

> **get** **choices**(): [`NarrationChoicesInterface`](NarrationChoicesInterface.md)

Defined in: [src/narration/interfaces/NarrationManagerInterface.ts:190](https://github.com/DRincs-Productions/pixi-vn/blob/7defa306ed48369b7d29fdbd5eda5b6241ee2633/src/narration/interfaces/NarrationManagerInterface.ts#L190)

Namespace for operations on the choices to be shown in the game.

##### Returns

[`NarrationChoicesInterface`](NarrationChoicesInterface.md)

#### Set Signature

> **set** **choices**(`data`): `void`

Defined in: [src/narration/interfaces/NarrationManagerInterface.ts:205](https://github.com/DRincs-Productions/pixi-vn/blob/7defa306ed48369b7d29fdbd5eda5b6241ee2633/src/narration/interfaces/NarrationManagerInterface.ts#L205)

Shortcut for [NarrationChoicesInterface.list](NarrationChoicesInterface.md#list).

##### Throws

when a choice contains functions or class instances that cannot be serialized to JSON.

##### Example

```ts
narration.choices = [
    newChoiceOption("Events Test", EventsTestLabel, {}),
    newChoiceOption("Show Image Test", ShowImageTest, { image: "imageId" }, "call"),
    newChoiceOption("Ticker Test", TickerTestLabel, {}),
    newChoiceOption("Tinting Test", TintingTestLabel, {}, "jump"),
    newChoiceOption("Base Canvas Element Test", BaseCanvasElementTestLabel, {})
]
```

##### Parameters

###### data

[`StoredChoiceInterface`](../type-aliases/StoredChoiceInterface.md)[] \| `undefined`

##### Returns

`void`

***

### dialogue

#### Get Signature

> **get** **dialogue**(): [`DialogueInterface`](DialogueInterface.md) \| `undefined`

Defined in: [src/narration/interfaces/NarrationManagerInterface.ts:181](https://github.com/DRincs-Productions/pixi-vn/blob/7defa306ed48369b7d29fdbd5eda5b6241ee2633/src/narration/interfaces/NarrationManagerInterface.ts#L181)

Dialogue to be shown in the game

##### Returns

[`DialogueInterface`](DialogueInterface.md) \| `undefined`

#### Set Signature

> **set** **dialogue**(`props`): `void`

Defined in: [src/narration/interfaces/NarrationManagerInterface.ts:186](https://github.com/DRincs-Productions/pixi-vn/blob/7defa306ed48369b7d29fdbd5eda5b6241ee2633/src/narration/interfaces/NarrationManagerInterface.ts#L186)

Dialogue to be shown in the game

##### Throws

when the dialogue contains functions or class instances that cannot be serialized to JSON.

##### Parameters

###### props

`string` \| `string`[] \| [`DialogueInterface`](DialogueInterface.md) \| `undefined`

##### Returns

`void`

## Methods

### addCurrentStepToHistory()

> **addCurrentStepToHistory**(): `Promise`\<`void`\>

Defined in: [src/narration/interfaces/NarrationManagerInterface.ts:59](https://github.com/DRincs-Productions/pixi-vn/blob/7defa306ed48369b7d29fdbd5eda5b6241ee2633/src/narration/interfaces/NarrationManagerInterface.ts#L59)

Save the current step to the history.

#### Returns

`Promise`\<`void`\>

A promise that resolves once the history is saved and the step counter is updated.

***

### call()

> **call**\<`T`\>(`label`, `props`): `Promise`\<[`StepLabelResultType`](../type-aliases/StepLabelResultType.md)\>

Defined in: [src/narration/interfaces/NarrationManagerInterface.ts:145](https://github.com/DRincs-Productions/pixi-vn/blob/7defa306ed48369b7d29fdbd5eda5b6241ee2633/src/narration/interfaces/NarrationManagerInterface.ts#L145)

Execute the label, add the label to the history and execute the next step of the label.

#### Type Parameters

##### T

`T` *extends* `object` = \{ \}

#### Parameters

##### label

`string` \| [`LabelAbstract`](../classes/LabelAbstract.md)\<`any`, `T`, `number`\>

The label to execute or the id of the label

##### props

[`StepLabelPropsType`](../type-aliases/StepLabelPropsType.md)\<`T`\>

The props to pass to the label.

#### Returns

`Promise`\<[`StepLabelResultType`](../type-aliases/StepLabelResultType.md)\>

StepLabelResultType or undefined.

#### Throws

when the label is not found in the registered labels.

#### Examples

```ts
narration.call(startLabel, yourParams).then((result) => {
    if (result) {
        // your code
    }
})
```

```ts
// if you use it in a step label you should return the result.
return narration.call(startLabel).then((result) => {
    return result
})
```

***

### clear()

> **clear**(): `void`

Defined in: [src/narration/interfaces/NarrationManagerInterface.ts:214](https://github.com/DRincs-Productions/pixi-vn/blob/7defa306ed48369b7d29fdbd5eda5b6241ee2633/src/narration/interfaces/NarrationManagerInterface.ts#L214)

Clear all narration data

#### Returns

`void`

***

### export()

> **export**(): [`NarrationGameState`](NarrationGameState.md)

Defined in: [src/narration/interfaces/NarrationManagerInterface.ts:222](https://github.com/DRincs-Productions/pixi-vn/blob/7defa306ed48369b7d29fdbd5eda5b6241ee2633/src/narration/interfaces/NarrationManagerInterface.ts#L222)

Export the narration to an object.

#### Returns

[`NarrationGameState`](NarrationGameState.md)

The narration in an object.

***

### getRandomNumber()

> **getRandomNumber**(`min`, `max`, `options?`): `number` \| `undefined`

Defined in: [src/narration/interfaces/NarrationManagerInterface.ts:35](https://github.com/DRincs-Productions/pixi-vn/blob/7defa306ed48369b7d29fdbd5eda5b6241ee2633/src/narration/interfaces/NarrationManagerInterface.ts#L35)

Get a random number between min and max.

#### Parameters

##### min

`number`

The minimum number.

##### max

`number`

The maximum number.

##### options?

The options.

###### onceOnly?

`boolean`

If `true`, the number will be generated only once for the current `step` of the `label` (default: `false`). Note: `min` and `max` affect the storage of already generated numbers.

**Default**

```ts
false
```

#### Returns

`number` \| `undefined`

The random number or undefined. If options.onceonly is true and all numbers between min and max have already been generated, it will return undefined.

***

### jump()

> **jump**\<`T`\>(`label`, `props`): `Promise`\<[`StepLabelResultType`](../type-aliases/StepLabelResultType.md)\>

Defined in: [src/narration/interfaces/NarrationManagerInterface.ts:171](https://github.com/DRincs-Productions/pixi-vn/blob/7defa306ed48369b7d29fdbd5eda5b6241ee2633/src/narration/interfaces/NarrationManagerInterface.ts#L171)

Execute the label, replace the current label in the history with the new label and execute the next step of the label.

#### Type Parameters

##### T

`T` *extends* `object`

#### Parameters

##### label

`string` \| [`LabelAbstract`](../classes/LabelAbstract.md)\<`any`, `T`, `number`\>

The label to execute.

##### props

[`StepLabelPropsType`](../type-aliases/StepLabelPropsType.md)\<`T`\>

The props to pass to the label or the id of the label

#### Returns

`Promise`\<[`StepLabelResultType`](../type-aliases/StepLabelResultType.md)\>

StepLabelResultType or undefined.

#### Throws

when the label is not found in the registered labels.

#### Examples

```ts
narration.jump(startLabel, yourParams).then((result) => {
    if (result) {
        // your code
    }
})
```

```ts
// if you use it in a step label you should return the result.
return narration.jump(startLabel).then((result) => {
    return result
})
```

***

### restore()

> **restore**(`data`, `lastHistoryStep`): `Promise`\<`void`\>

Defined in: [src/narration/interfaces/NarrationManagerInterface.ts:227](https://github.com/DRincs-Productions/pixi-vn/blob/7defa306ed48369b7d29fdbd5eda5b6241ee2633/src/narration/interfaces/NarrationManagerInterface.ts#L227)

Restore the narration from an object.

#### Parameters

##### data

`object`

The narration in an object.

##### lastHistoryStep

`Omit`\<[`HistoryStep`](HistoryStep.md), `"diff"`\> \| `null`

#### Returns

`Promise`\<`void`\>
