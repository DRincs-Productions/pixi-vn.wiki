[**@drincs/pixi-vn**](../../index.md)

***

[@drincs/pixi-vn](../../modules.md) / [index](../index.md) / CanvasBaseItemMemory

# Interface: CanvasBaseItemMemory

Defined in: [src/canvas/interfaces/memory/CanvasBaseItemMemory.ts:6](https://github.com/DRincs-Productions/pixi-vn/blob/8bb15995b7982f1cefd8ccc6784671108b512ddf/src/canvas/interfaces/memory/CanvasBaseItemMemory.ts#L6)

Interface for the canvas base memory

## Extended by

- [`ContainerMemory`](ContainerMemory.md)
- [`SpriteBaseMemory`](SpriteBaseMemory.md)
- [`TextMemory`](TextMemory.md)

## Properties

### index?

> `optional` **index?**: `number`

Defined in: [src/canvas/interfaces/memory/CanvasBaseItemMemory.ts:11](https://github.com/DRincs-Productions/pixi-vn/blob/8bb15995b7982f1cefd8ccc6784671108b512ddf/src/canvas/interfaces/memory/CanvasBaseItemMemory.ts#L11)

The index of the container in its parent, if it has one

***

### label?

> `optional` **label?**: `string`

Defined in: [src/canvas/interfaces/memory/CanvasBaseItemMemory.ts:16](https://github.com/DRincs-Productions/pixi-vn/blob/8bb15995b7982f1cefd8ccc6784671108b512ddf/src/canvas/interfaces/memory/CanvasBaseItemMemory.ts#L16)

***

### parentLabel?

> `optional` **parentLabel?**: `string`

Defined in: [src/canvas/interfaces/memory/CanvasBaseItemMemory.ts:15](https://github.com/DRincs-Productions/pixi-vn/blob/8bb15995b7982f1cefd8ccc6784671108b512ddf/src/canvas/interfaces/memory/CanvasBaseItemMemory.ts#L15)

The label of the parent container, if it has one

***

### pixivnFilters?

> `optional` **pixivnFilters?**: `FilterMemory`[]

Defined in: [src/canvas/interfaces/memory/CanvasBaseItemMemory.ts:25](https://github.com/DRincs-Productions/pixi-vn/blob/8bb15995b7982f1cefd8ccc6784671108b512ddf/src/canvas/interfaces/memory/CanvasBaseItemMemory.ts#L25)

The filters applied to this element, if any - kept separate from the real, live `Filter[]`
`.filters` (inherited from the PixiJS options types this memory interface also extends) since a
memory object is serialized data, not construction options. Only filters registered with
filterDecorator/RegisteredFilters can be saved - any other `Filter` instance found
on `.filters` is skipped (with a warning) when exporting.

***

### pixivnId

> **pixivnId**: `string`

Defined in: [src/canvas/interfaces/memory/CanvasBaseItemMemory.ts:7](https://github.com/DRincs-Productions/pixi-vn/blob/8bb15995b7982f1cefd8ccc6784671108b512ddf/src/canvas/interfaces/memory/CanvasBaseItemMemory.ts#L7)

***

### zIndex?

> `optional` **zIndex?**: `number`

Defined in: [src/canvas/interfaces/memory/CanvasBaseItemMemory.ts:17](https://github.com/DRincs-Productions/pixi-vn/blob/8bb15995b7982f1cefd8ccc6784671108b512ddf/src/canvas/interfaces/memory/CanvasBaseItemMemory.ts#L17)
