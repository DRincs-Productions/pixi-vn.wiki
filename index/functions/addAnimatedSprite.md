[**@drincs/pixi-vn**](../../index.md)

***

[@drincs/pixi-vn](../../modules.md) / [index](../index.md) / addAnimatedSprite

# Function: addAnimatedSprite()

## Call Signature

> **addAnimatedSprite**(`alias`, `options?`): [`AnimatedSprite`](../classes/AnimatedSprite.md)

Defined in: [src/canvas/functions/animated-sprite-utility.ts:77](https://github.com/DRincs-Productions/pixi-vn/blob/b450af27061cfdc46ff9f240d5c5b0f6bbcd6ee0/src/canvas/functions/animated-sprite-utility.ts#L77)

Add an animated sprite in the canvas, using `alias` as the spritesheet alias. The frames are not loaded: use [AnimatedSprite.load](../classes/AnimatedSprite.md#load).

### Parameters

#### alias

`string`

The unique alias of the component, also used as the alias of the spritesheet (it must be registered in the asset cache or manifest).

#### options?

[`AnimatedSpriteOptions`](../interfaces/AnimatedSpriteOptions.md)

The options of the animated sprite.

### Returns

[`AnimatedSprite`](../classes/AnimatedSprite.md)

This function returns an [AnimatedSprite](../classes/AnimatedSprite.md) that you can use to manipulate the component.

### Throws

when `alias` is not registered in the asset cache.

### Example

```ts
Assets.add({ alias: "fighter", src: "https://pixijs.com/assets/spritesheet/fighter.json" });
const fighter = addAnimatedSprite("fighter", { align: 0.5, animationSpeed: 0.4 });
await fighter.load();
```

## Call Signature

> **addAnimatedSprite**(`alias`, `source?`, `options?`): [`AnimatedSprite`](../classes/AnimatedSprite.md)

Defined in: [src/canvas/functions/animated-sprite-utility.ts:98](https://github.com/DRincs-Productions/pixi-vn/blob/b450af27061cfdc46ff9f240d5c5b0f6bbcd6ee0/src/canvas/functions/animated-sprite-utility.ts#L98)

Add an animated sprite in the canvas.
Is the same that [showAnimatedSprite](showAnimatedSprite.md), but the frames are not loaded.
If you want to show the animated sprite, then you need to use the function [AnimatedSprite.load](../classes/AnimatedSprite.md#load).

### Parameters

#### alias

`string`

The unique alias of the animated sprite. You can use this alias to refer to this component.

#### source?

`string` \| [`AnimatedSpriteSource`](../interfaces/AnimatedSpriteSource.md)

The frames of the animation: the alias/URL of a spritesheet, or an [AnimatedSpriteSource](../interfaces/AnimatedSpriteSource.md).
If you don't provide it, or it has no `spritesheet` and no `frames` (e.g. `{ animation: "walk" }`), the alias is used as the spritesheet alias.

#### options?

[`AnimatedSpriteOptions`](../interfaces/AnimatedSpriteOptions.md)

The options of the animated sprite.

### Returns

[`AnimatedSprite`](../classes/AnimatedSprite.md)

This function returns an [AnimatedSprite](../classes/AnimatedSprite.md) that you can use to manipulate the component.

### Throws

when `source` is not provided and `alias` is not registered in the asset cache.

### Example

```ts
Assets.add({ alias: "fighter", src: "https://pixijs.com/assets/spritesheet/fighter.json" });

// a different alias for the component: (alias, spritesheetAlias, options)
const myFighter = addAnimatedSprite("myFighter", "fighter", { loop: true });
await myFighter.load();
myFighter.play();
```
