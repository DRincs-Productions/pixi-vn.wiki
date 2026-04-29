[**@drincs/pixi-vn**](../../../../README.md)

***

[@drincs/pixi-vn](../../../../README.md) / [index](../../../README.md) / [RegisteredCanvasComponents](../README.md) / add

# Function: add()

> **add**\<`M`, `T`\>(`target`, `options?`): `void`

Defined in: [src/canvas/decorators/canvas-element-decorator.ts:141](https://github.com/DRincs-Productions/pixi-vn/blob/813ff9b73315ac4104347e96283da0282e312af8/src/canvas/decorators/canvas-element-decorator.ts#L141)

Register a canvas component in the game.

## Type Parameters

### M

`M` *extends* [`CanvasBaseItemMemory`](../../../interfaces/CanvasBaseItemMemory.md)

### T

`T` *extends* *typeof* [`CanvasBaseItem`](../../../classes/CanvasBaseItem.md)

## Parameters

### target

`T`

The class of the canvas component.

### options?

Options for the canvas component.

#### copyProperty?

(`component`, `memory`) => `void` \| `Promise`\<`void`\>

Function to copy the properties of the canvas component. This function is used when to copy the properties of the canvas component into another instance of the same canvas component.
This function is used into [canvas.copyCanvasElementProperty](../../../interfaces/CanvasManagerInterface.md#copycanvaselementproperty) to copy the properties of the canvas component.

#### getInstance?

(`canvasClass`, `memory`) => [`CanvasBaseItem`](../../../classes/CanvasBaseItem.md)\<`M`\> \| `Promise`\<[`CanvasBaseItem`](../../../classes/CanvasBaseItem.md)\<`M`\>\>

Function to get the instance of the canvas component. If not set, it will use the default constructor of the class.
This function is used into [canvas.restore](../../../interfaces/CanvasManagerInterface.md#restore) to restore the canvas.

#### name?

`string`

Name of the canvas component. If the name is already registered, it will show a warning

**Default**

```ts
target.name
```

## Returns

`void`
