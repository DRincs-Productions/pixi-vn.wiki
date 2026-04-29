[**@drincs/pixi-vn**](../../README.md)

***

[@drincs/pixi-vn](../../README.md) / [pixi-js](../README.md) / compileHighShaderGl

# Function: compileHighShaderGl()

> **compileHighShaderGl**(`options`): [`HighShaderSource`](../interfaces/HighShaderSource.md)

Defined in: node\_modules/pixi.js/lib/rendering/high-shader/compiler/compileHighShader.d.ts:33

**`Internal`**

This function will take a HighShader template, some High fragments and then merge them in to a shader source.
It is specifically for WebGL and does not compile inputs and outputs.

## Parameters

### options

[`CompileHighShaderOptions`](../interfaces/CompileHighShaderOptions.md)

## Returns

[`HighShaderSource`](../interfaces/HighShaderSource.md)

A HighShaderSource object containing the compiled vertex and fragment shaders.
