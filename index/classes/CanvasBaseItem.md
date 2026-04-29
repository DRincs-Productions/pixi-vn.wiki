[**@drincs/pixi-vn**](../../README.md)

***

[@drincs/pixi-vn](../../README.md) / [index](../README.md) / CanvasBaseItem

# Class: CanvasBaseItem\<T2\>

Defined in: [src/canvas/classes/CanvasBaseItem.ts:31](https://github.com/DRincs-Productions/pixi-vn/blob/813ff9b73315ac4104347e96283da0282e312af8/src/canvas/classes/CanvasBaseItem.ts#L31)

This class is used to create a canvas element to add into a Pixi Application.
You can use [()](../interfaces/CanvasManagerInterface.md#add) to add this element into the application.
This class should be implemented and the memory method should be overridden.
You must use the [canvasComponentDecorator](../namespaces/RegisteredCanvasComponents/README.md) to register the canvas in the game.
In Ren'Py is a displayable.

## Example

```typescript
const CANVAS_EXAMPLE_ID = "CanvasExample";

\@canvasComponentDecorator({
    name: CANVAS_EXAMPLE_ID,
})
export class CanvasExample extends Container implements CanvasBaseItem<Memory> {
    get memory(): Memory {
        return {
            pixivnId: CANVAS_EXAMPLE_ID,
            // ... other properties
        }
    }
    async setMemory(value: Memory) {
        // ... set other properties
    }
}
```

## Extended by

- [`CanvasBaseInterface`](../interfaces/CanvasBaseInterface.md)

## Type Parameters

### T2

`T2` *extends* [`CanvasBaseItemMemory`](../interfaces/CanvasBaseItemMemory.md)

## Constructors

### Constructor

> **new CanvasBaseItem**\<`T2`\>(...`_options`): `CanvasBaseItem`\<`T2`\>

Defined in: [src/canvas/classes/CanvasBaseItem.ts:32](https://github.com/DRincs-Productions/pixi-vn/blob/813ff9b73315ac4104347e96283da0282e312af8/src/canvas/classes/CanvasBaseItem.ts#L32)

#### Parameters

##### \_options

...`any`

#### Returns

`CanvasBaseItem`\<`T2`\>

## Properties

### pixivnId

> **pixivnId**: `string` = `"canvas_element_id_not_set"`

Defined in: [src/canvas/classes/CanvasBaseItem.ts:56](https://github.com/DRincs-Productions/pixi-vn/blob/813ff9b73315ac4104347e96283da0282e312af8/src/canvas/classes/CanvasBaseItem.ts#L56)

Get the id of the canvas element. This variable is used in the system to get the canvas element by id

## Accessors

### memory

#### Get Signature

> **get** **memory**(): `T2`

Defined in: [src/canvas/classes/CanvasBaseItem.ts:37](https://github.com/DRincs-Productions/pixi-vn/blob/813ff9b73315ac4104347e96283da0282e312af8/src/canvas/classes/CanvasBaseItem.ts#L37)

This method return the memory of the canvas element.

##### Throws

when the method is not overridden in the subclass.

##### Returns

`T2`

## Methods

### setMemory()

> **setMemory**(`_value`): `void` \| `Promise`\<`void`\>

Defined in: [src/canvas/classes/CanvasBaseItem.ts:47](https://github.com/DRincs-Productions/pixi-vn/blob/813ff9b73315ac4104347e96283da0282e312af8/src/canvas/classes/CanvasBaseItem.ts#L47)

This method set the memory of the canvas element.

#### Parameters

##### \_value

`T2`

#### Returns

`void` \| `Promise`\<`void`\>

#### Throws

when the method is not overridden in the subclass.
