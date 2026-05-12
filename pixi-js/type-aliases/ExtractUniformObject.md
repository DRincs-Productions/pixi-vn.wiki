[**@drincs/pixi-vn**](../../index.md)

***

[@drincs/pixi-vn](../../modules.md) / [pixi-js](../index.md) / ExtractUniformObject

# Type Alias: ExtractUniformObject\<T\>

> **ExtractUniformObject**\<`T`\> = `{ [K in keyof T]: FLOPS<T[K]> }`

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/shader/UniformGroup.d.ts:11

**`Internal`**

Extracts the value type from a uniform data object.

## Type Parameters

### T

`T` = `Record`\<`string`, [`UniformData`](../interfaces/UniformData.md)\>
