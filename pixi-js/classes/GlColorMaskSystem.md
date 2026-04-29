[**@drincs/pixi-vn**](../../README.md)

***

[@drincs/pixi-vn](../../README.md) / [pixi-js](../README.md) / GlColorMaskSystem

# Class: GlColorMaskSystem

Defined in: node\_modules/pixi.js/lib/rendering/renderers/gl/GlColorMaskSystem.d.ts:9

The system that handles color masking for the WebGL.

## Advanced

## Implements

- [`System`](../interfaces/System.md)

## Constructors

### Constructor

> **new GlColorMaskSystem**(`renderer`): `GlColorMaskSystem`

Defined in: node\_modules/pixi.js/lib/rendering/renderers/gl/GlColorMaskSystem.d.ts:17

#### Parameters

##### renderer

[`WebGLRenderer`](WebGLRenderer.md)

#### Returns

`GlColorMaskSystem`

## Properties

### destroy?

> `optional` **destroy?**: () => `void`

Defined in: node\_modules/pixi.js/lib/rendering/renderers/gl/GlColorMaskSystem.d.ts:19

Generic destroy methods to be overridden by the subclass

#### Returns

`void`

#### Implementation of

[`System`](../interfaces/System.md).[`destroy`](../interfaces/System.md#destroy)

## Methods

### setMask()

> **setMask**(`colorMask`): `void`

Defined in: node\_modules/pixi.js/lib/rendering/renderers/gl/GlColorMaskSystem.d.ts:18

#### Parameters

##### colorMask

`number`

#### Returns

`void`
