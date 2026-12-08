[**@drincs/pixi-vn**](../../index.md)

***

[@drincs/pixi-vn](../../modules.md) / [index](../index.md) / SoundOptions

# Interface: SoundOptions

Defined in: [src/sound/interfaces/SoundOptions.ts:3](https://github.com/DRincs-Productions/pixi-vn/blob/d99cdb87a9bb921e115ab5e0622111e850dd9484/src/sound/interfaces/SoundOptions.ts#L3)

## Extends

- `Pick`\<`Partial`\<`PlayerOptions`\>, `"loop"` \| `"autostart"` \| `"fadeIn"` \| `"fadeOut"` \| `"mute"` \| `"loopEnd"` \| `"loopStart"` \| `"reverse"` \| `"playbackRate"`\>

## Extended by

- [`SoundPlayOptions`](SoundPlayOptions.md)

## Properties

### autostart?

> `optional` **autostart?**: `boolean`

Defined in: node\_modules/.bun/tone@15.1.22/node\_modules/tone/build/esm/source/buffer/Player.d.ts:9

#### Inherited from

`Pick.autostart`

***

### fadeIn?

> `optional` **fadeIn?**: `Time`

Defined in: node\_modules/.bun/tone@15.1.22/node\_modules/tone/build/esm/source/buffer/Player.d.ts:13

#### Inherited from

`Pick.fadeIn`

***

### fadeOut?

> `optional` **fadeOut?**: `Time`

Defined in: node\_modules/.bun/tone@15.1.22/node\_modules/tone/build/esm/source/buffer/Player.d.ts:14

#### Inherited from

`Pick.fadeOut`

***

### filters?

> `optional` **filters?**: `ToneAudioNode`\<`ToneWithContextOptions`\>[]

Defined in: [src/sound/interfaces/SoundOptions.ts:34](https://github.com/DRincs-Productions/pixi-vn/blob/d99cdb87a9bb921e115ab5e0622111e850dd9484/src/sound/interfaces/SoundOptions.ts#L34)

A collection of audio filters/effects to apply to this sound.

Install "tone" for the full list of available filters.

#### Example

```ts
import * as Tone from "tone";

const filters = [new Tone.FeedbackDelay("8n", 0.5)];
```

***

### loop?

> `optional` **loop?**: `boolean`

Defined in: node\_modules/.bun/tone@15.1.22/node\_modules/tone/build/esm/source/buffer/Player.d.ts:8

#### Inherited from

`Pick.loop`

***

### loopEnd?

> `optional` **loopEnd?**: `Time`

Defined in: node\_modules/.bun/tone@15.1.22/node\_modules/tone/build/esm/source/buffer/Player.d.ts:11

#### Inherited from

`Pick.loopEnd`

***

### loopStart?

> `optional` **loopStart?**: `Time`

Defined in: node\_modules/.bun/tone@15.1.22/node\_modules/tone/build/esm/source/buffer/Player.d.ts:10

#### Inherited from

`Pick.loopStart`

***

### mute?

> `optional` **mute?**: `boolean`

Defined in: node\_modules/.bun/tone@15.1.22/node\_modules/tone/build/esm/source/Source.d.ts:10

#### Inherited from

`Pick.mute`

***

### playbackRate?

> `optional` **playbackRate?**: `number`

Defined in: node\_modules/.bun/tone@15.1.22/node\_modules/tone/build/esm/source/buffer/Player.d.ts:7

#### Inherited from

`Pick.playbackRate`

***

### reverse?

> `optional` **reverse?**: `boolean`

Defined in: node\_modules/.bun/tone@15.1.22/node\_modules/tone/build/esm/source/buffer/Player.d.ts:12

#### Inherited from

`Pick.reverse`

***

### volume?

> `optional` **volume?**: `number`

Defined in: [src/sound/interfaces/SoundOptions.ts:21](https://github.com/DRincs-Productions/pixi-vn/blob/d99cdb87a9bb921e115ab5e0622111e850dd9484/src/sound/interfaces/SoundOptions.ts#L21)

The volume of this sound in the linear range [0, 1], where 0 is silence
and 1 is full volume.  This is converted to decibels internally before
being passed to the Tone.js Player.
