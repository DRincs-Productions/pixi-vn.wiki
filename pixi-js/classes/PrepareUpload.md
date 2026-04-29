[**@drincs/pixi-vn**](../../README.md)

***

[@drincs/pixi-vn](../../README.md) / [pixi-js](../README.md) / PrepareUpload

# Abstract Class: PrepareUpload

Defined in: node\_modules/pixi.js/lib/prepare/PrepareUpload.d.ts:14

## Advanced

Part of the prepare system. Responsible for uploading all the items to the GPU.
This class extends the resolver functionality and uploads the given queue items.

## Extends

- [`PrepareQueue`](PrepareQueue.md)

## Extended by

- [`PrepareSystem`](PrepareSystem.md)

## Constructors

### Constructor

> **new PrepareUpload**(`renderer`): `PrepareUpload`

Defined in: node\_modules/pixi.js/lib/prepare/PrepareBase.d.ts:40

#### Parameters

##### renderer

[`Renderer`](../type-aliases/Renderer.md)

A reference to the current renderer

#### Returns

`PrepareUpload`

#### Inherited from

[`PrepareQueue`](PrepareQueue.md).[`constructor`](PrepareQueue.md#constructor)

## Properties

### queue

> `protected` **queue**: [`PrepareQueueItem`](../type-aliases/PrepareQueueItem.md)[]

Defined in: node\_modules/pixi.js/lib/prepare/PrepareBase.d.ts:31

The queue to process over a async timer

#### Inherited from

[`PrepareQueue`](PrepareQueue.md).[`queue`](PrepareQueue.md#queue)

***

### renderer

> `protected` **renderer**: [`Renderer`](../type-aliases/Renderer.md)

Defined in: node\_modules/pixi.js/lib/prepare/PrepareBase.d.ts:29

Reference to the renderer

#### Inherited from

[`PrepareQueue`](PrepareQueue.md).[`renderer`](PrepareQueue.md#renderer)

***

### resolves

> `protected` **resolves**: (`value`) => `void`[]

Defined in: node\_modules/pixi.js/lib/prepare/PrepareBase.d.ts:33

Collection of callbacks to call when the uploads are finished

#### Parameters

##### value

`void` \| `PromiseLike`\<`void`\>

#### Returns

`void`

#### Inherited from

[`PrepareQueue`](PrepareQueue.md).[`resolves`](PrepareQueue.md#resolves)

***

### timeout?

> `protected` `optional` **timeout?**: `number`

Defined in: node\_modules/pixi.js/lib/prepare/PrepareBase.d.ts:35

Timeout id for next processing call

#### Inherited from

[`PrepareQueue`](PrepareQueue.md).[`timeout`](PrepareQueue.md#timeout)

***

### uploadsPerFrame

> `static` **uploadsPerFrame**: `number`

Defined in: node\_modules/pixi.js/lib/prepare/PrepareBase.d.ts:27

The number of uploads to process per frame

#### Inherited from

[`PrepareQueue`](PrepareQueue.md).[`uploadsPerFrame`](PrepareQueue.md#uploadsperframe)

## Methods

### add()

> **add**(`resource`): `this`

Defined in: node\_modules/pixi.js/lib/prepare/PrepareBase.d.ts:53

Add a textures or graphics resource to the queue

#### Parameters

##### resource

[`PrepareSourceItem`](../type-aliases/PrepareSourceItem.md) \| [`PrepareSourceItem`](../type-aliases/PrepareSourceItem.md)[]

#### Returns

`this`

#### Inherited from

[`PrepareQueue`](PrepareQueue.md).[`add`](PrepareQueue.md#add)

***

### dedupeQueue()

> **dedupeQueue**(): `void`

Defined in: node\_modules/pixi.js/lib/prepare/PrepareBase.d.ts:65

eliminate duplicates before processing

#### Returns

`void`

#### Inherited from

[`PrepareQueue`](PrepareQueue.md).[`dedupeQueue`](PrepareQueue.md#dedupequeue)

***

### destroy()

> **destroy**(): `void`

Defined in: node\_modules/pixi.js/lib/prepare/PrepareBase.d.ts:66

#### Returns

`void`

#### Inherited from

[`PrepareQueue`](PrepareQueue.md).[`destroy`](PrepareQueue.md#destroy)

***

### getQueue()

> **getQueue**(): [`PrepareQueueItem`](../type-aliases/PrepareQueueItem.md)[]

Defined in: node\_modules/pixi.js/lib/prepare/PrepareBase.d.ts:48

Return a copy of the queue

#### Returns

[`PrepareQueueItem`](../type-aliases/PrepareQueueItem.md)[]

The queue

#### Inherited from

[`PrepareQueue`](PrepareQueue.md).[`getQueue`](PrepareQueue.md#getqueue)

***

### resolveContainerQueueItem()

> `protected` **resolveContainerQueueItem**(`container`, `queue`): `void`

Defined in: node\_modules/pixi.js/lib/prepare/PrepareQueue.d.ts:23

Resolve the given container and return an item for the queue

#### Parameters

##### container

[`Container`](Container.md)

##### queue

[`PrepareQueueItem`](../type-aliases/PrepareQueueItem.md)[]

#### Returns

`void`

#### Inherited from

[`PrepareQueue`](PrepareQueue.md).[`resolveContainerQueueItem`](PrepareQueue.md#resolvecontainerqueueitem)

***

### resolveGraphicsContextQueueItem()

> `protected` **resolveGraphicsContextQueueItem**(`graphicsContext`): [`PrepareQueueItem`](../type-aliases/PrepareQueueItem.md) \| `null`

Defined in: node\_modules/pixi.js/lib/prepare/PrepareQueue.d.ts:28

Resolve the given graphics context and return an item for the queue

#### Parameters

##### graphicsContext

[`GraphicsContext`](GraphicsContext.md)

#### Returns

[`PrepareQueueItem`](../type-aliases/PrepareQueueItem.md) \| `null`

#### Inherited from

[`PrepareQueue`](PrepareQueue.md).[`resolveGraphicsContextQueueItem`](PrepareQueue.md#resolvegraphicscontextqueueitem)

***

### resolveQueueItem()

> `protected` **resolveQueueItem**(`source`, `queue`): `void`

Defined in: node\_modules/pixi.js/lib/prepare/PrepareQueue.d.ts:17

Resolve the given resource type and return an item for the queue

#### Parameters

##### source

[`PrepareSourceItem`](../type-aliases/PrepareSourceItem.md)

##### queue

[`PrepareQueueItem`](../type-aliases/PrepareQueueItem.md)[]

#### Returns

`void`

#### Inherited from

[`PrepareQueue`](PrepareQueue.md).[`resolveQueueItem`](PrepareQueue.md#resolvequeueitem)

***

### upload()

> **upload**(`resource?`): `Promise`\<`void`\>

Defined in: node\_modules/pixi.js/lib/prepare/PrepareBase.d.ts:63

Upload all the textures and graphics to the GPU (optionally add more resources to the queue first)

#### Parameters

##### resource?

[`PrepareSourceItem`](../type-aliases/PrepareSourceItem.md) \| [`PrepareSourceItem`](../type-aliases/PrepareSourceItem.md)[]

#### Returns

`Promise`\<`void`\>

#### Inherited from

[`PrepareQueue`](PrepareQueue.md).[`upload`](PrepareQueue.md#upload)

***

### uploadBitmapText()

> `protected` **uploadBitmapText**(`_text`): `void`

Defined in: node\_modules/pixi.js/lib/prepare/PrepareUpload.d.ts:22

#### Parameters

##### \_text

[`BitmapText`](BitmapText.md)

#### Returns

`void`

***

### uploadGraphicsContext()

> `protected` **uploadGraphicsContext**(`graphicsContext`): `void`

Defined in: node\_modules/pixi.js/lib/prepare/PrepareUpload.d.ts:28

Resolve the given graphics context and return an item for the queue

#### Parameters

##### graphicsContext

[`GraphicsContext`](GraphicsContext.md)

#### Returns

`void`

***

### uploadHTMLText()

> `protected` **uploadHTMLText**(`_text`): `void`

Defined in: node\_modules/pixi.js/lib/prepare/PrepareUpload.d.ts:23

#### Parameters

##### \_text

[`HTMLText`](HTMLText.md)

#### Returns

`void`

***

### uploadQueueItem()

> `protected` **uploadQueueItem**(`item`): `void`

Defined in: node\_modules/pixi.js/lib/prepare/PrepareUpload.d.ts:19

Upload the given queue item

#### Parameters

##### item

[`PrepareQueueItem`](../type-aliases/PrepareQueueItem.md)

#### Returns

`void`

#### Overrides

[`PrepareQueue`](PrepareQueue.md).[`uploadQueueItem`](PrepareQueue.md#uploadqueueitem)

***

### uploadText()

> `protected` **uploadText**(`_text`): `void`

Defined in: node\_modules/pixi.js/lib/prepare/PrepareUpload.d.ts:21

#### Parameters

##### \_text

[`Text`](Text.md)

#### Returns

`void`

***

### uploadTextureSource()

> `protected` **uploadTextureSource**(`textureSource`): `void`

Defined in: node\_modules/pixi.js/lib/prepare/PrepareUpload.d.ts:20

#### Parameters

##### textureSource

[`TextureSource`](TextureSource.md)

#### Returns

`void`
