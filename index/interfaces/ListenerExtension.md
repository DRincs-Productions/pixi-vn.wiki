[**@drincs/pixi-vn**](../../index.md)

***

[@drincs/pixi-vn](../../modules.md) / [index](../index.md) / ListenerExtension

# Interface: ListenerExtension

Defined in: [src/canvas/components/ListenerExtension.ts:13](https://github.com/DRincs-Productions/pixi-vn/blob/75114a0ff5238663903fe7419b4b6c9f5c3e3e41/src/canvas/components/ListenerExtension.ts#L13)

## Properties

### on

> **on**: \<`T`\>(`event`, `fn`, `context?`) => `this`

Defined in: [src/canvas/components/ListenerExtension.ts:28](https://github.com/DRincs-Productions/pixi-vn/blob/75114a0ff5238663903fe7419b4b6c9f5c3e3e41/src/canvas/components/ListenerExtension.ts#L28)

Add a listener for a given event.

Add a listener for a given event.

#### Type Parameters

##### T

`T` *extends* keyof ContainerEvents\<ContainerChild\> \| keyof AnyEvent

#### Parameters

##### event

`T`

##### fn

(...`args`) => `void`

##### context?

`any`

#### Returns

`this`

#### Example

```ts
export class Events {
    \@eventDecorator()
    static eventExample(event: FederatedEvent, component: Sprite) {
        // event code here
    }
}

sprite.on("pointerdown", Events.eventExample);
```

***

### onEventsHandlers

> `readonly` **onEventsHandlers**: [`OnEventsHandlers`](OnEventsHandlers.md)

Defined in: [src/canvas/components/ListenerExtension.ts:29](https://github.com/DRincs-Productions/pixi-vn/blob/75114a0ff5238663903fe7419b4b6c9f5c3e3e41/src/canvas/components/ListenerExtension.ts#L29)
