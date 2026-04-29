[**@drincs/pixi-vn**](../../README.md)

***

[@drincs/pixi-vn](../../README.md) / [pixi-js](../README.md) / ParticleOptions

# Type Alias: ParticleOptions

> **ParticleOptions** = `Omit`\<`Partial`\<[`IParticle`](../interfaces/IParticle.md)\>, `"color"`\> & `object`

Defined in: node\_modules/pixi.js/lib/scene/particle-container/shared/Particle.d.ts:110

Configuration options for creating a new particle. All properties except texture are optional
and will use default values if not specified.

## Type Declaration

### alpha?

> `optional` **alpha?**: `number`

The alpha transparency (0-1)

### texture

> **texture**: [`Texture`](../classes/Texture.md)

The texture used to render this particle

### tint?

> `optional` **tint?**: [`ColorSource`](ColorSource.md)

The tint color as a hex number or CSS color string

## Example

```ts
// Create a basic red particle
const particle = new Particle({
    texture: Texture.from('particle.png'),
    tint: 0xff0000,
    alpha: 0.8
});

// Create a scaled and rotated particle
const rotatedParticle = new Particle({
    texture: Texture.from('star.png'),
    x: 100,
    y: 100,
    scaleX: 2,
    scaleY: 2,
    rotation: Math.PI / 4,
    anchorX: 0.5,
    anchorY: 0.5
});

// Use color strings for tint
const coloredParticle = new Particle({
    texture: Texture.from('circle.png'),
    tint: '#ff00ff',     // Magenta
    alpha: 0.5,          // Half transparent
    x: 200,
    y: 200
});
```

## See

 - [Particle](../classes/Particle.md) For the particle implementation
 - [IParticle](../interfaces/IParticle.md) For the full particle interface

## Standard

## Standard
