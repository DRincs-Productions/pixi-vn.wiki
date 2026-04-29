[**@drincs/pixi-vn**](../../README.md)

***

[@drincs/pixi-vn](../../README.md) / [index](../README.md) / TickerBase

# Abstract Class: TickerBase\<TArgs\>

Defined in: [src/canvas/tickers/classes/TickerBase.ts:44](https://github.com/DRincs-Productions/pixi-vn/blob/813ff9b73315ac4104347e96283da0282e312af8/src/canvas/tickers/classes/TickerBase.ts#L44)

A class is used to create a ticker element to add into a Pixi Application.
You can use [()](../interfaces/CanvasManagerInterface.md#addticker) to add this element into the application.
This class should be extended and the fn method should be overridden.
You must use the [tickerDecorator](../functions/tickerDecorator.md) to register the ticker in the game.
In Ren'Py is a transform.

## Example

```typescript
\@tickerDecorator() // this is equivalent to tickerDecorator("RotateTicker")
export class RotateTicker extends TickerBase<{ speed?: number }> {
    override fn(
        t: TickerValue, // the ticker that is calling this method
        args: { // the arguments that you passed when you added the ticker
            speed?: number,
        },
        aliases: string[], // the aliases of the canvas elements that are connected to this ticker
        tickerId: string, // the id of the ticker. You can use this to get the ticker from the canvas.currentTickers
    ): void {
        let speed = args.speed === undefined ? 0.1 : args.speed
        aliases.forEach((alias) => {
                let element = canvas.find(alias)
                if (element && element instanceof Container) {
                    if (clockwise)
                        element.rotation += speed * t.deltaTime
                    else
                        element.rotation -= speed * t.deltaTime
                }
            })
    }
}
```

## Type Parameters

### TArgs

`TArgs` *extends* [`TickerArgs`](../interfaces/TickerArgs.md)

The type of the arguments that you want to pass to the ticker.

## Implements

- [`Ticker`](../interfaces/Ticker.md)\<`TArgs`\>

## Constructors

### Constructor

> **new TickerBase**\<`TArgs`\>(`args`, `options?`): `TickerBase`\<`TArgs`\>

Defined in: [src/canvas/tickers/classes/TickerBase.ts:49](https://github.com/DRincs-Productions/pixi-vn/blob/813ff9b73315ac4104347e96283da0282e312af8/src/canvas/tickers/classes/TickerBase.ts#L49)

#### Parameters

##### args

`TArgs`

The arguments that you want to pass to the ticker.

##### options?

The options of the ticker.

###### canvasElementAliases?

`string`[]

The aliases of the canvas elements that are connected to this ticker. This is used by the system to know which canvas elements are connected to this ticker, and to pass them to the fn method.

**Default**

```ts
[]
```

###### duration?

`number`

The duration of the ticker in seconds. If is undefined, the step will end only when the animation is finished (if the animation doesn't have a goal to reach then it won't finish).

**Default**

```ts
undefined
```

###### id?

`string`

The id of the ticker. This param is used by the system when will ber restoring the tickers from a save. If not provided, a random id will be generated.

**Default**

```ts
undefined
```

###### priority?

[`UPDATE_PRIORITY`](../../pixi-js/enumerations/UPDATE_PRIORITY.md)

The priority of the ticker.

**Default**

```ts
UPDATE_PRIORITY.NORMAL
```

#### Returns

`TickerBase`\<`TArgs`\>

## Properties

### alias

> `readonly` **alias**: `string`

Defined in: [src/canvas/tickers/classes/TickerBase.ts:83](https://github.com/DRincs-Productions/pixi-vn/blob/813ff9b73315ac4104347e96283da0282e312af8/src/canvas/tickers/classes/TickerBase.ts#L83)

Get the alias of the ticker class. This variable is used in the system to get the ticker class by id, [RegisteredTickers.getInstance](../namespaces/RegisteredTickers/functions/getInstance.md)

#### Implementation of

[`Ticker`](../interfaces/Ticker.md).[`alias`](../interfaces/Ticker.md#alias)

***

### args

> **args**: `TArgs`

Defined in: [src/canvas/tickers/classes/TickerBase.ts:85](https://github.com/DRincs-Productions/pixi-vn/blob/813ff9b73315ac4104347e96283da0282e312af8/src/canvas/tickers/classes/TickerBase.ts#L85)

Arguments to pass to the ticker

#### Implementation of

[`Ticker`](../interfaces/Ticker.md).[`args`](../interfaces/Ticker.md#args)

***

### canvasElementAliases

> **canvasElementAliases**: `string`[] = `[]`

Defined in: [src/canvas/tickers/classes/TickerBase.ts:89](https://github.com/DRincs-Productions/pixi-vn/blob/813ff9b73315ac4104347e96283da0282e312af8/src/canvas/tickers/classes/TickerBase.ts#L89)

The aliases of the canvas elements that are connected to this ticker

#### Implementation of

[`Ticker`](../interfaces/Ticker.md).[`canvasElementAliases`](../interfaces/Ticker.md#canvaselementaliases)

***

### duration?

> `optional` **duration?**: `number`

Defined in: [src/canvas/tickers/classes/TickerBase.ts:86](https://github.com/DRincs-Productions/pixi-vn/blob/813ff9b73315ac4104347e96283da0282e312af8/src/canvas/tickers/classes/TickerBase.ts#L86)

Duration in seconds to run the ticker

#### Implementation of

[`Ticker`](../interfaces/Ticker.md).[`duration`](../interfaces/Ticker.md#duration)

***

### fnValue?

> `protected` `optional` **fnValue?**: () => `void`

Defined in: [src/canvas/tickers/classes/TickerBase.ts:115](https://github.com/DRincs-Productions/pixi-vn/blob/813ff9b73315ac4104347e96283da0282e312af8/src/canvas/tickers/classes/TickerBase.ts#L115)

#### Returns

`void`

***

### id

> `readonly` **id**: `string`

Defined in: [src/canvas/tickers/classes/TickerBase.ts:84](https://github.com/DRincs-Productions/pixi-vn/blob/813ff9b73315ac4104347e96283da0282e312af8/src/canvas/tickers/classes/TickerBase.ts#L84)

The id of the ticker. Must be unique for each ticker instance.

#### Implementation of

[`Ticker`](../interfaces/Ticker.md).[`id`](../interfaces/Ticker.md#id)

***

### priority?

> `optional` **priority?**: [`UPDATE_PRIORITY`](../../pixi-js/enumerations/UPDATE_PRIORITY.md)

Defined in: [src/canvas/tickers/classes/TickerBase.ts:87](https://github.com/DRincs-Productions/pixi-vn/blob/813ff9b73315ac4104347e96283da0282e312af8/src/canvas/tickers/classes/TickerBase.ts#L87)

Priority of the ticker

#### Implementation of

[`Ticker`](../interfaces/Ticker.md).[`priority`](../interfaces/Ticker.md#priority)

***

### ticker

> `protected` **ticker**: [`Ticker`](../../pixi-js/classes/Ticker.md)

Defined in: [src/canvas/tickers/classes/TickerBase.ts:88](https://github.com/DRincs-Productions/pixi-vn/blob/813ff9b73315ac4104347e96283da0282e312af8/src/canvas/tickers/classes/TickerBase.ts#L88)

## Accessors

### paused

#### Get Signature

> **get** **paused**(): `boolean`

Defined in: [src/canvas/tickers/classes/TickerBase.ts:140](https://github.com/DRincs-Productions/pixi-vn/blob/813ff9b73315ac4104347e96283da0282e312af8/src/canvas/tickers/classes/TickerBase.ts#L140)

Checks if the ticker is paused.

##### Returns

`boolean`

true if the ticker is paused, false otherwise.

Checks if the ticker is paused.

#### Implementation of

[`Ticker`](../interfaces/Ticker.md).[`paused`](../interfaces/Ticker.md#paused)

## Methods

### complete()

> **complete**(`_options?`): `void`

Defined in: [src/canvas/tickers/classes/TickerBase.ts:116](https://github.com/DRincs-Productions/pixi-vn/blob/813ff9b73315ac4104347e96283da0282e312af8/src/canvas/tickers/classes/TickerBase.ts#L116)

Completes the animation and applies the final state.

#### Parameters

##### \_options?

###### ignoreTickerSteps?

`boolean`

#### Returns

`void`

#### Implementation of

[`Ticker`](../interfaces/Ticker.md).[`complete`](../interfaces/Ticker.md#complete)

***

### fn()

> `abstract` **fn**(`_ticker`, `_args`, `_alias`, `_tickerId`): `void`

Defined in: [src/canvas/tickers/classes/TickerBase.ts:109](https://github.com/DRincs-Productions/pixi-vn/blob/813ff9b73315ac4104347e96283da0282e312af8/src/canvas/tickers/classes/TickerBase.ts#L109)

The method that will be called every frame.
This method should be overridden and you can use [()](../interfaces/CanvasManagerInterface.md#add) to get the canvas element of the canvas, and edit them.

#### Parameters

##### \_ticker

[`Ticker`](../../pixi-js/classes/Ticker.md)

The ticker that is calling this method

##### \_args

`TArgs`

The arguments that you passed when you added the ticker

##### \_alias

`string` \| `string`[]

The alias of the canvas elements that are connected to this ticker

##### \_tickerId

`string`

The id of the ticker. You can use this to get the ticker from the [canvas.currentTickers](../interfaces/CanvasManagerInterface.md#currenttickers)

#### Returns

`void`

***

### pause()

> **pause**(): `void`

Defined in: [src/canvas/tickers/classes/TickerBase.ts:134](https://github.com/DRincs-Productions/pixi-vn/blob/813ff9b73315ac4104347e96283da0282e312af8/src/canvas/tickers/classes/TickerBase.ts#L134)

Pauses the animation.

#### Returns

`void`

#### Implementation of

[`Ticker`](../interfaces/Ticker.md).[`pause`](../interfaces/Ticker.md#pause)

***

### play()

> **play**(): `void`

Defined in: [src/canvas/tickers/classes/TickerBase.ts:137](https://github.com/DRincs-Productions/pixi-vn/blob/813ff9b73315ac4104347e96283da0282e312af8/src/canvas/tickers/classes/TickerBase.ts#L137)

Plays the animation.

#### Returns

`void`

#### Implementation of

[`Ticker`](../interfaces/Ticker.md).[`play`](../interfaces/Ticker.md#play)

***

### start()

> **start**(): `void`

Defined in: [src/canvas/tickers/classes/TickerBase.ts:127](https://github.com/DRincs-Productions/pixi-vn/blob/813ff9b73315ac4104347e96283da0282e312af8/src/canvas/tickers/classes/TickerBase.ts#L127)

Starts the ticker. This will start the ticker and begin the animation.

#### Returns

`void`

#### Implementation of

[`Ticker`](../interfaces/Ticker.md).[`start`](../interfaces/Ticker.md#start)

***

### stop()

> **stop**(): `void`

Defined in: [src/canvas/tickers/classes/TickerBase.ts:119](https://github.com/DRincs-Productions/pixi-vn/blob/813ff9b73315ac4104347e96283da0282e312af8/src/canvas/tickers/classes/TickerBase.ts#L119)

Stops the animation at its current state, and prevents it from resuming when the animation is played again.

#### Returns

`void`

#### Implementation of

[`Ticker`](../interfaces/Ticker.md).[`stop`](../interfaces/Ticker.md#stop)
