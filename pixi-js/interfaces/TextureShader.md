[**@drincs/pixi-vn**](../../README.md)

***

[@drincs/pixi-vn](../../README.md) / [pixi-js](../README.md) / TextureShader

# Interface: TextureShader

Defined in: node\_modules/pixi.js/lib/scene/mesh/shared/Mesh.d.ts:22

Shader that uses a texture.
This is the default shader used by `Mesh` when no shader is provided.
It is a simple shader that samples a texture and applies it to the geometry.

## Advanced

## Extends

- [`Shader`](../classes/Shader.md)

## Properties

### \_destroyed

> **\_destroyed**: `boolean`

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/shader/Shader.d.ts:194

**`Internal`**

#### Inherited from

[`Shader`](../classes/Shader.md).[`_destroyed`](../classes/Shader.md#_destroyed)

***

### \_uniformBindMap

> **\_uniformBindMap**: `Record`\<`number`, `Record`\<`number`, `string`\>\>

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/shader/Shader.d.ts:191

**`Internal`**

A record of the uniform groups and resources used by the shader.
This is used by WebGL renderer to sync uniform data.

#### Inherited from

[`Shader`](../classes/Shader.md).[`_uniformBindMap`](../classes/Shader.md#_uniformbindmap)

***

### compatibleRenderers

> `readonly` **compatibleRenderers**: `number`

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/shader/Shader.d.ts:181

A number that uses two bits on whether the shader is compatible with the WebGL renderer and/or the WebGPU renderer.
0b00 - not compatible with either
0b01 - compatible with WebGL
0b10 - compatible with WebGPU
This is automatically set based on if a [GlProgram](../classes/GlProgram.md) or [GpuProgram](../classes/GpuProgram.md) is provided.

#### Inherited from

[`Shader`](../classes/Shader.md).[`compatibleRenderers`](../classes/Shader.md#compatiblerenderers)

***

### glProgram

> **glProgram**: [`GlProgram`](../classes/GlProgram.md)

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/shader/Shader.d.ts:173

An instance of the GL program used by the WebGL renderer

#### Inherited from

[`Shader`](../classes/Shader.md).[`glProgram`](../classes/Shader.md#glprogram)

***

### gpuProgram

> **gpuProgram**: [`GpuProgram`](../classes/GpuProgram.md)

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/shader/Shader.d.ts:171

An instance of the GPU program used by the WebGPU renderer

#### Inherited from

[`Shader`](../classes/Shader.md).[`gpuProgram`](../classes/Shader.md#gpuprogram)

***

### groups

> **groups**: `Record`\<`number`, [`BindGroup`](../classes/BindGroup.md)\>

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/shader/Shader.d.ts:183

#### Inherited from

[`Shader`](../classes/Shader.md).[`groups`](../classes/Shader.md#groups)

***

### resources

> **resources**: `Record`\<`string`, `any`\>

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/shader/Shader.d.ts:185

A record of the resources used by the shader.

#### Inherited from

[`Shader`](../classes/Shader.md).[`resources`](../classes/Shader.md#resources)

***

### texture

> **texture**: [`Texture`](../classes/Texture.md)

Defined in: node\_modules/pixi.js/lib/scene/mesh/shared/Mesh.d.ts:24

The texture that the shader uses.

***

### uid

> `readonly` **uid**: `number`

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/shader/Shader.d.ts:169

A unique identifier for the shader

#### Inherited from

[`Shader`](../classes/Shader.md).[`uid`](../classes/Shader.md#uid)

## Methods

### addListener()

> **addListener**\<`T`\>(`event`, `fn`, `context?`): `this`

Defined in: node\_modules/eventemitter3/index.d.ts:45

#### Type Parameters

##### T

`T` *extends* `"destroy"`

#### Parameters

##### event

`T`

##### fn

(...`args`) => `void`

##### context?

`any`

#### Returns

`this`

#### Inherited from

`Shader.addListener`

***

### addResource()

> **addResource**(`name`, `groupIndex`, `bindIndex`): `void`

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/shader/Shader.d.ts:218

Sometimes a resource group will be provided later (for example global uniforms)
In such cases, this method can be used to let the shader know about the group.

#### Parameters

##### name

`string`

the name of the resource group

##### groupIndex

`number`

the index of the group (should match the webGPU shader group location)

##### bindIndex

`number`

the index of the bind point (should match the webGPU shader bind point)

#### Returns

`void`

#### Inherited from

[`Shader`](../classes/Shader.md).[`addResource`](../classes/Shader.md#addresource)

***

### destroy()

> **destroy**(`destroyPrograms?`): `void`

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/shader/Shader.d.ts:226

Use to destroy the shader when its not longer needed.
It will destroy the resources and remove listeners.

#### Parameters

##### destroyPrograms?

`boolean`

if the programs should be destroyed as well.
Make sure its not being used by other shaders!

#### Returns

`void`

#### Inherited from

[`Shader`](../classes/Shader.md).[`destroy`](../classes/Shader.md#destroy)

***

### emit()

> **emit**\<`T`\>(`event`, ...`args`): `boolean`

Defined in: node\_modules/eventemitter3/index.d.ts:32

Calls each of the listeners registered for a given event.

#### Type Parameters

##### T

`T` *extends* `"destroy"`

#### Parameters

##### event

`T`

##### args

...[`ArgumentMap`](../namespaces/EventEmitter/type-aliases/ArgumentMap.md)\<\{ `destroy`: [`Shader`](../classes/Shader.md); \}\>\[`Extract`\<`T`, `"destroy"`\>\]

#### Returns

`boolean`

#### Inherited from

`Shader.emit`

***

### eventNames()

> **eventNames**(): `"destroy"`[]

Defined in: node\_modules/eventemitter3/index.d.ts:15

Return an array listing the events for which the emitter has registered
listeners.

#### Returns

`"destroy"`[]

#### Inherited from

`Shader.eventNames`

***

### listenerCount()

> **listenerCount**(`event`): `number`

Defined in: node\_modules/eventemitter3/index.d.ts:27

Return the number of listeners listening to a given event.

#### Parameters

##### event

`"destroy"`

#### Returns

`number`

#### Inherited from

`Shader.listenerCount`

***

### listeners()

> **listeners**\<`T`\>(`event`): (...`args`) => `void`[]

Defined in: node\_modules/eventemitter3/index.d.ts:20

Return the listeners registered for a given event.

#### Type Parameters

##### T

`T` *extends* `"destroy"`

#### Parameters

##### event

`T`

#### Returns

(...`args`) => `void`[]

#### Inherited from

`Shader.listeners`

***

### off()

> **off**\<`T`\>(`event`, `fn?`, `context?`, `once?`): `this`

Defined in: node\_modules/eventemitter3/index.d.ts:69

#### Type Parameters

##### T

`T` *extends* `"destroy"`

#### Parameters

##### event

`T`

##### fn?

(...`args`) => `void`

##### context?

`any`

##### once?

`boolean`

#### Returns

`this`

#### Inherited from

`Shader.off`

***

### on()

> **on**\<`T`\>(`event`, `fn`, `context?`): `this`

Defined in: node\_modules/eventemitter3/index.d.ts:40

Add a listener for a given event.

#### Type Parameters

##### T

`T` *extends* `"destroy"`

#### Parameters

##### event

`T`

##### fn

(...`args`) => `void`

##### context?

`any`

#### Returns

`this`

#### Inherited from

`Shader.on`

***

### once()

> **once**\<`T`\>(`event`, `fn`, `context?`): `this`

Defined in: node\_modules/eventemitter3/index.d.ts:54

Add a one-time listener for a given event.

#### Type Parameters

##### T

`T` *extends* `"destroy"`

#### Parameters

##### event

`T`

##### fn

(...`args`) => `void`

##### context?

`any`

#### Returns

`this`

#### Inherited from

`Shader.once`

***

### removeAllListeners()

> **removeAllListeners**(`event?`): `this`

Defined in: node\_modules/eventemitter3/index.d.ts:79

Remove all listeners, or those of the specified event.

#### Parameters

##### event?

`"destroy"`

#### Returns

`this`

#### Inherited from

`Shader.removeAllListeners`

***

### removeListener()

> **removeListener**\<`T`\>(`event`, `fn?`, `context?`, `once?`): `this`

Defined in: node\_modules/eventemitter3/index.d.ts:63

Remove the listeners of a given event.

#### Type Parameters

##### T

`T` *extends* `"destroy"`

#### Parameters

##### event

`T`

##### fn?

(...`args`) => `void`

##### context?

`any`

##### once?

`boolean`

#### Returns

`this`

#### Inherited from

`Shader.removeListener`
