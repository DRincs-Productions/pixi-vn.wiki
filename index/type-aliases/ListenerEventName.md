[**@drincs/pixi-vn**](../../index.md)

***

[@drincs/pixi-vn](../../modules.md) / [index](../index.md) / ListenerEventName

# Type Alias: ListenerEventName

> **ListenerEventName** = keyof `ContainerEvents`\<`ContainerChild`\> \| keyof `CustomEvents`

Defined in: [src/canvas/components/ListenerExtension.ts:18](https://github.com/DRincs-Productions/pixi-vn/blob/d99cdb87a9bb921e115ab5e0622111e850dd9484/src/canvas/components/ListenerExtension.ts#L18)

An event name accepted by `.on(...)`: a PixiJS container event (e.g. `"pointerdown"`) or any custom
string/symbol event.
