[**@drincs/pixi-vn**](../../index.md)

***

[@drincs/pixi-vn](../../modules.md) / [index](../index.md) / NarrationManagerInterface

# Interface: NarrationManagerInterface

Defined in: [src/narration/interfaces/NarrationManagerInterface.ts:20](https://github.com/DRincs-Productions/pixi-vn/blob/2562f4f8b62800852b5026ad1af7227a5fbdd0e9/src/narration/interfaces/NarrationManagerInterface.ts#L20)

## Properties

### ~~alreadyCurrentStepMadeChoices~~

> `readonly` **alreadyCurrentStepMadeChoices**: `number`[] \| `undefined`

Defined in: [src/narration/interfaces/NarrationManagerInterface.ts:92](https://github.com/DRincs-Productions/pixi-vn/blob/2562f4f8b62800852b5026ad1af7227a5fbdd0e9/src/narration/interfaces/NarrationManagerInterface.ts#L92)

Get the choices already made in the current step. **Attention**: if the choice step index is edited or the code of choice step is edited, the result will be wrong.

#### Returns

The choices already made in the current step. If there are no choices, it will return undefined.

#### Deprecated

Use [queries](#queries).alreadyCurrentStepMadeChoices instead.

***

### canContinue

> `readonly` **canContinue**: `boolean`

Defined in: [src/narration/interfaces/NarrationManagerInterface.ts:139](https://github.com/DRincs-Productions/pixi-vn/blob/2562f4f8b62800852b5026ad1af7227a5fbdd0e9/src/narration/interfaces/NarrationManagerInterface.ts#L139)

Return if can go to the next step. It's `false` when:
- A `step` is running
- The player must "make a choice"
- The player must "enter a value"

#### Returns

True if can go to the next step.

***

### continue

> **continue**: (`props`, `options?`) => `Promise`\<[`StepLabelResultType`](../type-aliases/StepLabelResultType.md)\>

Defined in: [src/narration/interfaces/NarrationManagerInterface.ts:165](https://github.com/DRincs-Productions/pixi-vn/blob/2562f4f8b62800852b5026ad1af7227a5fbdd0e9/src/narration/interfaces/NarrationManagerInterface.ts#L165)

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

### ~~currentLabel~~

> `readonly` **currentLabel**: [`LabelAbstract`](../classes/LabelAbstract.md)\<`any`, \{ \}, `number`\> \| `undefined`

Defined in: [src/narration/interfaces/NarrationManagerInterface.ts:65](https://github.com/DRincs-Productions/pixi-vn/blob/2562f4f8b62800852b5026ad1af7227a5fbdd0e9/src/narration/interfaces/NarrationManagerInterface.ts#L65)

currentLabel is the current label that occurred during the progression of the steps.

#### Deprecated

Use [labels](#labels).current instead.

***

### currentStepTimesCounter

> **currentStepTimesCounter**: `number`

Defined in: [src/narration/interfaces/NarrationManagerInterface.ts:31](https://github.com/DRincs-Productions/pixi-vn/blob/2562f4f8b62800852b5026ad1af7227a5fbdd0e9/src/narration/interfaces/NarrationManagerInterface.ts#L31)

Counter of execution times of the current step. Current execution is also included. Starts from 1.

**Attention**: if the step index is edited or the code of step is edited, the counter will be reset.

You can restart the counter in this way:
```ts
narration.currentStepTimesCounter = 0
```

***

### dialogGlue

> **dialogGlue**: `boolean`

Defined in: [src/narration/interfaces/NarrationManagerInterface.ts:294](https://github.com/DRincs-Productions/pixi-vn/blob/2562f4f8b62800852b5026ad1af7227a5fbdd0e9/src/narration/interfaces/NarrationManagerInterface.ts#L294)

If true, the next dialogue text will be added to the current dialogue text.

***

### input

> `readonly` **input**: [`NarrationInputInterface`](NarrationInputInterface.md)

Defined in: [src/narration/interfaces/NarrationManagerInterface.ts:120](https://github.com/DRincs-Productions/pixi-vn/blob/2562f4f8b62800852b5026ad1af7227a5fbdd0e9/src/narration/interfaces/NarrationManagerInterface.ts#L120)

Namespace for operations on the input requested to the player.

***

### ~~inputType~~

> `readonly` **inputType**: `string` \| `undefined`

Defined in: [src/narration/interfaces/NarrationManagerInterface.ts:309](https://github.com/DRincs-Productions/pixi-vn/blob/2562f4f8b62800852b5026ad1af7227a5fbdd0e9/src/narration/interfaces/NarrationManagerInterface.ts#L309)

Returns the type of input prompt requested.

#### Deprecated

Use [input](#input).type instead.

***

### ~~inputValue~~

> **inputValue**: [`StorageElementType`](../type-aliases/StorageElementType.md)

Defined in: [src/narration/interfaces/NarrationManagerInterface.ts:299](https://github.com/DRincs-Productions/pixi-vn/blob/2562f4f8b62800852b5026ad1af7227a5fbdd0e9/src/narration/interfaces/NarrationManagerInterface.ts#L299)

The input value to be inserted by the player.

#### Deprecated

Use [input](#input).value instead.

***

### ~~isCurrentStepAlreadyOpened~~

> `readonly` **isCurrentStepAlreadyOpened**: `boolean`

Defined in: [src/narration/interfaces/NarrationManagerInterface.ts:98](https://github.com/DRincs-Productions/pixi-vn/blob/2562f4f8b62800852b5026ad1af7227a5fbdd0e9/src/narration/interfaces/NarrationManagerInterface.ts#L98)

Check if the current step is already completed.

#### Returns

True if the current step is already completed.

#### Deprecated

Use [queries](#queries).isCurrentStepAlreadyOpened instead.

***

### ~~isRequiredInput~~

> `readonly` **isRequiredInput**: `boolean`

Defined in: [src/narration/interfaces/NarrationManagerInterface.ts:304](https://github.com/DRincs-Productions/pixi-vn/blob/2562f4f8b62800852b5026ad1af7227a5fbdd0e9/src/narration/interfaces/NarrationManagerInterface.ts#L304)

If true, the player must enter a value.

#### Deprecated

Use [input](#input).isRequired instead.

***

### labels

> `readonly` **labels**: [`NarrationLabelsInterface`](NarrationLabelsInterface.md)

Defined in: [src/narration/interfaces/NarrationManagerInterface.ts:124](https://github.com/DRincs-Productions/pixi-vn/blob/2562f4f8b62800852b5026ad1af7227a5fbdd0e9/src/narration/interfaces/NarrationManagerInterface.ts#L124)

Namespace for operations on the opened labels.

***

### ~~openedLabels~~

> `readonly` **openedLabels**: [`OpenedLabel`](OpenedLabel.md)[]

Defined in: [src/narration/interfaces/NarrationManagerInterface.ts:60](https://github.com/DRincs-Productions/pixi-vn/blob/2562f4f8b62800852b5026ad1af7227a5fbdd0e9/src/narration/interfaces/NarrationManagerInterface.ts#L60)

The stack of the opened labels.

#### Deprecated

Use [labels](#labels).opened instead.

***

### queries

> `readonly` **queries**: [`NarrationQueriesInterface`](NarrationQueriesInterface.md)

Defined in: [src/narration/interfaces/NarrationManagerInterface.ts:128](https://github.com/DRincs-Productions/pixi-vn/blob/2562f4f8b62800852b5026ad1af7227a5fbdd0e9/src/narration/interfaces/NarrationManagerInterface.ts#L128)

Namespace for queries about the current state of the narration.

***

### stepCounter

> `readonly` **stepCounter**: `number`

Defined in: [src/narration/interfaces/NarrationManagerInterface.ts:55](https://github.com/DRincs-Productions/pixi-vn/blob/2562f4f8b62800852b5026ad1af7227a5fbdd0e9/src/narration/interfaces/NarrationManagerInterface.ts#L55)

This counter corresponds to the total number of steps that have been executed so far.

**Not is the history.stepsHistory.length - 1.**

## Accessors

### choices

#### Get Signature

> **get** **choices**(): [`NarrationChoicesInterface`](NarrationChoicesInterface.md)

Defined in: [src/narration/interfaces/NarrationManagerInterface.ts:275](https://github.com/DRincs-Productions/pixi-vn/blob/2562f4f8b62800852b5026ad1af7227a5fbdd0e9/src/narration/interfaces/NarrationManagerInterface.ts#L275)

Namespace for operations on the choices to be shown in the game.

##### Returns

[`NarrationChoicesInterface`](NarrationChoicesInterface.md)

#### Set Signature

> **set** **choices**(`data`): `void`

Defined in: [src/narration/interfaces/NarrationManagerInterface.ts:290](https://github.com/DRincs-Productions/pixi-vn/blob/2562f4f8b62800852b5026ad1af7227a5fbdd0e9/src/narration/interfaces/NarrationManagerInterface.ts#L290)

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

Defined in: [src/narration/interfaces/NarrationManagerInterface.ts:266](https://github.com/DRincs-Productions/pixi-vn/blob/2562f4f8b62800852b5026ad1af7227a5fbdd0e9/src/narration/interfaces/NarrationManagerInterface.ts#L266)

Dialogue to be shown in the game

##### Returns

[`DialogueInterface`](DialogueInterface.md) \| `undefined`

#### Set Signature

> **set** **dialogue**(`props`): `void`

Defined in: [src/narration/interfaces/NarrationManagerInterface.ts:271](https://github.com/DRincs-Productions/pixi-vn/blob/2562f4f8b62800852b5026ad1af7227a5fbdd0e9/src/narration/interfaces/NarrationManagerInterface.ts#L271)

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

Defined in: [src/narration/interfaces/NarrationManagerInterface.ts:116](https://github.com/DRincs-Productions/pixi-vn/blob/2562f4f8b62800852b5026ad1af7227a5fbdd0e9/src/narration/interfaces/NarrationManagerInterface.ts#L116)

Save the current step to the history.

#### Returns

`Promise`\<`void`\>

A promise that resolves once the history is saved and the step counter is updated.

***

### call()

> **call**\<`T`\>(`label`, `props`): `Promise`\<[`StepLabelResultType`](../type-aliases/StepLabelResultType.md)\>

Defined in: [src/narration/interfaces/NarrationManagerInterface.ts:202](https://github.com/DRincs-Productions/pixi-vn/blob/2562f4f8b62800852b5026ad1af7227a5fbdd0e9/src/narration/interfaces/NarrationManagerInterface.ts#L202)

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

Defined in: [src/narration/interfaces/NarrationManagerInterface.ts:326](https://github.com/DRincs-Productions/pixi-vn/blob/2562f4f8b62800852b5026ad1af7227a5fbdd0e9/src/narration/interfaces/NarrationManagerInterface.ts#L326)

Clear all narration data

#### Returns

`void`

***

### ~~closeAllLabels()~~

> **closeAllLabels**(): `void`

Defined in: [src/narration/interfaces/NarrationManagerInterface.ts:79](https://github.com/DRincs-Productions/pixi-vn/blob/2562f4f8b62800852b5026ad1af7227a5fbdd0e9/src/narration/interfaces/NarrationManagerInterface.ts#L79)

Close all labels and add them to the history. **Attention: This method can cause an unhandled game ending.**

#### Returns

`void`

#### Deprecated

Use [labels](#labels).closeAll instead.

***

### ~~closeCurrentLabel()~~

> **closeCurrentLabel**(): `void`

Defined in: [src/narration/interfaces/NarrationManagerInterface.ts:74](https://github.com/DRincs-Productions/pixi-vn/blob/2562f4f8b62800852b5026ad1af7227a5fbdd0e9/src/narration/interfaces/NarrationManagerInterface.ts#L74)

Close the current label and add it to the history.

#### Returns

`void`

#### Deprecated

Use [labels](#labels).closeCurrent instead.

***

### export()

> **export**(): [`NarrationGameState`](NarrationGameState.md)

Defined in: [src/narration/interfaces/NarrationManagerInterface.ts:334](https://github.com/DRincs-Productions/pixi-vn/blob/2562f4f8b62800852b5026ad1af7227a5fbdd0e9/src/narration/interfaces/NarrationManagerInterface.ts#L334)

Export the narration to an object.

#### Returns

[`NarrationGameState`](NarrationGameState.md)

The narration in an object.

***

### getRandomNumber()

> **getRandomNumber**(`min`, `max`, `options?`): `number` \| `undefined`

Defined in: [src/narration/interfaces/NarrationManagerInterface.ts:39](https://github.com/DRincs-Productions/pixi-vn/blob/2562f4f8b62800852b5026ad1af7227a5fbdd0e9/src/narration/interfaces/NarrationManagerInterface.ts#L39)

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

### ~~getTimesChoiceMade()~~

> **getTimesChoiceMade**(`index`): `number`

Defined in: [src/narration/interfaces/NarrationManagerInterface.ts:111](https://github.com/DRincs-Productions/pixi-vn/blob/2562f4f8b62800852b5026ad1af7227a5fbdd0e9/src/narration/interfaces/NarrationManagerInterface.ts#L111)

Get times a choice has been made in the current step.

#### Parameters

##### index

`number`

The index of the choice.

#### Returns

`number`

The number of times the choice has been made.

#### Deprecated

Use [queries](#queries).timesChoiceMade instead.

***

### ~~getTimesLabelOpened()~~

> **getTimesLabelOpened**(`label`): `number`

Defined in: [src/narration/interfaces/NarrationManagerInterface.ts:104](https://github.com/DRincs-Productions/pixi-vn/blob/2562f4f8b62800852b5026ad1af7227a5fbdd0e9/src/narration/interfaces/NarrationManagerInterface.ts#L104)

Get times a label has been opened

#### Parameters

##### label

`string`

#### Returns

`number`

times a label has been opened

#### Deprecated

Use [queries](#queries).timesLabelOpened instead.

***

### ~~isLabelAlreadyCompleted()~~

> **isLabelAlreadyCompleted**(`label`): `boolean`

Defined in: [src/narration/interfaces/NarrationManagerInterface.ts:86](https://github.com/DRincs-Productions/pixi-vn/blob/2562f4f8b62800852b5026ad1af7227a5fbdd0e9/src/narration/interfaces/NarrationManagerInterface.ts#L86)

Check if the label is already completed.

#### Parameters

##### label

`string` \| [`LabelAbstract`](../classes/LabelAbstract.md)\<`any`, \{ \}, `number`\>

The label to check.

#### Returns

`boolean`

True if the label is already completed.

#### Deprecated

Use [queries](#queries).isLabelAlreadyCompleted instead.

***

### jump()

> **jump**\<`T`\>(`label`, `props`): `Promise`\<[`StepLabelResultType`](../type-aliases/StepLabelResultType.md)\>

Defined in: [src/narration/interfaces/NarrationManagerInterface.ts:228](https://github.com/DRincs-Productions/pixi-vn/blob/2562f4f8b62800852b5026ad1af7227a5fbdd0e9/src/narration/interfaces/NarrationManagerInterface.ts#L228)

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

### ~~removeInputRequest()~~

> **removeInputRequest**(): `void`

Defined in: [src/narration/interfaces/NarrationManagerInterface.ts:321](https://github.com/DRincs-Productions/pixi-vn/blob/2562f4f8b62800852b5026ad1af7227a5fbdd0e9/src/narration/interfaces/NarrationManagerInterface.ts#L321)

Remove the input request.

#### Returns

`void`

#### Deprecated

Use [input](#input).removeRequest instead.

***

### ~~requestInput()~~

> **requestInput**(`info?`, `defaultValue?`): `void`

Defined in: [src/narration/interfaces/NarrationManagerInterface.ts:316](https://github.com/DRincs-Productions/pixi-vn/blob/2562f4f8b62800852b5026ad1af7227a5fbdd0e9/src/narration/interfaces/NarrationManagerInterface.ts#L316)

Returns `true` if the player must enter a value.

#### Parameters

##### info?

`Omit`\<[`InputInfo`](../type-aliases/InputInfo.md), `"isRequired"`\>

The input value to be inserted by the player.

##### defaultValue?

[`StorageElementType`](../type-aliases/StorageElementType.md)

The default value to be inserted.

#### Returns

`void`

#### Deprecated

Use [input](#input).request instead.

***

### restore()

> **restore**(`data`, `lastHistoryStep`): `Promise`\<`void`\>

Defined in: [src/narration/interfaces/NarrationManagerInterface.ts:339](https://github.com/DRincs-Productions/pixi-vn/blob/2562f4f8b62800852b5026ad1af7227a5fbdd0e9/src/narration/interfaces/NarrationManagerInterface.ts#L339)

Restore the narration from an object.

#### Parameters

##### data

`object`

The narration in an object.

##### lastHistoryStep

`Omit`\<[`HistoryStep`](HistoryStep.md), `"diff"`\> \| `null`

#### Returns

`Promise`\<`void`\>

***

### ~~selectChoice()~~

> **selectChoice**\<`T`\>(`item`, `props`): `Promise`\<[`StepLabelResultType`](../type-aliases/StepLabelResultType.md)\>

Defined in: [src/narration/interfaces/NarrationManagerInterface.ts:254](https://github.com/DRincs-Productions/pixi-vn/blob/2562f4f8b62800852b5026ad1af7227a5fbdd0e9/src/narration/interfaces/NarrationManagerInterface.ts#L254)

Select a choice from the choice menu. and close the choice menu.

#### Type Parameters

##### T

`T` *extends* `object`

#### Parameters

##### item

[`StoredIndexedChoiceInterface`](../type-aliases/StoredIndexedChoiceInterface.md)

##### props

[`StepLabelPropsType`](../type-aliases/StepLabelPropsType.md)\<`T`\>

#### Returns

`Promise`\<[`StepLabelResultType`](../type-aliases/StepLabelResultType.md)\>

#### Throws

when the choice type is not `"call"`, `"jump"`, or `"close"`.

#### Example

```ts
narration.selectChoice(item, {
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

#### Deprecated

Use [choices](#choices).select instead.
