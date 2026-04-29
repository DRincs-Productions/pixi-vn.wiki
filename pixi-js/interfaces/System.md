[**@drincs/pixi-vn**](../../README.md)

***

[@drincs/pixi-vn](../../README.md) / [pixi-js](../README.md) / System

# Interface: System\<INIT_OPTIONS, DESTROY_OPTIONS\>

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/system/System.d.ts:9

A system is a generic interface for a renderer system.
It is used to define the methods that a system should implement.

## Advanced

## Extended by

- [`ShaderSystem`](ShaderSystem.md)

## Type Parameters

### INIT_OPTIONS

`INIT_OPTIONS` = `null`

### DESTROY_OPTIONS

`DESTROY_OPTIONS` = [`RendererDestroyOptions`](../type-aliases/RendererDestroyOptions.md)

## Properties

### destroy?

> `optional` **destroy?**: (`options?`) => `void`

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/system/System.d.ts:12

Generic destroy methods to be overridden by the subclass

#### Parameters

##### options?

`DESTROY_OPTIONS`

#### Returns

`void`

***

### init?

> `optional` **init?**: (`options`) => `void`

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/system/System.d.ts:10

#### Parameters

##### options

`INIT_OPTIONS`

#### Returns

`void`
