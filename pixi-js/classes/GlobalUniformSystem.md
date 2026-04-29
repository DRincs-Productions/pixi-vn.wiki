[**@drincs/pixi-vn**](../../README.md)

***

[@drincs/pixi-vn](../../README.md) / [pixi-js](../README.md) / GlobalUniformSystem

# Class: GlobalUniformSystem

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/renderTarget/GlobalUniformSystem.d.ts:74

System plugin to the renderer to manage global uniforms for the renderer.

## Advanced

## Implements

- [`System`](../interfaces/System.md)

## Constructors

### Constructor

> **new GlobalUniformSystem**(`renderer`): `GlobalUniformSystem`

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/renderTarget/GlobalUniformSystem.d.ts:88

#### Parameters

##### renderer

[`GlobalUniformRenderer`](../interfaces/GlobalUniformRenderer.md)

#### Returns

`GlobalUniformSystem`

## Accessors

### bindGroup

#### Get Signature

> **get** **bindGroup**(): [`BindGroup`](BindGroup.md)

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/renderTarget/GlobalUniformSystem.d.ts:94

##### Returns

[`BindGroup`](BindGroup.md)

***

### globalUniformData

#### Get Signature

> **get** **globalUniformData**(): [`GlobalUniformData`](../interfaces/GlobalUniformData.md)

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/renderTarget/GlobalUniformSystem.d.ts:95

##### Returns

[`GlobalUniformData`](../interfaces/GlobalUniformData.md)

***

### uniformGroup

#### Get Signature

> **get** **uniformGroup**(): [`UniformGroup`](UniformGroup.md)

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/renderTarget/GlobalUniformSystem.d.ts:96

##### Returns

[`UniformGroup`](UniformGroup.md)

## Methods

### bind()

> **bind**(`__namedParameters`): `void`

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/renderTarget/GlobalUniformSystem.d.ts:91

#### Parameters

##### \_\_namedParameters

[`GlobalUniformOptions`](../interfaces/GlobalUniformOptions.md)

#### Returns

`void`

***

### destroy()

> **destroy**(): `void`

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/renderTarget/GlobalUniformSystem.d.ts:98

Generic destroy methods to be overridden by the subclass

#### Returns

`void`

#### Implementation of

[`System`](../interfaces/System.md).[`destroy`](../interfaces/System.md#destroy)

***

### pop()

> **pop**(): `void`

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/renderTarget/GlobalUniformSystem.d.ts:93

#### Returns

`void`

***

### push()

> **push**(`options`): `void`

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/renderTarget/GlobalUniformSystem.d.ts:92

#### Parameters

##### options

[`GlobalUniformOptions`](../interfaces/GlobalUniformOptions.md)

#### Returns

`void`

***

### reset()

> **reset**(): `void`

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/renderTarget/GlobalUniformSystem.d.ts:89

#### Returns

`void`

***

### start()

> **start**(`options`): `void`

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/renderTarget/GlobalUniformSystem.d.ts:90

#### Parameters

##### options

[`GlobalUniformOptions`](../interfaces/GlobalUniformOptions.md)

#### Returns

`void`
