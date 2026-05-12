[**@drincs/pixi-vn**](../../../../index.md)

***

[@drincs/pixi-vn](../../../../modules.md) / [pixi-js](../../../index.md) / [EventEmitter](../index.md) / ArgumentMap

# Type Alias: ArgumentMap\<T\>

> **ArgumentMap**\<`T`\> = `{ [K in keyof T]: T[K] extends (args: any[]) => void ? Parameters<T[K]> : T[K] extends any[] ? T[K] : any[] }`

Defined in: node\_modules/eventemitter3/index.d.ts:109

## Type Parameters

### T

`T` *extends* `object`
