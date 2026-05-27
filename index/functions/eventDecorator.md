[**@drincs/pixi-vn**](../../index.md)

***

[@drincs/pixi-vn](../../modules.md) / [index](../index.md) / eventDecorator

# Function: eventDecorator()

> **eventDecorator**(`name?`): (`_target`, `propertyKey`, `descriptor`) => `void`

Defined in: [src/canvas/decorators/event-decorator.ts:29](https://github.com/DRincs-Productions/pixi-vn/blob/6a601da19e06d06e2e0428f9a91b48a739a35ed2/src/canvas/decorators/event-decorator.ts#L29)

Is a decorator that register a event in the game.
Is a required decorator for use the event in the game.
Thanks to this decoration the game has the possibility of updating the events to the latest modification and saving the game.

## Parameters

### name?

`string`

is th identifier of the event, by default is the name of the class

## Returns

(`_target`, `propertyKey`, `descriptor`) => `void`

## Example

```ts
export class Events {
    \@eventDecorator()
    static eventExample(event: FederatedEvent, component: Sprite) {
        // event code here
    }
}

sprite.on("pointerdown", Events.eventExample);
```
