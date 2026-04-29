[**@drincs/pixi-vn**](../../README.md)

***

[@drincs/pixi-vn](../../README.md) / [pixi-js](../README.md) / createUboSyncFunction

# Function: createUboSyncFunction()

> **createUboSyncFunction**(`uboElements`, `parserCode`, `arrayGenerationFunction`, `singleSettersMap`): [`UniformsSyncCallback`](../type-aliases/UniformsSyncCallback.md)

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/shader/utils/createUboSyncFunction.d.ts:9

**`Internal`**

## Parameters

### uboElements

[`UboElement`](../interfaces/UboElement.md)[]

### parserCode

`"uboWgsl"` \| `"uboStd40"`

### arrayGenerationFunction

(`uboElement`, `offsetToAdd`) => `string`

### singleSettersMap

`Record`\<[`UNIFORM_TYPES_SINGLE`](../type-aliases/UNIFORM_TYPES_SINGLE.md), `string`\>

## Returns

[`UniformsSyncCallback`](../type-aliases/UniformsSyncCallback.md)
