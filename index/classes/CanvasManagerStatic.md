[**@drincs/pixi-vn**](../../index.md)

***

[@drincs/pixi-vn](../../modules.md) / [index](../index.md) / CanvasManagerStatic

# Class: CanvasManagerStatic

Defined in: [src/canvas/CanvasManagerStatic.ts:19](https://github.com/DRincs-Productions/pixi-vn/blob/f88107903d57d28c9a60b44f6c67bf32eac374e0/src/canvas/CanvasManagerStatic.ts#L19)

This class is responsible for managing the canvas, the tickers, the events, and the window size and the children of the window.

## Properties

### \_currentTickers

> `readonly` `static` **\_currentTickers**: `Map`\<`string`, [`TickerInfo`](../interfaces/TickerInfo.md)\<`any`\>\>

Defined in: [src/canvas/CanvasManagerStatic.ts:252](https://github.com/DRincs-Productions/pixi-vn/blob/f88107903d57d28c9a60b44f6c67bf32eac374e0/src/canvas/CanvasManagerStatic.ts#L252)

***

### \_currentTickersSequence

> `readonly` `static` **\_currentTickersSequence**: `Map`\<`string`, `Map`\<`string`, [`TickersSequence`](../interfaces/TickersSequence.md)\>\>

Defined in: [src/canvas/CanvasManagerStatic.ts:253](https://github.com/DRincs-Productions/pixi-vn/blob/f88107903d57d28c9a60b44f6c67bf32eac374e0/src/canvas/CanvasManagerStatic.ts#L253)

***

### \_currentTickersTimeouts

> `readonly` `static` **\_currentTickersTimeouts**: `Map`\<`string`, [`TickerTimeoutHistory`](../interfaces/TickerTimeoutHistory.md)\>

Defined in: [src/canvas/CanvasManagerStatic.ts:263](https://github.com/DRincs-Productions/pixi-vn/blob/f88107903d57d28c9a60b44f6c67bf32eac374e0/src/canvas/CanvasManagerStatic.ts#L263)

***

### \_isInitialized

> `static` **\_isInitialized**: `boolean` = `false`

Defined in: [src/canvas/CanvasManagerStatic.ts:51](https://github.com/DRincs-Productions/pixi-vn/blob/f88107903d57d28c9a60b44f6c67bf32eac374e0/src/canvas/CanvasManagerStatic.ts#L51)

***

### \_tickersToCompleteOnStepEnd

> `readonly` `static` **\_tickersToCompleteOnStepEnd**: `object`

Defined in: [src/canvas/CanvasManagerStatic.ts:264](https://github.com/DRincs-Productions/pixi-vn/blob/f88107903d57d28c9a60b44f6c67bf32eac374e0/src/canvas/CanvasManagerStatic.ts#L264)

#### stepAlias

> **stepAlias**: `object`[]

#### tikersIds

> **tikersIds**: `object`[]

***

### canvasHeight

> `static` **canvasHeight**: `number` = `300`

Defined in: [src/canvas/CanvasManagerStatic.ts:50](https://github.com/DRincs-Productions/pixi-vn/blob/f88107903d57d28c9a60b44f6c67bf32eac374e0/src/canvas/CanvasManagerStatic.ts#L50)

***

### canvasWidth

> `static` **canvasWidth**: `number` = `300`

Defined in: [src/canvas/CanvasManagerStatic.ts:49](https://github.com/DRincs-Productions/pixi-vn/blob/f88107903d57d28c9a60b44f6c67bf32eac374e0/src/canvas/CanvasManagerStatic.ts#L49)

***

### htmlLayers

> `static` **htmlLayers**: `HTMLElement`[] = `[]`

Defined in: [src/canvas/CanvasManagerStatic.ts:48](https://github.com/DRincs-Productions/pixi-vn/blob/f88107903d57d28c9a60b44f6c67bf32eac374e0/src/canvas/CanvasManagerStatic.ts#L48)

This is the div that have same size of the canvas.
This is useful to put interface elements.
You can use React or other framework to put elements in this div.

## Accessors

### app

#### Get Signature

> **get** `static` **app**(): `Application`\<`Renderer`\>

Defined in: [src/canvas/CanvasManagerStatic.ts:27](https://github.com/DRincs-Productions/pixi-vn/blob/f88107903d57d28c9a60b44f6c67bf32eac374e0/src/canvas/CanvasManagerStatic.ts#L27)

The Pixi.js application instance.

##### Throws

when the canvas has not been initialized yet (i.e. before calling `Game.init()`).

##### Returns

`Application`\<`Renderer`\>

***

### childrenAliasesOrder

#### Get Signature

> **get** `static` **childrenAliasesOrder**(): `string`[]

Defined in: [src/canvas/CanvasManagerStatic.ts:220](https://github.com/DRincs-Productions/pixi-vn/blob/f88107903d57d28c9a60b44f6c67bf32eac374e0/src/canvas/CanvasManagerStatic.ts#L220)

The order of the elements in the canvas, is determined by the zIndex.

##### Returns

`string`[]

***

### currentTickersSequence

#### Get Signature

> **get** `static` **currentTickersSequence**(): `object`

Defined in: [src/canvas/CanvasManagerStatic.ts:254](https://github.com/DRincs-Productions/pixi-vn/blob/f88107903d57d28c9a60b44f6c67bf32eac374e0/src/canvas/CanvasManagerStatic.ts#L254)

##### Returns

`object`

***

### currentTickersWithoutCreatedBySteps

#### Get Signature

> **get** `static` **currentTickersWithoutCreatedBySteps**(): `object`

Defined in: [src/canvas/CanvasManagerStatic.ts:233](https://github.com/DRincs-Productions/pixi-vn/blob/f88107903d57d28c9a60b44f6c67bf32eac374e0/src/canvas/CanvasManagerStatic.ts#L233)

Edit Tickers Methods

##### Returns

`object`

***

### gameLayer

#### Get Signature

> **get** `static` **gameLayer**(): `Container`\<`ContainerChild`\>

Defined in: [src/canvas/CanvasManagerStatic.ts:34](https://github.com/DRincs-Productions/pixi-vn/blob/f88107903d57d28c9a60b44f6c67bf32eac374e0/src/canvas/CanvasManagerStatic.ts#L34)

##### Returns

`Container`\<`ContainerChild`\>

## Methods

### addHtmlLayer()

> `static` **addHtmlLayer**(`id`, `element`, `style?`): `HTMLDivElement`

Defined in: [src/canvas/CanvasManagerStatic.ts:137](https://github.com/DRincs-Productions/pixi-vn/blob/f88107903d57d28c9a60b44f6c67bf32eac374e0/src/canvas/CanvasManagerStatic.ts#L137)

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

Defined in: [src/canvas/CanvasManagerStatic.ts:275](https://github.com/DRincs-Productions/pixi-vn/blob/f88107903d57d28c9a60b44f6c67bf32eac374e0/src/canvas/CanvasManagerStatic.ts#L275)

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

Defined in: [src/canvas/CanvasManagerStatic.ts:268](https://github.com/DRincs-Productions/pixi-vn/blob/f88107903d57d28c9a60b44f6c67bf32eac374e0/src/canvas/CanvasManagerStatic.ts#L268)

#### Parameters

##### args

...`any`[]

#### Returns

`string`

***

### getHtmlLayer()

> `static` **getHtmlLayer**(`id`): `HTMLElement` \| `undefined`

Defined in: [src/canvas/CanvasManagerStatic.ts:162](https://github.com/DRincs-Productions/pixi-vn/blob/f88107903d57d28c9a60b44f6c67bf32eac374e0/src/canvas/CanvasManagerStatic.ts#L162)

#### Parameters

##### id

`string`

#### Returns

`HTMLElement` \| `undefined`

***

### init()

> `static` **init**(`element`, `options?`, `devtoolsOptions?`): `Promise`\<`void`\>

Defined in: [src/canvas/CanvasManagerStatic.ts:53](https://github.com/DRincs-Productions/pixi-vn/blob/f88107903d57d28c9a60b44f6c67bf32eac374e0/src/canvas/CanvasManagerStatic.ts#L53)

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

Defined in: [src/canvas/CanvasManagerStatic.ts:153](https://github.com/DRincs-Productions/pixi-vn/blob/f88107903d57d28c9a60b44f6c67bf32eac374e0/src/canvas/CanvasManagerStatic.ts#L153)

#### Parameters

##### id

`string`

#### Returns

`void`

***

### removeTickerTimeout()

> `static` **removeTickerTimeout**(`timeout`): `void`

Defined in: [src/canvas/CanvasManagerStatic.ts:296](https://github.com/DRincs-Productions/pixi-vn/blob/f88107903d57d28c9a60b44f6c67bf32eac374e0/src/canvas/CanvasManagerStatic.ts#L296)

#### Parameters

##### timeout

`string` \| `Timeout`

#### Returns

`void`

***

### removeTickerTimeoutInfo()

> `static` **removeTickerTimeoutInfo**(`timeout`): `void`

Defined in: [src/canvas/CanvasManagerStatic.ts:290](https://github.com/DRincs-Productions/pixi-vn/blob/f88107903d57d28c9a60b44f6c67bf32eac374e0/src/canvas/CanvasManagerStatic.ts#L290)

#### Parameters

##### timeout

`string` \| `Timeout`

#### Returns

`void`

***

### removeTickerTimeoutsByAlias()

> `static` **removeTickerTimeoutsByAlias**(`alias`, `checkCanBeDeletedBeforeEnd`): `void`

Defined in: [src/canvas/CanvasManagerStatic.ts:303](https://github.com/DRincs-Productions/pixi-vn/blob/f88107903d57d28c9a60b44f6c67bf32eac374e0/src/canvas/CanvasManagerStatic.ts#L303)

#### Parameters

##### alias

`string`

##### checkCanBeDeletedBeforeEnd

`boolean`

#### Returns

`void`
