[**@drincs/pixi-vn**](../../index.md)

***

[@drincs/pixi-vn](../../modules.md) / [index](../index.md) / CanvasLayersInterface

# Interface: CanvasLayersInterface

Defined in: [src/canvas/interfaces/CanvasLayersInterface.ts:4](https://github.com/DRincs-Productions/pixi-vn/blob/a3053a596d52534859cb1021678da3281872a079/src/canvas/interfaces/CanvasLayersInterface.ts#L4)

## Properties

### gameLayer

> `readonly` **gameLayer**: `Container`

Defined in: [src/canvas/interfaces/CanvasLayersInterface.ts:8](https://github.com/DRincs-Productions/pixi-vn/blob/a3053a596d52534859cb1021678da3281872a079/src/canvas/interfaces/CanvasLayersInterface.ts#L8)

The PIXI Container that contains all the canvas elements.

## Methods

### add()

> **add**(`label`, `layer`): [`Layer`](../type-aliases/Layer.md) \| `undefined`

Defined in: [src/canvas/interfaces/CanvasLayersInterface.ts:20](https://github.com/DRincs-Productions/pixi-vn/blob/a3053a596d52534859cb1021678da3281872a079/src/canvas/interfaces/CanvasLayersInterface.ts#L20)

Add a layer to the canvas.

#### Parameters

##### label

`string`

The label of the layer.

##### layer

`Container`

The layer to be added.

#### Returns

[`Layer`](../type-aliases/Layer.md) \| `undefined`

The layer.

#### Example

```ts
const uiLayer = new Container();
canvas.layers.add("ui", uiLayer);
```

***

### get()

> **get**(`label`): [`Layer`](../type-aliases/Layer.md) \| `null`

Defined in: [src/canvas/interfaces/CanvasLayersInterface.ts:30](https://github.com/DRincs-Productions/pixi-vn/blob/a3053a596d52534859cb1021678da3281872a079/src/canvas/interfaces/CanvasLayersInterface.ts#L30)

Get a layer from the canvas.

#### Parameters

##### label

`string`

The label of the layer.

#### Returns

[`Layer`](../type-aliases/Layer.md) \| `null`

The layer.

#### Example

```ts
const uiLayer = canvas.layers.get("ui");
```

***

### remove()

> **remove**(`label`): `void`

Defined in: [src/canvas/interfaces/CanvasLayersInterface.ts:39](https://github.com/DRincs-Productions/pixi-vn/blob/a3053a596d52534859cb1021678da3281872a079/src/canvas/interfaces/CanvasLayersInterface.ts#L39)

Remove a layer from the canvas.

#### Parameters

##### label

`string`

The label of the layer to be removed.

#### Returns

`void`

#### Example

```ts
canvas.layers.remove("ui");
```
