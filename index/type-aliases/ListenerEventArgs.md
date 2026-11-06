[**@drincs/pixi-vn**](../../index.md)

***

[@drincs/pixi-vn](../../modules.md) / [index](../index.md) / ListenerEventArgs

# Type Alias: ListenerEventArgs\<T, Component\>

> **ListenerEventArgs**\<`T`, `Component`\> = \[`...EventEmitter.ArgumentMap<ListenerEvents>[Extract<T, ListenerEventName>]`, `Component`\]

Defined in: [src/canvas/components/ListenerExtension.ts:24](https://github.com/DRincs-Productions/pixi-vn/blob/d7b854d024f3df63f515d6ad32d0bc1299f921ae/src/canvas/components/ListenerExtension.ts#L24)

The arguments received by a `.on(event, fn)` listener: the arguments of the event, followed by the
component that emitted it.

## Type Parameters

### T

`T` *extends* [`ListenerEventName`](ListenerEventName.md)

### Component

`Component`
