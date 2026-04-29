[**@drincs/pixi-vn**](../../README.md)

***

[@drincs/pixi-vn](../../README.md) / [pixi-js](../README.md) / PrepareSystem

# Class: PrepareSystem

Defined in: node\_modules/pixi.js/lib/prepare/PrepareSystem.d.ts:36

The prepare system provides renderer-specific plugins for pre-rendering DisplayObjects. This is useful for
asynchronously preparing and uploading to the GPU assets, textures, graphics waiting to be displayed.

Do not instantiate this plugin directly. It is available from the `renderer.prepare` property.

## Example

```ts
import 'pixi.js/prepare';
import { Application, Graphics } from 'pixi.js';

// Create a new application (prepare will be auto-added to renderer)
const app = new Application();
await app.init();
document.body.appendChild(app.view);

// Don't start rendering right away
app.stop();

// Create a display object
const rect = new Graphics()
    .beginFill(0x00ff00)
    .drawRect(40, 40, 200, 200);

// Add to the stage
app.stage.addChild(rect);

// Don't start rendering until the graphic is uploaded to the GPU
app.renderer.prepare.upload(app.stage, () => {
    app.start();
});
```

## Advanced

## Extends

- [`PrepareUpload`](PrepareUpload.md)

## Implements

- [`System`](../interfaces/System.md)

## Constructors

### Constructor

> **new PrepareSystem**(`renderer`): `PrepareSystem`

Defined in: node\_modules/pixi.js/lib/prepare/PrepareBase.d.ts:40

#### Parameters

##### renderer

[`Renderer`](../type-aliases/Renderer.md)

A reference to the current renderer

#### Returns

`PrepareSystem`

#### Inherited from

[`PrepareUpload`](PrepareUpload.md).[`constructor`](PrepareUpload.md#constructor)

## Properties

### queue

> `protected` **queue**: [`PrepareQueueItem`](../type-aliases/PrepareQueueItem.md)[]

Defined in: node\_modules/pixi.js/lib/prepare/PrepareBase.d.ts:31

The queue to process over a async timer

#### Inherited from

[`PrepareUpload`](PrepareUpload.md).[`queue`](PrepareUpload.md#queue)

***

### renderer

> `protected` **renderer**: [`Renderer`](../type-aliases/Renderer.md)

Defined in: node\_modules/pixi.js/lib/prepare/PrepareBase.d.ts:29

Reference to the renderer

#### Inherited from

[`PrepareUpload`](PrepareUpload.md).[`renderer`](PrepareUpload.md#renderer)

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

[`PrepareUpload`](PrepareUpload.md).[`resolves`](PrepareUpload.md#resolves)

***

### timeout?

> `protected` `optional` **timeout?**: `number`

Defined in: node\_modules/pixi.js/lib/prepare/PrepareBase.d.ts:35

Timeout id for next processing call

#### Inherited from

[`PrepareUpload`](PrepareUpload.md).[`timeout`](PrepareUpload.md#timeout)

***

### uploadsPerFrame

> `static` **uploadsPerFrame**: `number`

Defined in: node\_modules/pixi.js/lib/prepare/PrepareBase.d.ts:27

The number of uploads to process per frame

#### Inherited from

[`PrepareUpload`](PrepareUpload.md).[`uploadsPerFrame`](PrepareUpload.md#uploadsperframe)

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

[`PrepareUpload`](PrepareUpload.md).[`add`](PrepareUpload.md#add)

***

### dedupeQueue()

> **dedupeQueue**(): `void`

Defined in: node\_modules/pixi.js/lib/prepare/PrepareBase.d.ts:65

eliminate duplicates before processing

#### Returns

`void`

#### Inherited from

[`PrepareUpload`](PrepareUpload.md).[`dedupeQueue`](PrepareUpload.md#dedupequeue)

***

### destroy()

> **destroy**(): `void`

Defined in: node\_modules/pixi.js/lib/prepare/PrepareSystem.d.ts:43

Destroys the plugin, don't use after this.

#### Returns

`void`

#### Implementation of

[`System`](../interfaces/System.md).[`destroy`](../interfaces/System.md#destroy)

#### Overrides

[`PrepareUpload`](PrepareUpload.md).[`destroy`](PrepareUpload.md#destroy)

***

### getQueue()

> **getQueue**(): [`PrepareQueueItem`](../type-aliases/PrepareQueueItem.md)[]

Defined in: node\_modules/pixi.js/lib/prepare/PrepareBase.d.ts:48

Return a copy of the queue

#### Returns

[`PrepareQueueItem`](../type-aliases/PrepareQueueItem.md)[]

The queue

#### Inherited from

[`PrepareUpload`](PrepareUpload.md).[`getQueue`](PrepareUpload.md#getqueue)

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

[`PrepareUpload`](PrepareUpload.md).[`resolveContainerQueueItem`](PrepareUpload.md#resolvecontainerqueueitem)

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

[`PrepareUpload`](PrepareUpload.md).[`resolveGraphicsContextQueueItem`](PrepareUpload.md#resolvegraphicscontextqueueitem)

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

[`PrepareUpload`](PrepareUpload.md).[`resolveQueueItem`](PrepareUpload.md#resolvequeueitem)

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

[`PrepareUpload`](PrepareUpload.md).[`upload`](PrepareUpload.md#upload)

***

### uploadBitmapText()

> `protected` **uploadBitmapText**(`_text`): `void`

Defined in: node\_modules/pixi.js/lib/prepare/PrepareUpload.d.ts:22

#### Parameters

##### \_text

[`BitmapText`](BitmapText.md)

#### Returns

`void`

#### Inherited from

[`PrepareUpload`](PrepareUpload.md).[`uploadBitmapText`](PrepareUpload.md#uploadbitmaptext)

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

#### Inherited from

[`PrepareUpload`](PrepareUpload.md).[`uploadGraphicsContext`](PrepareUpload.md#uploadgraphicscontext)

***

### uploadHTMLText()

> `protected` **uploadHTMLText**(`_text`): `void`

Defined in: node\_modules/pixi.js/lib/prepare/PrepareUpload.d.ts:23

#### Parameters

##### \_text

[`HTMLText`](HTMLText.md)

#### Returns

`void`

#### Inherited from

[`PrepareUpload`](PrepareUpload.md).[`uploadHTMLText`](PrepareUpload.md#uploadhtmltext)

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

#### Inherited from

[`PrepareUpload`](PrepareUpload.md).[`uploadQueueItem`](PrepareUpload.md#uploadqueueitem)

***

### uploadText()

> `protected` **uploadText**(`_text`): `void`

Defined in: node\_modules/pixi.js/lib/prepare/PrepareUpload.d.ts:21

#### Parameters

##### \_text

[`Text`](Text.md)

#### Returns

`void`

#### Inherited from

[`PrepareUpload`](PrepareUpload.md).[`uploadText`](PrepareUpload.md#uploadtext)

***

### uploadTextureSource()

> `protected` **uploadTextureSource**(`textureSource`): `void`

Defined in: node\_modules/pixi.js/lib/prepare/PrepareUpload.d.ts:20

#### Parameters

##### textureSource

[`TextureSource`](TextureSource.md)

#### Returns

`void`

#### Inherited from

[`PrepareUpload`](PrepareUpload.md).[`uploadTextureSource`](PrepareUpload.md#uploadtexturesource)
