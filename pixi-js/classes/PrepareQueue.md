[**@drincs/pixi-vn**](../../README.md)

***

[@drincs/pixi-vn](../../README.md) / [pixi-js](../README.md) / PrepareQueue

# Abstract Class: PrepareQueue

Defined in: node\_modules/pixi.js/lib/prepare/PrepareQueue.d.ts:11

Part of the prepare system. Responsible for uploading all the items to the GPU.
This class extends the base functionality and resolves given resource items ready for the queue.

## Advanced

## Extends

- [`PrepareBase`](PrepareBase.md)

## Extended by

- [`PrepareUpload`](PrepareUpload.md)

## Constructors

### Constructor

> **new PrepareQueue**(`renderer`): `PrepareQueue`

Defined in: node\_modules/pixi.js/lib/prepare/PrepareBase.d.ts:40

#### Parameters

##### renderer

[`Renderer`](../type-aliases/Renderer.md)

A reference to the current renderer

#### Returns

`PrepareQueue`

#### Inherited from

[`PrepareBase`](PrepareBase.md).[`constructor`](PrepareBase.md#constructor)

## Properties

### queue

> `protected` **queue**: [`PrepareQueueItem`](../type-aliases/PrepareQueueItem.md)[]

Defined in: node\_modules/pixi.js/lib/prepare/PrepareBase.d.ts:31

The queue to process over a async timer

#### Inherited from

[`PrepareBase`](PrepareBase.md).[`queue`](PrepareBase.md#queue)

***

### renderer

> `protected` **renderer**: [`Renderer`](../type-aliases/Renderer.md)

Defined in: node\_modules/pixi.js/lib/prepare/PrepareBase.d.ts:29

Reference to the renderer

#### Inherited from

[`PrepareBase`](PrepareBase.md).[`renderer`](PrepareBase.md#renderer)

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

[`PrepareBase`](PrepareBase.md).[`resolves`](PrepareBase.md#resolves)

***

### timeout?

> `protected` `optional` **timeout?**: `number`

Defined in: node\_modules/pixi.js/lib/prepare/PrepareBase.d.ts:35

Timeout id for next processing call

#### Inherited from

[`PrepareBase`](PrepareBase.md).[`timeout`](PrepareBase.md#timeout)

***

### uploadsPerFrame

> `static` **uploadsPerFrame**: `number`

Defined in: node\_modules/pixi.js/lib/prepare/PrepareBase.d.ts:27

The number of uploads to process per frame

#### Inherited from

[`PrepareBase`](PrepareBase.md).[`uploadsPerFrame`](PrepareBase.md#uploadsperframe)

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

[`PrepareBase`](PrepareBase.md).[`add`](PrepareBase.md#add)

***

### dedupeQueue()

> **dedupeQueue**(): `void`

Defined in: node\_modules/pixi.js/lib/prepare/PrepareBase.d.ts:65

eliminate duplicates before processing

#### Returns

`void`

#### Inherited from

[`PrepareBase`](PrepareBase.md).[`dedupeQueue`](PrepareBase.md#dedupequeue)

***

### destroy()

> **destroy**(): `void`

Defined in: node\_modules/pixi.js/lib/prepare/PrepareBase.d.ts:66

#### Returns

`void`

#### Inherited from

[`PrepareBase`](PrepareBase.md).[`destroy`](PrepareBase.md#destroy)

***

### getQueue()

> **getQueue**(): [`PrepareQueueItem`](../type-aliases/PrepareQueueItem.md)[]

Defined in: node\_modules/pixi.js/lib/prepare/PrepareBase.d.ts:48

Return a copy of the queue

#### Returns

[`PrepareQueueItem`](../type-aliases/PrepareQueueItem.md)[]

The queue

#### Inherited from

[`PrepareBase`](PrepareBase.md).[`getQueue`](PrepareBase.md#getqueue)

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

#### Overrides

[`PrepareBase`](PrepareBase.md).[`resolveQueueItem`](PrepareBase.md#resolvequeueitem)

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

[`PrepareBase`](PrepareBase.md).[`upload`](PrepareBase.md#upload)

***

### uploadQueueItem()

> `abstract` `protected` **uploadQueueItem**(`item`): `void`

Defined in: node\_modules/pixi.js/lib/prepare/PrepareBase.d.ts:43

#### Parameters

##### item

[`PrepareQueueItem`](../type-aliases/PrepareQueueItem.md)

#### Returns

`void`

#### Inherited from

[`PrepareBase`](PrepareBase.md).[`uploadQueueItem`](PrepareBase.md#uploadqueueitem)
