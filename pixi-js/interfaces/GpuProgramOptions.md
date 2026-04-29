[**@drincs/pixi-vn**](../../README.md)

***

[@drincs/pixi-vn](../../README.md) / [pixi-js](../README.md) / GpuProgramOptions

# Interface: GpuProgramOptions

Defined in: node\_modules/pixi.js/lib/rendering/renderers/gpu/shader/GpuProgram.d.ts:32

The options for the gpu program

## Advanced

## Properties

### fragment?

> `optional` **fragment?**: [`ProgramSource`](ProgramSource.md)

Defined in: node\_modules/pixi.js/lib/rendering/renderers/gpu/shader/GpuProgram.d.ts:39

The fragment glsl shader source.

***

### gpuLayout?

> `optional` **gpuLayout?**: [`ProgramPipelineLayoutDescription`](../type-aliases/ProgramPipelineLayoutDescription.md)

Defined in: node\_modules/pixi.js/lib/rendering/renderers/gpu/shader/GpuProgram.d.ts:45

The gpu layout of the program. If not provided, it will be generated from the shader sources.

***

### layout?

> `optional` **layout?**: [`ProgramLayout`](../type-aliases/ProgramLayout.md)

Defined in: node\_modules/pixi.js/lib/rendering/renderers/gpu/shader/GpuProgram.d.ts:43

The layout of the program. If not provided, it will be generated from the shader sources.

***

### name?

> `optional` **name?**: `string`

Defined in: node\_modules/pixi.js/lib/rendering/renderers/gpu/shader/GpuProgram.d.ts:37

the name of the program, this is added to the label of the GPU Program created
under the hood. Makes it much easier to debug!

***

### vertex?

> `optional` **vertex?**: [`ProgramSource`](ProgramSource.md)

Defined in: node\_modules/pixi.js/lib/rendering/renderers/gpu/shader/GpuProgram.d.ts:41

The vertex glsl shader source.
