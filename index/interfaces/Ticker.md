[**@drincs/pixi-vn**](../../README.md)

***

[@drincs/pixi-vn](../../README.md) / [index](../README.md) / Ticker

# Interface: Ticker\<TArgs\>

Defined in: [src/canvas/tickers/interfaces/Ticker.ts:5](https://github.com/DRincs-Productions/pixi-vn/blob/813ff9b73315ac4104347e96283da0282e312af8/src/canvas/tickers/interfaces/Ticker.ts#L5)

## Type Parameters

### TArgs

`TArgs` *extends* [`TickerArgs`](TickerArgs.md)

## Properties

### alias

> `readonly` **alias**: `string`

Defined in: [src/canvas/tickers/interfaces/Ticker.ts:21](https://github.com/DRincs-Productions/pixi-vn/blob/813ff9b73315ac4104347e96283da0282e312af8/src/canvas/tickers/interfaces/Ticker.ts#L21)

Get the alias of the ticker class. This variable is used in the system to get the ticker class by id, [RegisteredTickers.getInstance](../namespaces/RegisteredTickers/functions/getInstance.md)

***

### args

> **args**: `TArgs`

Defined in: [src/canvas/tickers/interfaces/Ticker.ts:9](https://github.com/DRincs-Productions/pixi-vn/blob/813ff9b73315ac4104347e96283da0282e312af8/src/canvas/tickers/interfaces/Ticker.ts#L9)

Arguments to pass to the ticker

***

### canvasElementAliases

> **canvasElementAliases**: `string`[]

Defined in: [src/canvas/tickers/interfaces/Ticker.ts:29](https://github.com/DRincs-Productions/pixi-vn/blob/813ff9b73315ac4104347e96283da0282e312af8/src/canvas/tickers/interfaces/Ticker.ts#L29)

The aliases of the canvas elements that are connected to this ticker

***

### complete

> **complete**: (`options?`) => `void` \| `Promise`\<`void`\>

Defined in: [src/canvas/tickers/interfaces/Ticker.ts:33](https://github.com/DRincs-Productions/pixi-vn/blob/813ff9b73315ac4104347e96283da0282e312af8/src/canvas/tickers/interfaces/Ticker.ts#L33)

Completes the animation and applies the final state.

#### Parameters

##### options?

###### ignoreTickerSteps?

`boolean`

#### Returns

`void` \| `Promise`\<`void`\>

***

### duration?

> `optional` **duration?**: `number`

Defined in: [src/canvas/tickers/interfaces/Ticker.ts:13](https://github.com/DRincs-Productions/pixi-vn/blob/813ff9b73315ac4104347e96283da0282e312af8/src/canvas/tickers/interfaces/Ticker.ts#L13)

Duration in seconds to run the ticker

***

### id

> `readonly` **id**: `string`

Defined in: [src/canvas/tickers/interfaces/Ticker.ts:25](https://github.com/DRincs-Productions/pixi-vn/blob/813ff9b73315ac4104347e96283da0282e312af8/src/canvas/tickers/interfaces/Ticker.ts#L25)

The id of the ticker. Must be unique for each ticker instance.

***

### pause

> **pause**: () => `void`

Defined in: [src/canvas/tickers/interfaces/Ticker.ts:45](https://github.com/DRincs-Productions/pixi-vn/blob/813ff9b73315ac4104347e96283da0282e312af8/src/canvas/tickers/interfaces/Ticker.ts#L45)

Pauses the animation.

#### Returns

`void`

***

### paused

> `readonly` **paused**: `boolean`

Defined in: [src/canvas/tickers/interfaces/Ticker.ts:54](https://github.com/DRincs-Productions/pixi-vn/blob/813ff9b73315ac4104347e96283da0282e312af8/src/canvas/tickers/interfaces/Ticker.ts#L54)

Checks if the ticker is paused.

#### Returns

true if the ticker is paused, false otherwise.

***

### play

> **play**: () => `void`

Defined in: [src/canvas/tickers/interfaces/Ticker.ts:49](https://github.com/DRincs-Productions/pixi-vn/blob/813ff9b73315ac4104347e96283da0282e312af8/src/canvas/tickers/interfaces/Ticker.ts#L49)

Plays the animation.

#### Returns

`void`

***

### priority?

> `optional` **priority?**: [`UPDATE_PRIORITY`](../../pixi-js/enumerations/UPDATE_PRIORITY.md)

Defined in: [src/canvas/tickers/interfaces/Ticker.ts:17](https://github.com/DRincs-Productions/pixi-vn/blob/813ff9b73315ac4104347e96283da0282e312af8/src/canvas/tickers/interfaces/Ticker.ts#L17)

Priority of the ticker

***

### start

> **start**: () => `void`

Defined in: [src/canvas/tickers/interfaces/Ticker.ts:41](https://github.com/DRincs-Productions/pixi-vn/blob/813ff9b73315ac4104347e96283da0282e312af8/src/canvas/tickers/interfaces/Ticker.ts#L41)

Starts the ticker. This will start the ticker and begin the animation.

#### Returns

`void`

***

### stop

> **stop**: () => `void`

Defined in: [src/canvas/tickers/interfaces/Ticker.ts:37](https://github.com/DRincs-Productions/pixi-vn/blob/813ff9b73315ac4104347e96283da0282e312af8/src/canvas/tickers/interfaces/Ticker.ts#L37)

Stops the animation at its current state, and prevents it from resuming when the animation is played again.

#### Returns

`void`
