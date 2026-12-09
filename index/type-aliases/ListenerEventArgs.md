[**@drincs/pixi-vn**](../../index.md)

***

[@drincs/pixi-vn](../../modules.md) / [index](../index.md) / ListenerEventArgs

# Type Alias: ListenerEventArgs\<T, Component\>

> **ListenerEventArgs**\<`T`, `Component`\> = \[`...EventEmitter.ArgumentMap<ListenerEvents>[Extract<T, ListenerEventName>]`, `Component`\]

Defined in: [src/canvas/components/ListenerExtension.ts:24](https://github.com/DRincs-Productions/pixi-vn/blob/7defa306ed48369b7d29fdbd5eda5b6241ee2633/src/canvas/components/ListenerExtension.ts#L24)

The arguments received by a `.on(event, fn)` listener: the arguments of the event, followed by the
component that emitted it.

## Type Parameters

### T

`T` *extends* [`ListenerEventName`](ListenerEventName.md)

### Component

`Component`
