[**@drincs/pixi-vn**](../../index.md)

***

[@drincs/pixi-vn](../../modules.md) / [index](../index.md) / CanvasManagerStatic

# Class: CanvasManagerStatic

Defined in: [src/canvas/CanvasManagerStatic.ts:19](https://github.com/DRincs-Productions/pixi-vn/blob/7ee33ff7070f223cf2f8dba4fdd65ca469cc8bef/src/canvas/CanvasManagerStatic.ts#L19)

This class is responsible for managing the canvas, the tickers, the events, and the window size and the children of the window.

## Properties

### \_currentTickers

> `readonly` `static` **\_currentTickers**: `Map`\<`string`, [`TickerInfo`](../interfaces/TickerInfo.md)\<`any`\>\>

Defined in: [src/canvas/CanvasManagerStatic.ts:250](https://github.com/DRincs-Productions/pixi-vn/blob/7ee33ff7070f223cf2f8dba4fdd65ca469cc8bef/src/canvas/CanvasManagerStatic.ts#L250)

***

### \_currentTickersSequence

> `readonly` `static` **\_currentTickersSequence**: `Map`\<`string`, `Map`\<`string`, [`TickersSequence`](../interfaces/TickersSequence.md)\>\>

Defined in: [src/canvas/CanvasManagerStatic.ts:251](https://github.com/DRincs-Productions/pixi-vn/blob/7ee33ff7070f223cf2f8dba4fdd65ca469cc8bef/src/canvas/CanvasManagerStatic.ts#L251)

***

### \_currentTickersTimeouts

> `readonly` `static` **\_currentTickersTimeouts**: `Map`\<`string`, [`TickerTimeoutHistory`](../interfaces/TickerTimeoutHistory.md)\>

Defined in: [src/canvas/CanvasManagerStatic.ts:261](https://github.com/DRincs-Productions/pixi-vn/blob/7ee33ff7070f223cf2f8dba4fdd65ca469cc8bef/src/canvas/CanvasManagerStatic.ts#L261)

***

### \_isInitialized

> `static` **\_isInitialized**: `boolean` = `false`

Defined in: [src/canvas/CanvasManagerStatic.ts:51](https://github.com/DRincs-Productions/pixi-vn/blob/7ee33ff7070f223cf2f8dba4fdd65ca469cc8bef/src/canvas/CanvasManagerStatic.ts#L51)

***

### \_tickersToCompleteOnStepEnd

> `readonly` `static` **\_tickersToCompleteOnStepEnd**: `object`

Defined in: [src/canvas/CanvasManagerStatic.ts:262](https://github.com/DRincs-Productions/pixi-vn/blob/7ee33ff7070f223cf2f8dba4fdd65ca469cc8bef/src/canvas/CanvasManagerStatic.ts#L262)

#### stepAlias

> **stepAlias**: `object`[]

#### tikersIds

> **tikersIds**: `object`[]

***

### canvasHeight

> `static` **canvasHeight**: `number` = `300`

Defined in: [src/canvas/CanvasManagerStatic.ts:50](https://github.com/DRincs-Productions/pixi-vn/blob/7ee33ff7070f223cf2f8dba4fdd65ca469cc8bef/src/canvas/CanvasManagerStatic.ts#L50)

***

### canvasWidth

> `static` **canvasWidth**: `number` = `300`

Defined in: [src/canvas/CanvasManagerStatic.ts:49](https://github.com/DRincs-Productions/pixi-vn/blob/7ee33ff7070f223cf2f8dba4fdd65ca469cc8bef/src/canvas/CanvasManagerStatic.ts#L49)

***

### htmlLayers

> `static` **htmlLayers**: `HTMLElement`[] = `[]`

Defined in: [src/canvas/CanvasManagerStatic.ts:48](https://github.com/DRincs-Productions/pixi-vn/blob/7ee33ff7070f223cf2f8dba4fdd65ca469cc8bef/src/canvas/CanvasManagerStatic.ts#L48)

This is the div that have same size of the canvas.
This is useful to put interface elements.
You can use React or other framework to put elements in this div.

## Accessors

### app

#### Get Signature

> **get** `static` **app**(): `Application`\<`Renderer`\>

Defined in: [src/canvas/CanvasManagerStatic.ts:27](https://github.com/DRincs-Productions/pixi-vn/blob/7ee33ff7070f223cf2f8dba4fdd65ca469cc8bef/src/canvas/CanvasManagerStatic.ts#L27)

The Pixi.js application instance.

##### Throws

when the canvas has not been initialized yet (i.e. before calling `Game.init()`).

##### Returns

`Application`\<`Renderer`\>

***

### childrenAliasesOrder

#### Get Signature

> **get** `static` **childrenAliasesOrder**(): `string`[]

Defined in: [src/canvas/CanvasManagerStatic.ts:218](https://github.com/DRincs-Productions/pixi-vn/blob/7ee33ff7070f223cf2f8dba4fdd65ca469cc8bef/src/canvas/CanvasManagerStatic.ts#L218)

The order of the elements in the canvas, is determined by the zIndex.

##### Returns

`string`[]

***

### currentTickersSequence

#### Get Signature

> **get** `static` **currentTickersSequence**(): `object`

Defined in: [src/canvas/CanvasManagerStatic.ts:252](https://github.com/DRincs-Productions/pixi-vn/blob/7ee33ff7070f223cf2f8dba4fdd65ca469cc8bef/src/canvas/CanvasManagerStatic.ts#L252)

##### Returns

`object`

***

### currentTickersWithoutCreatedBySteps

#### Get Signature

> **get** `static` **currentTickersWithoutCreatedBySteps**(): `object`

Defined in: [src/canvas/CanvasManagerStatic.ts:231](https://github.com/DRincs-Productions/pixi-vn/blob/7ee33ff7070f223cf2f8dba4fdd65ca469cc8bef/src/canvas/CanvasManagerStatic.ts#L231)

Edit Tickers Methods

##### Returns

`object`

***

### gameLayer

#### Get Signature

> **get** `static` **gameLayer**(): `Container`\<`ContainerChild`\>

Defined in: [src/canvas/CanvasManagerStatic.ts:34](https://github.com/DRincs-Productions/pixi-vn/blob/7ee33ff7070f223cf2f8dba4fdd65ca469cc8bef/src/canvas/CanvasManagerStatic.ts#L34)

##### Returns

`Container`\<`ContainerChild`\>

## Methods

### addHtmlLayer()

> `static` **addHtmlLayer**(`id`, `element`, `style?`): `HTMLDivElement`

Defined in: [src/canvas/CanvasManagerStatic.ts:135](https://github.com/DRincs-Productions/pixi-vn/blob/7ee33ff7070f223cf2f8dba4fdd65ca469cc8bef/src/canvas/CanvasManagerStatic.ts#L135)

#### Parameters

##### id

`string`

##### element

`HTMLElement`

##### style?

`Partial`\<`Pick`\<`CSSStyleDeclaration`, `"position"` \| `"pointerEvents"` \| `"userSelect"`\>\> = `{}`

#### Returns

`HTMLDivElement`

***

### addTickerTimeoutInfo()

> `static` **addTickerTimeoutInfo**(`aliases`, `ticker`, `timeout`, `canBeDeletedBeforeEnd`): `void`

Defined in: [src/canvas/CanvasManagerStatic.ts:273](https://github.com/DRincs-Productions/pixi-vn/blob/7ee33ff7070f223cf2f8dba4fdd65ca469cc8bef/src/canvas/CanvasManagerStatic.ts#L273)

#### Parameters

##### aliases

`string` \| `string`[]

##### ticker

`string`

##### timeout

`string`

##### canBeDeletedBeforeEnd

`boolean`

#### Returns

`void`

***

### generateTickerId()

> `static` **generateTickerId**(...`args`): `string`

Defined in: [src/canvas/CanvasManagerStatic.ts:266](https://github.com/DRincs-Productions/pixi-vn/blob/7ee33ff7070f223cf2f8dba4fdd65ca469cc8bef/src/canvas/CanvasManagerStatic.ts#L266)

#### Parameters

##### args

...`any`[]

#### Returns

`string`

***

### getHtmlLayer()

> `static` **getHtmlLayer**(`id`): `HTMLElement` \| `undefined`

Defined in: [src/canvas/CanvasManagerStatic.ts:160](https://github.com/DRincs-Productions/pixi-vn/blob/7ee33ff7070f223cf2f8dba4fdd65ca469cc8bef/src/canvas/CanvasManagerStatic.ts#L160)

#### Parameters

##### id

`string`

#### Returns

`HTMLElement` \| `undefined`

***

### init()

> `static` **init**(`element`, `options?`, `devtoolsOptions?`): `Promise`\<`void`\>

Defined in: [src/canvas/CanvasManagerStatic.ts:53](https://github.com/DRincs-Productions/pixi-vn/blob/7ee33ff7070f223cf2f8dba4fdd65ca469cc8bef/src/canvas/CanvasManagerStatic.ts#L53)

#### Parameters

##### element

`HTMLElement`

##### options?

`Partial`\<[`ApplicationOptions`](../interfaces/ApplicationOptions.md)\> & `object`

##### devtoolsOptions?

`Devtools`

#### Returns

`Promise`\<`void`\>

***

### removeHtmlLayer()

> `static` **removeHtmlLayer**(`id`): `void`

Defined in: [src/canvas/CanvasManagerStatic.ts:151](https://github.com/DRincs-Productions/pixi-vn/blob/7ee33ff7070f223cf2f8dba4fdd65ca469cc8bef/src/canvas/CanvasManagerStatic.ts#L151)

#### Parameters

##### id

`string`

#### Returns

`void`

***

### removeTickerTimeout()

> `static` **removeTickerTimeout**(`timeout`): `void`

Defined in: [src/canvas/CanvasManagerStatic.ts:294](https://github.com/DRincs-Productions/pixi-vn/blob/7ee33ff7070f223cf2f8dba4fdd65ca469cc8bef/src/canvas/CanvasManagerStatic.ts#L294)

#### Parameters

##### timeout

`string` \| `Timeout`

#### Returns

`void`

***

### removeTickerTimeoutInfo()

> `static` **removeTickerTimeoutInfo**(`timeout`): `void`

Defined in: [src/canvas/CanvasManagerStatic.ts:288](https://github.com/DRincs-Productions/pixi-vn/blob/7ee33ff7070f223cf2f8dba4fdd65ca469cc8bef/src/canvas/CanvasManagerStatic.ts#L288)

#### Parameters

##### timeout

`string` \| `Timeout`

#### Returns

`void`

***

### removeTickerTimeoutsByAlias()

> `static` **removeTickerTimeoutsByAlias**(`alias`, `checkCanBeDeletedBeforeEnd`): `void`

Defined in: [src/canvas/CanvasManagerStatic.ts:301](https://github.com/DRincs-Productions/pixi-vn/blob/7ee33ff7070f223cf2f8dba4fdd65ca469cc8bef/src/canvas/CanvasManagerStatic.ts#L301)

#### Parameters

##### alias

`string`

##### checkCanBeDeletedBeforeEnd

`boolean`

#### Returns

`void`
