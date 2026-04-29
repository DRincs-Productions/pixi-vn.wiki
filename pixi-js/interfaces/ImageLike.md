[**@drincs/pixi-vn**](../../README.md)

***

[@drincs/pixi-vn](../../README.md) / [pixi-js](../README.md) / ImageLike

# Interface: ImageLike

Defined in: node\_modules/pixi.js/lib/environment/ImageLike.d.ts:6

Interface for HTMLImageElement.

## Advanced

## Extends

- `EventTarget`

## Properties

### complete

> `readonly` **complete**: `boolean`

Defined in: node\_modules/pixi.js/lib/environment/ImageLike.d.ts:8

Whether or not the image has completely loaded.

***

### crossOrigin

> **crossOrigin**: `string` \| `null`

Defined in: node\_modules/pixi.js/lib/environment/ImageLike.d.ts:10

The Cross-Origin Resource Sharing (CORS) setting to use when retrieving the image.

***

### currentSrc

> `readonly` **currentSrc**: `string`

Defined in: node\_modules/pixi.js/lib/environment/ImageLike.d.ts:12

The URL of the image which is currently presented in the <img> element it represents.

***

### height

> **height**: `number`

Defined in: node\_modules/pixi.js/lib/environment/ImageLike.d.ts:16

The height.

***

### onerror

> **onerror**: ((`this`, `ev`) => `any`) \| `null`

Defined in: node\_modules/pixi.js/lib/environment/ImageLike.d.ts:24

***

### onload

> **onload**: ((`this`, `ev`) => `any`) \| `null`

Defined in: node\_modules/pixi.js/lib/environment/ImageLike.d.ts:23

***

### src

> **src**: `string`

Defined in: node\_modules/pixi.js/lib/environment/ImageLike.d.ts:18

The address or URL of the a media resource that is to be considered.

***

### width

> **width**: `number`

Defined in: node\_modules/pixi.js/lib/environment/ImageLike.d.ts:14

The width.

## Methods

### addEventListener()

> **addEventListener**(`type`, `callback`, `options?`): `void`

Defined in: node\_modules/typescript/lib/lib.dom.d.ts:11569

The **`addEventListener()`** method of the EventTarget interface sets up a function that will be called whenever the specified event is delivered to the target.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/EventTarget/addEventListener)

#### Parameters

##### type

`string`

##### callback

`EventListenerOrEventListenerObject` \| `null`

##### options?

`boolean` \| `AddEventListenerOptions`

#### Returns

`void`

#### Inherited from

`EventTarget.addEventListener`

***

### decode()

> **decode**(): `Promise`\<`void`\>

Defined in: node\_modules/pixi.js/lib/environment/ImageLike.d.ts:20

Returns a Promise that resolves once the image is decoded.

#### Returns

`Promise`\<`void`\>

***

### dispatchEvent()

> **dispatchEvent**(`event`): `boolean`

Defined in: node\_modules/typescript/lib/lib.dom.d.ts:11575

The **`dispatchEvent()`** method of the EventTarget sends an Event to the object, (synchronously) invoking the affected event listeners in the appropriate order.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/EventTarget/dispatchEvent)

#### Parameters

##### event

`Event`

#### Returns

`boolean`

#### Inherited from

`EventTarget.dispatchEvent`

***

### remove()

> **remove**(): `void`

Defined in: node\_modules/pixi.js/lib/environment/ImageLike.d.ts:22

Removes the image from the DOM and cleans up resources.

#### Returns

`void`

***

### removeEventListener()

> **removeEventListener**(`type`, `callback`, `options?`): `void`

Defined in: node\_modules/typescript/lib/lib.dom.d.ts:11581

The **`removeEventListener()`** method of the EventTarget interface removes an event listener previously registered with EventTarget.addEventListener() from the target.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/EventTarget/removeEventListener)

#### Parameters

##### type

`string`

##### callback

`EventListenerOrEventListenerObject` \| `null`

##### options?

`boolean` \| `EventListenerOptions`

#### Returns

`void`

#### Inherited from

`EventTarget.removeEventListener`
