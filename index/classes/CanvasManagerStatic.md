[**@drincs/pixi-vn**](../../README.md)

***

[@drincs/pixi-vn](../../README.md) / [index](../README.md) / CanvasManagerStatic

# Class: CanvasManagerStatic

Defined in: [src/canvas/CanvasManagerStatic.ts:19](https://github.com/DRincs-Productions/pixi-vn/blob/813ff9b73315ac4104347e96283da0282e312af8/src/canvas/CanvasManagerStatic.ts#L19)

This class is responsible for managing the canvas, the tickers, the events, and the window size and the children of the window.

## Properties

### \_currentTickers

> `readonly` `static` **\_currentTickers**: `Map`\<`string`, [`TickerInfo`](../interfaces/TickerInfo.md)\<`any`\>\>

Defined in: [src/canvas/CanvasManagerStatic.ts:248](https://github.com/DRincs-Productions/pixi-vn/blob/813ff9b73315ac4104347e96283da0282e312af8/src/canvas/CanvasManagerStatic.ts#L248)

***

### \_currentTickersSequence

> `readonly` `static` **\_currentTickersSequence**: `Map`\<`string`, `Map`\<`string`, [`TickersSequence`](../interfaces/TickersSequence.md)\>\>

Defined in: [src/canvas/CanvasManagerStatic.ts:249](https://github.com/DRincs-Productions/pixi-vn/blob/813ff9b73315ac4104347e96283da0282e312af8/src/canvas/CanvasManagerStatic.ts#L249)

***

### \_currentTickersTimeouts

> `readonly` `static` **\_currentTickersTimeouts**: `Map`\<`string`, [`TickerTimeoutHistory`](../interfaces/TickerTimeoutHistory.md)\>

Defined in: [src/canvas/CanvasManagerStatic.ts:259](https://github.com/DRincs-Productions/pixi-vn/blob/813ff9b73315ac4104347e96283da0282e312af8/src/canvas/CanvasManagerStatic.ts#L259)

***

### \_isInitialized

> `static` **\_isInitialized**: `boolean` = `false`

Defined in: [src/canvas/CanvasManagerStatic.ts:51](https://github.com/DRincs-Productions/pixi-vn/blob/813ff9b73315ac4104347e96283da0282e312af8/src/canvas/CanvasManagerStatic.ts#L51)

***

### \_tickersToCompleteOnStepEnd

> `readonly` `static` **\_tickersToCompleteOnStepEnd**: `object`

Defined in: [src/canvas/CanvasManagerStatic.ts:260](https://github.com/DRincs-Productions/pixi-vn/blob/813ff9b73315ac4104347e96283da0282e312af8/src/canvas/CanvasManagerStatic.ts#L260)

#### stepAlias

> **stepAlias**: `object`[]

#### tikersIds

> **tikersIds**: `object`[]

***

### canvasHeight

> `static` **canvasHeight**: `number` = `300`

Defined in: [src/canvas/CanvasManagerStatic.ts:50](https://github.com/DRincs-Productions/pixi-vn/blob/813ff9b73315ac4104347e96283da0282e312af8/src/canvas/CanvasManagerStatic.ts#L50)

***

### canvasWidth

> `static` **canvasWidth**: `number` = `300`

Defined in: [src/canvas/CanvasManagerStatic.ts:49](https://github.com/DRincs-Productions/pixi-vn/blob/813ff9b73315ac4104347e96283da0282e312af8/src/canvas/CanvasManagerStatic.ts#L49)

***

### htmlLayers

> `static` **htmlLayers**: `HTMLElement`[] = `[]`

Defined in: [src/canvas/CanvasManagerStatic.ts:48](https://github.com/DRincs-Productions/pixi-vn/blob/813ff9b73315ac4104347e96283da0282e312af8/src/canvas/CanvasManagerStatic.ts#L48)

This is the div that have same size of the canvas.
This is useful to put interface elements.
You can use React or other framework to put elements in this div.

## Accessors

### app

#### Get Signature

> **get** `static` **app**(): [`Application`](../../pixi-js/classes/Application.md)\<[`Renderer`](../../pixi-js/type-aliases/Renderer.md)\>

Defined in: [src/canvas/CanvasManagerStatic.ts:27](https://github.com/DRincs-Productions/pixi-vn/blob/813ff9b73315ac4104347e96283da0282e312af8/src/canvas/CanvasManagerStatic.ts#L27)

The Pixi.js application instance.

##### Throws

when the canvas has not been initialized yet (i.e. before calling `Game.init()`).

##### Returns

[`Application`](../../pixi-js/classes/Application.md)\<[`Renderer`](../../pixi-js/type-aliases/Renderer.md)\>

***

### childrenAliasesOrder

#### Get Signature

> **get** `static` **childrenAliasesOrder**(): `string`[]

Defined in: [src/canvas/CanvasManagerStatic.ts:216](https://github.com/DRincs-Productions/pixi-vn/blob/813ff9b73315ac4104347e96283da0282e312af8/src/canvas/CanvasManagerStatic.ts#L216)

The order of the elements in the canvas, is determined by the zIndex.

##### Returns

`string`[]

***

### currentTickersSequence

#### Get Signature

> **get** `static` **currentTickersSequence**(): `object`

Defined in: [src/canvas/CanvasManagerStatic.ts:250](https://github.com/DRincs-Productions/pixi-vn/blob/813ff9b73315ac4104347e96283da0282e312af8/src/canvas/CanvasManagerStatic.ts#L250)

##### Returns

`object`

***

### currentTickersWithoutCreatedBySteps

#### Get Signature

> **get** `static` **currentTickersWithoutCreatedBySteps**(): `object`

Defined in: [src/canvas/CanvasManagerStatic.ts:229](https://github.com/DRincs-Productions/pixi-vn/blob/813ff9b73315ac4104347e96283da0282e312af8/src/canvas/CanvasManagerStatic.ts#L229)

Edit Tickers Methods

##### Returns

`object`

***

### gameLayer

#### Get Signature

> **get** `static` **gameLayer**(): [`Container`](../../pixi-js/classes/Container.md)\<[`ContainerChild`](../../pixi-js/type-aliases/ContainerChild.md)\>

Defined in: [src/canvas/CanvasManagerStatic.ts:34](https://github.com/DRincs-Productions/pixi-vn/blob/813ff9b73315ac4104347e96283da0282e312af8/src/canvas/CanvasManagerStatic.ts#L34)

##### Returns

[`Container`](../../pixi-js/classes/Container.md)\<[`ContainerChild`](../../pixi-js/type-aliases/ContainerChild.md)\>

## Methods

### addHtmlLayer()

> `static` **addHtmlLayer**(`id`, `element`, `style?`): `HTMLDivElement`

Defined in: [src/canvas/CanvasManagerStatic.ts:133](https://github.com/DRincs-Productions/pixi-vn/blob/813ff9b73315ac4104347e96283da0282e312af8/src/canvas/CanvasManagerStatic.ts#L133)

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

Defined in: [src/canvas/CanvasManagerStatic.ts:271](https://github.com/DRincs-Productions/pixi-vn/blob/813ff9b73315ac4104347e96283da0282e312af8/src/canvas/CanvasManagerStatic.ts#L271)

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

Defined in: [src/canvas/CanvasManagerStatic.ts:264](https://github.com/DRincs-Productions/pixi-vn/blob/813ff9b73315ac4104347e96283da0282e312af8/src/canvas/CanvasManagerStatic.ts#L264)

#### Parameters

##### args

...`any`[]

#### Returns

`string`

***

### getHtmlLayer()

> `static` **getHtmlLayer**(`id`): `HTMLElement` \| `undefined`

Defined in: [src/canvas/CanvasManagerStatic.ts:158](https://github.com/DRincs-Productions/pixi-vn/blob/813ff9b73315ac4104347e96283da0282e312af8/src/canvas/CanvasManagerStatic.ts#L158)

#### Parameters

##### id

`string`

#### Returns

`HTMLElement` \| `undefined`

***

### init()

> `static` **init**(`element`, `options?`, `devtoolsOptions?`): `Promise`\<`void`\>

Defined in: [src/canvas/CanvasManagerStatic.ts:53](https://github.com/DRincs-Productions/pixi-vn/blob/813ff9b73315ac4104347e96283da0282e312af8/src/canvas/CanvasManagerStatic.ts#L53)

#### Parameters

##### element

`HTMLElement`

##### options?

`Partial`\<[`ApplicationOptions`](../../pixi-js/interfaces/ApplicationOptions.md)\> & `object`

##### devtoolsOptions?

`Devtools`

#### Returns

`Promise`\<`void`\>

***

### removeHtmlLayer()

> `static` **removeHtmlLayer**(`id`): `void`

Defined in: [src/canvas/CanvasManagerStatic.ts:149](https://github.com/DRincs-Productions/pixi-vn/blob/813ff9b73315ac4104347e96283da0282e312af8/src/canvas/CanvasManagerStatic.ts#L149)

#### Parameters

##### id

`string`

#### Returns

`void`

***

### removeTickerTimeout()

> `static` **removeTickerTimeout**(`timeout`): `void`

Defined in: [src/canvas/CanvasManagerStatic.ts:292](https://github.com/DRincs-Productions/pixi-vn/blob/813ff9b73315ac4104347e96283da0282e312af8/src/canvas/CanvasManagerStatic.ts#L292)

#### Parameters

##### timeout

`string` \| `Timeout`

#### Returns

`void`

***

### removeTickerTimeoutInfo()

> `static` **removeTickerTimeoutInfo**(`timeout`): `void`

Defined in: [src/canvas/CanvasManagerStatic.ts:286](https://github.com/DRincs-Productions/pixi-vn/blob/813ff9b73315ac4104347e96283da0282e312af8/src/canvas/CanvasManagerStatic.ts#L286)

#### Parameters

##### timeout

`string` \| `Timeout`

#### Returns

`void`

***

### removeTickerTimeoutsByAlias()

> `static` **removeTickerTimeoutsByAlias**(`alias`, `checkCanBeDeletedBeforeEnd`): `void`

Defined in: [src/canvas/CanvasManagerStatic.ts:299](https://github.com/DRincs-Productions/pixi-vn/blob/813ff9b73315ac4104347e96283da0282e312af8/src/canvas/CanvasManagerStatic.ts#L299)

#### Parameters

##### alias

`string`

##### checkCanBeDeletedBeforeEnd

`boolean`

#### Returns

`void`
