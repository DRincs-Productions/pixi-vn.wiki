[**@drincs/pixi-vn**](../../README.md)

***

[@drincs/pixi-vn](../../README.md) / [index](../README.md) / ChannelOptions

# Interface: ChannelOptions

Defined in: [src/sound/interfaces/SoundOptions.ts:67](https://github.com/DRincs-Productions/pixi-vn/blob/813ff9b73315ac4104347e96283da0282e312af8/src/sound/interfaces/SoundOptions.ts#L67)

## Extends

- `Pick`\<[`SoundPlayOptions`](SoundPlayOptions.md), `"filters"` \| `"muted"` \| `"volume"`\>

## Properties

### background?

> `optional` **background?**: `boolean`

Defined in: [src/sound/interfaces/SoundOptions.ts:73](https://github.com/DRincs-Productions/pixi-vn/blob/813ff9b73315ac4104347e96283da0282e312af8/src/sound/interfaces/SoundOptions.ts#L73)

Whether this channel is a background channel.
Background channels are special: media playing on them is not stopped
when a scene changes, but continues in the background.

***

### filters?

> `optional` **filters?**: `ToneAudioNode`\<`ToneWithContextOptions`\>[]

Defined in: [src/sound/interfaces/SoundOptions.ts:34](https://github.com/DRincs-Productions/pixi-vn/blob/813ff9b73315ac4104347e96283da0282e312af8/src/sound/interfaces/SoundOptions.ts#L34)

A collection of audio filters/effects to apply to this sound.

Install "tone" for the full list of available filters.

#### Example

```ts
import * as Tone from "tone";

const filters = [new Tone.FeedbackDelay("8n", 0.5)];
```

#### Inherited from

[`SoundOptions`](SoundOptions.md).[`filters`](SoundOptions.md#filters)

***

### ~~muted?~~

> `optional` **muted?**: `boolean`

Defined in: [src/sound/interfaces/SoundOptions.ts:42](https://github.com/DRincs-Productions/pixi-vn/blob/813ff9b73315ac4104347e96283da0282e312af8/src/sound/interfaces/SoundOptions.ts#L42)

#### Deprecated

Use [mute](SoundOptions.md#mute) instead.

#### Inherited from

[`SoundOptions`](SoundOptions.md).[`muted`](SoundOptions.md#muted)

***

### pan?

> `optional` **pan?**: `number`

Defined in: [src/sound/interfaces/SoundOptions.ts:79](https://github.com/DRincs-Productions/pixi-vn/blob/813ff9b73315ac4104347e96283da0282e312af8/src/sound/interfaces/SoundOptions.ts#L79)

The stereo pan position for this channel in the range [-1, 1].
-1 is full left, 0 is centre, 1 is full right.
Defaults to 0.

***

### volume?

> `optional` **volume?**: `number`

Defined in: [src/sound/interfaces/SoundOptions.ts:21](https://github.com/DRincs-Productions/pixi-vn/blob/813ff9b73315ac4104347e96283da0282e312af8/src/sound/interfaces/SoundOptions.ts#L21)

The volume of this sound in the linear range [0, 1], where 0 is silence
and 1 is full volume.  This is converted to decibels internally before
being passed to the Tone.js Player.

#### Inherited from

[`SoundOptions`](SoundOptions.md).[`volume`](SoundOptions.md#volume)
