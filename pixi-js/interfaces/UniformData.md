[**@drincs/pixi-vn**](../../README.md)

***

[@drincs/pixi-vn](../../README.md) / [pixi-js](../README.md) / UniformData

# Interface: UniformData

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/shader/types.d.ts:20

This is the type of the uniform structures that are used in the UniformGroup.

## Advanced

## Properties

### name?

> `optional` **name?**: `string`

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/shader/types.d.ts:26

***

### size?

> `optional` **size?**: `number`

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/shader/types.d.ts:25

the size of the variable (eg 2 for vec2, 3 for vec3, 4 for vec4)

***

### type

> **type**: [`UNIFORM_TYPES`](../type-aliases/UNIFORM_TYPES.md)

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/shader/types.d.ts:23

***

### value

> **value**: `unknown`

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/shader/types.d.ts:22

the value of the uniform, this could be any object - a parser will figure out how to write it to the buffer
