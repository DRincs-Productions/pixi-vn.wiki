[**@drincs/pixi-vn**](../../README.md)

***

[@drincs/pixi-vn](../../README.md) / [pixi-js](../README.md) / TilingSpriteShader

# Class: TilingSpriteShader

Defined in: node\_modules/pixi.js/lib/scene/sprite-tiling/shader/TilingSpriteShader.d.ts:8

**`Internal`**

The shader used by the TilingSprite.

## Extends

- [`Shader`](Shader.md)

## Constructors

### Constructor

> **new TilingSpriteShader**(): `TilingSpriteShader`

Defined in: node\_modules/pixi.js/lib/scene/sprite-tiling/shader/TilingSpriteShader.d.ts:9

#### Returns

`TilingSpriteShader`

#### Overrides

[`Shader`](Shader.md).[`constructor`](Shader.md#constructor)

## Properties

### \_destroyed

> **\_destroyed**: `boolean`

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/shader/Shader.d.ts:194

**`Internal`**

#### Inherited from

[`Shader`](Shader.md).[`_destroyed`](Shader.md#_destroyed)

***

### \_uniformBindMap

> **\_uniformBindMap**: `Record`\<`number`, `Record`\<`number`, `string`\>\>

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/shader/Shader.d.ts:191

**`Internal`**

A record of the uniform groups and resources used by the shader.
This is used by WebGL renderer to sync uniform data.

#### Inherited from

[`Shader`](Shader.md).[`_uniformBindMap`](Shader.md#_uniformbindmap)

***

### compatibleRenderers

> `readonly` **compatibleRenderers**: `number`

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/shader/Shader.d.ts:181

A number that uses two bits on whether the shader is compatible with the WebGL renderer and/or the WebGPU renderer.
0b00 - not compatible with either
0b01 - compatible with WebGL
0b10 - compatible with WebGPU
This is automatically set based on if a [GlProgram](GlProgram.md) or [GpuProgram](GpuProgram.md) is provided.

#### Inherited from

[`Shader`](Shader.md).[`compatibleRenderers`](Shader.md#compatiblerenderers)

***

### glProgram

> **glProgram**: [`GlProgram`](GlProgram.md)

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/shader/Shader.d.ts:173

An instance of the GL program used by the WebGL renderer

#### Inherited from

[`Shader`](Shader.md).[`glProgram`](Shader.md#glprogram)

***

### gpuProgram

> **gpuProgram**: [`GpuProgram`](GpuProgram.md)

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/shader/Shader.d.ts:171

An instance of the GPU program used by the WebGPU renderer

#### Inherited from

[`Shader`](Shader.md).[`gpuProgram`](Shader.md#gpuprogram)

***

### groups

> **groups**: `Record`\<`number`, [`BindGroup`](BindGroup.md)\>

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/shader/Shader.d.ts:183

#### Inherited from

[`Shader`](Shader.md).[`groups`](Shader.md#groups)

***

### resources

> **resources**: `Record`\<`string`, `any`\>

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/shader/Shader.d.ts:185

A record of the resources used by the shader.

#### Inherited from

[`Shader`](Shader.md).[`resources`](Shader.md#resources)

***

### uid

> `readonly` **uid**: `number`

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/shader/Shader.d.ts:169

A unique identifier for the shader

#### Inherited from

[`Shader`](Shader.md).[`uid`](Shader.md#uid)

***

### prefixed

> `static` **prefixed**: `string` \| `boolean`

Defined in: node\_modules/eventemitter3/index.d.ts:9

#### Inherited from

[`Shader`](Shader.md).[`prefixed`](Shader.md#prefixed)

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

[`Shader`](Shader.md).[`addResource`](Shader.md#addresource)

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

[`Shader`](Shader.md).[`destroy`](Shader.md#destroy)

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

...[`ArgumentMap`](../namespaces/EventEmitter/type-aliases/ArgumentMap.md)\<\{ `destroy`: [`Shader`](Shader.md); \}\>\[`Extract`\<`T`, `"destroy"`\>\]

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

***

### updateUniforms()

> **updateUniforms**(`width`, `height`, `matrix`, `anchorX`, `anchorY`, `texture`): `void`

Defined in: node\_modules/pixi.js/lib/scene/sprite-tiling/shader/TilingSpriteShader.d.ts:10

#### Parameters

##### width

`number`

##### height

`number`

##### matrix

[`Matrix`](Matrix.md)

##### anchorX

`number`

##### anchorY

`number`

##### texture

[`Texture`](Texture.md)

#### Returns

`void`

***

### from()

#### Call Signature

> `static` **from**(`options`): [`Shader`](Shader.md)

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/shader/Shader.d.ts:232

A short hand function to create a shader based of a vertex and fragment shader.

##### Parameters

###### options

[`ShaderFromGroups`](../type-aliases/ShaderFromGroups.md)

##### Returns

[`Shader`](Shader.md)

A shiny new PixiJS shader!

##### Inherited from

[`Shader`](Shader.md).[`from`](Shader.md#from)

#### Call Signature

> `static` **from**(`options`): [`Shader`](Shader.md)

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/shader/Shader.d.ts:233

A short hand function to create a shader based of a vertex and fragment shader.

##### Parameters

###### options

[`ShaderFromResources`](../type-aliases/ShaderFromResources.md)

##### Returns

[`Shader`](Shader.md)

A shiny new PixiJS shader!

##### Inherited from

[`Shader`](Shader.md).[`from`](Shader.md#from)
