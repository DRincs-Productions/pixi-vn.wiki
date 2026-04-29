[**@drincs/pixi-vn**](../../README.md)

***

[@drincs/pixi-vn](../../README.md) / [pixi-js](../README.md) / GlEncoderSystem

# Class: GlEncoderSystem

Defined in: node\_modules/pixi.js/lib/rendering/renderers/gl/GlEncoderSystem.d.ts:13

The system that handles encoding commands for the WebGL.

## Advanced

## Implements

- [`System`](../interfaces/System.md)

## Constructors

### Constructor

> **new GlEncoderSystem**(`renderer`): `GlEncoderSystem`

Defined in: node\_modules/pixi.js/lib/rendering/renderers/gl/GlEncoderSystem.d.ts:21

#### Parameters

##### renderer

[`WebGLRenderer`](WebGLRenderer.md)

#### Returns

`GlEncoderSystem`

## Properties

### commandFinished

> `readonly` **commandFinished**: `Promise`\<`void`\>

Defined in: node\_modules/pixi.js/lib/rendering/renderers/gl/GlEncoderSystem.d.ts:19

## Methods

### destroy()

> **destroy**(): `void`

Defined in: node\_modules/pixi.js/lib/rendering/renderers/gl/GlEncoderSystem.d.ts:34

Generic destroy methods to be overridden by the subclass

#### Returns

`void`

#### Implementation of

[`System`](../interfaces/System.md).[`destroy`](../interfaces/System.md#destroy)

***

### draw()

> **draw**(`options`): `void`

Defined in: node\_modules/pixi.js/lib/rendering/renderers/gl/GlEncoderSystem.d.ts:24

#### Parameters

##### options

###### geometry

[`Geometry`](Geometry.md)

###### instanceCount?

`number`

###### shader

[`Shader`](Shader.md)

###### size?

`number`

###### skipSync?

`boolean`

###### start?

`number`

###### state?

[`State`](State.md)

###### topology?

[`Topology`](../type-aliases/Topology.md)

#### Returns

`void`

***

### finishRenderPass()

> **finishRenderPass**(): `void`

Defined in: node\_modules/pixi.js/lib/rendering/renderers/gl/GlEncoderSystem.d.ts:23

#### Returns

`void`

***

### setGeometry()

> **setGeometry**(`geometry`, `shader?`): `void`

Defined in: node\_modules/pixi.js/lib/rendering/renderers/gl/GlEncoderSystem.d.ts:22

#### Parameters

##### geometry

[`Geometry`](Geometry.md)

##### shader?

[`Shader`](Shader.md)

#### Returns

`void`
