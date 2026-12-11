[**@drincs/pixi-vn**](../../../../index.md)

***

[@drincs/pixi-vn](../../../../modules.md) / [index](../../../index.md) / [Game](../index.md) / addOnClear

# Function: addOnClear()

> **addOnClear**(`handler`): () => `void`

Defined in: [src/index.ts:327](https://github.com/DRincs-Productions/pixi-vn/blob/e728006e6cc5b0b9f8f48ad09ad77827e9f650c5/src/index.ts#L327)

Register a handler that runs every time [clear](clear.md) resets the game, including when a new
game begins with [start](start.md). Use it to reset state that your game or an external library
keeps outside Pixi'VN's modules. Handlers are synchronous and run in registration order,
after the built-in modules have been cleared; an error thrown by a handler is propagated to
the [clear](clear.md) caller.

[restoreGameState](restoreGameState.md) does not call [clear](clear.md): reset or replace that state in an
[addOnRestoreGameState](addOnRestoreGameState.md) handler.

## Parameters

### handler

[`OnClearHandler`](../../../type-aliases/OnClearHandler.md)

The handler to register.

## Returns

A function that removes the handler (same as [removeOnClear](removeOnClear.md)).

() => `void`

## Example

```ts
Game.addOnClear(() => {
    myLibrary.reset();
});
```
