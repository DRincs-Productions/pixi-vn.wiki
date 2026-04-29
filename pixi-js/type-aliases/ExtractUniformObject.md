[**@drincs/pixi-vn**](../../README.md)

***

[@drincs/pixi-vn](../../README.md) / [pixi-js](../README.md) / ExtractUniformObject

# Type Alias: ExtractUniformObject\<T\>

> **ExtractUniformObject**\<`T`\> = `{ [K in keyof T]: FLOPS<T[K]> }`

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/shader/UniformGroup.d.ts:11

**`Internal`**

Extracts the value type from a uniform data object.

## Type Parameters

### T

`T` = `Record`\<`string`, [`UniformData`](../interfaces/UniformData.md)\>
