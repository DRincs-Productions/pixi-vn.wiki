[**@drincs/pixi-vn**](../../README.md)

***

[@drincs/pixi-vn](../../README.md) / [pixi-js](../README.md) / GlProgramOptions

# Interface: GlProgramOptions

Defined in: node\_modules/pixi.js/lib/rendering/renderers/gl/shader/GlProgram.d.ts:24

The options for the gl program

## Advanced

## Properties

### fragment

> **fragment**: `string`

Defined in: node\_modules/pixi.js/lib/rendering/renderers/gl/shader/GlProgram.d.ts:26

The fragment glsl shader source.

***

### name?

> `optional` **name?**: `string`

Defined in: node\_modules/pixi.js/lib/rendering/renderers/gl/shader/GlProgram.d.ts:30

the name of the program, defaults to 'pixi-program'

***

### preferredFragmentPrecision?

> `optional` **preferredFragmentPrecision?**: `string`

Defined in: node\_modules/pixi.js/lib/rendering/renderers/gl/shader/GlProgram.d.ts:34

the preferred fragment precision for the shader, this may not be used if the device does not support it

***

### preferredVertexPrecision?

> `optional` **preferredVertexPrecision?**: `string`

Defined in: node\_modules/pixi.js/lib/rendering/renderers/gl/shader/GlProgram.d.ts:32

the preferred vertex precision for the shader, this may not be used if the device does not support it

***

### transformFeedbackVaryings?

> `optional` **transformFeedbackVaryings?**: `object`

Defined in: node\_modules/pixi.js/lib/rendering/renderers/gl/shader/GlProgram.d.ts:35

#### bufferMode

> **bufferMode**: `"separate"` \| `"interleaved"`

#### names

> **names**: `string`[]

***

### vertex

> **vertex**: `string`

Defined in: node\_modules/pixi.js/lib/rendering/renderers/gl/shader/GlProgram.d.ts:28

The vertex glsl shader source.
