[**@drincs/pixi-vn**](../../README.md)

***

[@drincs/pixi-vn](../../README.md) / [index](../README.md) / eventDecorator

# Function: eventDecorator()

> **eventDecorator**(`name?`): (`_target`, `propertyKey`, `descriptor`) => `void`

Defined in: [src/canvas/decorators/event-decorator.ts:29](https://github.com/DRincs-Productions/pixi-vn/blob/813ff9b73315ac4104347e96283da0282e312af8/src/canvas/decorators/event-decorator.ts#L29)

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
