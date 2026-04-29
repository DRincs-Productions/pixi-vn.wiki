[**@drincs/pixi-vn**](../../README.md)

***

[@drincs/pixi-vn](../../README.md) / [pixi-js](../README.md) / ParticleBuffer

# Class: ParticleBuffer

Defined in: node\_modules/pixi.js/lib/scene/particle-container/shared/ParticleBuffer.d.ts:23

**`Internal`**

The ParticleBuffer holds the buffers and geometry for a particle container.
It also contains the upload functions for the static and dynamic properties.

## Implements

- [`GPUData`](../interfaces/GPUData.md)

## Constructors

### Constructor

> **new ParticleBuffer**(`options`): `ParticleBuffer`

Defined in: node\_modules/pixi.js/lib/scene/particle-container/shared/ParticleBuffer.d.ts:40

#### Parameters

##### options

[`ParticleBufferOptions`](../interfaces/ParticleBufferOptions.md)

#### Returns

`ParticleBuffer`

## Properties

### dynamicAttributeBuffer

> **dynamicAttributeBuffer**: [`ViewableBuffer`](ViewableBuffer.md)

Defined in: node\_modules/pixi.js/lib/scene/particle-container/shared/ParticleBuffer.d.ts:27

The buffer containing dynamic attribute data for all elements in the batch.

***

### geometry

> `readonly` **geometry**: [`Geometry`](Geometry.md)

Defined in: node\_modules/pixi.js/lib/scene/particle-container/shared/ParticleBuffer.d.ts:35

The geometry of the particle buffer.

***

### indexBuffer

> **indexBuffer**: [`IndexBufferArray`](../type-aliases/IndexBufferArray.md)

Defined in: node\_modules/pixi.js/lib/scene/particle-container/shared/ParticleBuffer.d.ts:31

The buffer containing index data for all elements in the batch.

***

### staticAttributeBuffer

> **staticAttributeBuffer**: [`ViewableBuffer`](ViewableBuffer.md)

Defined in: node\_modules/pixi.js/lib/scene/particle-container/shared/ParticleBuffer.d.ts:25

The buffer containing static attribute data for all elements in the batch.

## Methods

### destroy()

> **destroy**(): `void`

Defined in: node\_modules/pixi.js/lib/scene/particle-container/shared/ParticleBuffer.d.ts:50

#### Returns

`void`

#### Implementation of

[`GPUData`](../interfaces/GPUData.md).[`destroy`](../interfaces/GPUData.md#destroy)

***

### generateParticleUpdate()

> **generateParticleUpdate**(`properties`): `object`

Defined in: node\_modules/pixi.js/lib/scene/particle-container/shared/ParticleBuffer.d.ts:45

#### Parameters

##### properties

`Record`\<`string`, [`ParticleRendererProperty`](../interfaces/ParticleRendererProperty.md)\>

#### Returns

`object`

##### dynamicUpdate

> **dynamicUpdate**: [`ParticleUpdateFunction`](../type-aliases/ParticleUpdateFunction.md)

##### staticUpdate

> **staticUpdate**: [`ParticleUpdateFunction`](../type-aliases/ParticleUpdateFunction.md)

***

### getParticleUpdate()

> **getParticleUpdate**(`properties`): `object`

Defined in: node\_modules/pixi.js/lib/scene/particle-container/shared/ParticleBuffer.d.ts:41

#### Parameters

##### properties

`Record`\<`string`, [`ParticleRendererProperty`](../interfaces/ParticleRendererProperty.md)\>

#### Returns

`object`

##### dynamicUpdate

> **dynamicUpdate**: [`ParticleUpdateFunction`](../type-aliases/ParticleUpdateFunction.md)

##### staticUpdate

> **staticUpdate**: [`ParticleUpdateFunction`](../type-aliases/ParticleUpdateFunction.md)

***

### update()

> **update**(`particles`, `uploadStatic`): `void`

Defined in: node\_modules/pixi.js/lib/scene/particle-container/shared/ParticleBuffer.d.ts:49

#### Parameters

##### particles

[`IParticle`](../interfaces/IParticle.md)[]

##### uploadStatic

`boolean`

#### Returns

`void`
