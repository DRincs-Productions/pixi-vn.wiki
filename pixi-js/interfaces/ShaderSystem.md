[**@drincs/pixi-vn**](../../README.md)

***

[@drincs/pixi-vn](../../README.md) / [pixi-js](../README.md) / ShaderSystem

# Interface: ShaderSystem

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/shader/ShaderSystem.d.ts:7

System plugin to the renderer to manage the shaders.

## Advanced

## Extends

- [`System`](System.md)

## Properties

### destroy?

> `optional` **destroy?**: (`options?`) => `void`

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/system/System.d.ts:12

Generic destroy methods to be overridden by the subclass

#### Parameters

##### options?

[`RendererDestroyOptions`](../type-aliases/RendererDestroyOptions.md)

#### Returns

`void`

#### Inherited from

[`System`](System.md).[`destroy`](System.md#destroy)

***

### init?

> `optional` **init?**: (`options`) => `void`

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/system/System.d.ts:10

#### Parameters

##### options

`null`

#### Returns

`void`

#### Inherited from

[`System`](System.md).[`init`](System.md#init)

***

### maxTextures

> `readonly` **maxTextures**: `number`

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/shader/ShaderSystem.d.ts:9

the maximum number of textures that can be bound to a shader
