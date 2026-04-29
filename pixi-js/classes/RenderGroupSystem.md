[**@drincs/pixi-vn**](../../README.md)

***

[@drincs/pixi-vn](../../README.md) / [pixi-js](../README.md) / RenderGroupSystem

# Class: RenderGroupSystem

Defined in: node\_modules/pixi.js/lib/scene/container/RenderGroupSystem.d.ts:12

**`Internal`**

The view system manages the main canvas that is attached to the DOM.
This main role is to deal with how the holding the view reference and dealing with how it is resized.

## Implements

- [`System`](../interfaces/System.md)

## Constructors

### Constructor

> **new RenderGroupSystem**(`renderer`): `RenderGroupSystem`

Defined in: node\_modules/pixi.js/lib/scene/container/RenderGroupSystem.d.ts:19

#### Parameters

##### renderer

[`Renderer`](../type-aliases/Renderer.md)

#### Returns

`RenderGroupSystem`

## Methods

### destroy()

> **destroy**(): `void`

Defined in: node\_modules/pixi.js/lib/scene/container/RenderGroupSystem.d.ts:24

Generic destroy methods to be overridden by the subclass

#### Returns

`void`

#### Implementation of

[`System`](../interfaces/System.md).[`destroy`](../interfaces/System.md#destroy)

***

### render()

> `protected` **render**(`__namedParameters`): `void`

Defined in: node\_modules/pixi.js/lib/scene/container/RenderGroupSystem.d.ts:20

#### Parameters

##### \_\_namedParameters

###### container

[`Container`](Container.md)

###### transform

[`Matrix`](Matrix.md)

#### Returns

`void`
