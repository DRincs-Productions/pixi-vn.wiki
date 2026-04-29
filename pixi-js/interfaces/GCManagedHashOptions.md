[**@drincs/pixi-vn**](../../README.md)

***

[@drincs/pixi-vn](../../README.md) / [pixi-js](../README.md) / GCManagedHashOptions

# Interface: GCManagedHashOptions\<T\>

Defined in: node\_modules/pixi.js/lib/utils/data/GCManagedHash.d.ts:8

**`Internal`**

Options for the [GCManagedHash](../classes/GCManagedHash.md).

## Type Parameters

### T

`T` *extends* [`GCable`](GCable.md) & `object` & `Pick`\<[`EventEmitter`](../classes/EventEmitter.md), `"once"` \| `"off"`\>

## Properties

### name

> **name**: `string`

Defined in: node\_modules/pixi.js/lib/utils/data/GCManagedHash.d.ts:15

***

### onUnload?

> `optional` **onUnload?**: (`item`, ...`args`) => `void`

Defined in: node\_modules/pixi.js/lib/utils/data/GCManagedHash.d.ts:13

#### Parameters

##### item

`T`

##### args

...`any`[]

#### Returns

`void`

***

### priority?

> `optional` **priority?**: `number`

Defined in: node\_modules/pixi.js/lib/utils/data/GCManagedHash.d.ts:14

***

### renderer

> **renderer**: [`Renderer`](../type-aliases/Renderer.md)

Defined in: node\_modules/pixi.js/lib/utils/data/GCManagedHash.d.ts:11

***

### type

> **type**: `"renderable"` \| `"resource"`

Defined in: node\_modules/pixi.js/lib/utils/data/GCManagedHash.d.ts:12
