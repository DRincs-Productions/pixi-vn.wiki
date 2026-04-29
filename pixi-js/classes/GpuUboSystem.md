[**@drincs/pixi-vn**](../../README.md)

***

[@drincs/pixi-vn](../../README.md) / [pixi-js](../README.md) / GpuUboSystem

# Class: GpuUboSystem

Defined in: node\_modules/pixi.js/lib/rendering/renderers/gpu/GpuUboSystem.d.ts:8

System plugin to the renderer to manage uniform buffers. With a WGSL twist!

## Advanced

## Extends

- [`UboSystem`](UboSystem.md)

## Constructors

### Constructor

> **new GpuUboSystem**(): `GpuUboSystem`

Defined in: node\_modules/pixi.js/lib/rendering/renderers/gpu/GpuUboSystem.d.ts:14

#### Returns

`GpuUboSystem`

#### Overrides

[`UboSystem`](UboSystem.md).[`constructor`](UboSystem.md#constructor)

## Methods

### destroy()

> **destroy**(): `void`

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/shader/UboSystem.d.ts:34

Generic destroy methods to be overridden by the subclass

#### Returns

`void`

#### Inherited from

[`UboSystem`](UboSystem.md).[`destroy`](UboSystem.md#destroy)

***

### ensureUniformGroup()

> **ensureUniformGroup**(`uniformGroup`): `void`

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/shader/UboSystem.d.ts:25

#### Parameters

##### uniformGroup

[`UniformGroup`](UniformGroup.md)

#### Returns

`void`

#### Inherited from

[`UboSystem`](UboSystem.md).[`ensureUniformGroup`](UboSystem.md#ensureuniformgroup)

***

### getUniformGroupData()

> **getUniformGroupData**(`uniformGroup`): `object`

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/shader/UboSystem.d.ts:26

#### Parameters

##### uniformGroup

[`UniformGroup`](UniformGroup.md)

#### Returns

`object`

##### layout

> **layout**: [`UboLayout`](../interfaces/UboLayout.md)

##### syncFunction

> **syncFunction**: (`uniforms`, `data`, `dataInt32`, `offset`) => `void`

###### Parameters

###### uniforms

`Record`\<`string`, `any`\>

###### data

`Float32Array`

###### dataInt32

`Int32Array`

###### offset

`number`

###### Returns

`void`

#### Inherited from

[`UboSystem`](UboSystem.md).[`getUniformGroupData`](UboSystem.md#getuniformgroupdata)

***

### syncUniformGroup()

> **syncUniformGroup**(`uniformGroup`, `data?`, `offset?`): `boolean`

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/shader/UboSystem.d.ts:32

#### Parameters

##### uniformGroup

[`UniformGroup`](UniformGroup.md)

##### data?

`Float32Array`\<`ArrayBufferLike`\>

##### offset?

`number`

#### Returns

`boolean`

#### Inherited from

[`UboSystem`](UboSystem.md).[`syncUniformGroup`](UboSystem.md#syncuniformgroup)

***

### updateUniformGroup()

> **updateUniformGroup**(`uniformGroup`): `boolean`

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/shader/UboSystem.d.ts:33

#### Parameters

##### uniformGroup

[`UniformGroup`](UniformGroup.md)

#### Returns

`boolean`

#### Inherited from

[`UboSystem`](UboSystem.md).[`updateUniformGroup`](UboSystem.md#updateuniformgroup)
