[**@drincs/pixi-vn**](../../README.md)

***

[@drincs/pixi-vn](../../README.md) / [pixi-js](../README.md) / HelloSystem

# Class: HelloSystem

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/startup/HelloSystem.d.ts:22

A simple system responsible for initiating the renderer.

## Advanced

## Implements

- [`System`](../interfaces/System.md)\<[`HelloSystemOptions`](../interfaces/HelloSystemOptions.md)\>

## Constructors

### Constructor

> **new HelloSystem**(`renderer`): `HelloSystem`

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/startup/HelloSystem.d.ts:32

#### Parameters

##### renderer

[`Renderer`](../type-aliases/Renderer.md)

#### Returns

`HelloSystem`

## Properties

### defaultOptions

> `static` **defaultOptions**: [`HelloSystemOptions`](../interfaces/HelloSystemOptions.md)

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/startup/HelloSystem.d.ts:30

The default options for the system.

## Methods

### init()

> **init**(`options`): `void`

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/startup/HelloSystem.d.ts:37

It all starts here! This initiates every system, passing in the options for any system by name.

#### Parameters

##### options

[`HelloSystemOptions`](../interfaces/HelloSystemOptions.md)

the config for the renderer and all its systems

#### Returns

`void`

#### Implementation of

[`System`](../interfaces/System.md).[`init`](../interfaces/System.md#init)
