[**@drincs/pixi-vn**](../../index.md)

***

[@drincs/pixi-vn](../../modules.md) / [index](../index.md) / canvasComponentDecorator

# Function: canvasComponentDecorator()

> **canvasComponentDecorator**\<`M`, `T`\>(`options?`): (`target`) => `void`

Defined in: [src/canvas/decorators/canvas-element-decorator.ts:53](https://github.com/DRincs-Productions/pixi-vn/blob/75114a0ff5238663903fe7419b4b6c9f5c3e3e41/src/canvas/decorators/canvas-element-decorator.ts#L53)

Is a decorator that register a canvas component in the game.

## Type Parameters

### M

`M` *extends* [`CanvasBaseItemMemory`](../interfaces/CanvasBaseItemMemory.md)

### T

`T` *extends* *typeof* [`CanvasBaseItem`](../classes/CanvasBaseItem.md)

## Parameters

### options?

Options for the canvas component.

#### copyProperty?

(`component`, `memory`) => `void` \| `Promise`\<`void`\>

Function to copy the properties of the canvas component. This function is used when to copy the properties of the canvas component into another instance of the same canvas component.
This function is used into [canvas.copyCanvasElementProperty](../interfaces/CanvasManagerInterface.md#copycanvaselementproperty) to copy the properties of the canvas component.

#### getInstance?

(`canvasClass`, `memory`) => [`CanvasBaseItem`](../classes/CanvasBaseItem.md)\<`M`\> \| `Promise`\<[`CanvasBaseItem`](../classes/CanvasBaseItem.md)\<`M`\>\>

Function to get the instance of the canvas component. If not set, it will use the default constructor of the class.
This function is used into [canvas.restore](../interfaces/CanvasManagerInterface.md#restore) to restore the canvas.

#### name?

`string`

The id used by Pixi’VN to refer to this class (must be unique). If you don't pass the id, the class name will be used as the id.

**Default**

```ts
target.name
```

## Returns

(`target`) => `void`

## Example

```ts title="canvas/components/AlienTinting.ts"
const ALIEN_TINTING_TEST_ID = "AlienTintingTest";
@canvasComponentDecorator({
    name: ALIEN_TINTING_TEST_ID,
})
class AlienTintingTest extends Sprite<IAlienTintingMemory> {
    readonly pixivnId: string = CANVAS_SPINE_ID;
    override get memory() {
        // ...
    }
    override async setMemory(memory: IAlienTintingMemory) {
        // ...
    }
    // ...
}
```
