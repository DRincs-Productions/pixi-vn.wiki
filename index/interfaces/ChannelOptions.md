[**@drincs/pixi-vn**](../../index.md)

***

[@drincs/pixi-vn](../../modules.md) / [index](../index.md) / ChannelOptions

# Interface: ChannelOptions

Defined in: [src/sound/interfaces/SoundOptions.ts:59](https://github.com/DRincs-Productions/pixi-vn/blob/7da79ba48b90a23fe0dd76875f4c89389da57bd2/src/sound/interfaces/SoundOptions.ts#L59)

## Extends

- `Pick`\<[`SoundPlayOptions`](SoundPlayOptions.md), `"filters"` \| `"volume"`\>

## Properties

### background?

> `optional` **background?**: `boolean`

Defined in: [src/sound/interfaces/SoundOptions.ts:70](https://github.com/DRincs-Productions/pixi-vn/blob/7da79ba48b90a23fe0dd76875f4c89389da57bd2/src/sound/interfaces/SoundOptions.ts#L70)

Whether this channel is a background channel.
Background channels are special: media playing on them is not stopped
when a scene changes, but continues in the background.

***

### filters?

> `optional` **filters?**: `ToneAudioNode`\<`ToneWithContextOptions`\>[]

Defined in: [src/sound/interfaces/SoundOptions.ts:34](https://github.com/DRincs-Productions/pixi-vn/blob/7da79ba48b90a23fe0dd76875f4c89389da57bd2/src/sound/interfaces/SoundOptions.ts#L34)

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

### muted?

> `optional` **muted?**: `boolean`

Defined in: [src/sound/interfaces/SoundOptions.ts:64](https://github.com/DRincs-Productions/pixi-vn/blob/7da79ba48b90a23fe0dd76875f4c89389da57bd2/src/sound/interfaces/SoundOptions.ts#L64)

Whether the channel starts muted.

#### Default

```ts
false
```

***

### pan?

> `optional` **pan?**: `number`

Defined in: [src/sound/interfaces/SoundOptions.ts:76](https://github.com/DRincs-Productions/pixi-vn/blob/7da79ba48b90a23fe0dd76875f4c89389da57bd2/src/sound/interfaces/SoundOptions.ts#L76)

The stereo pan position for this channel in the range [-1, 1].
-1 is full left, 0 is centre, 1 is full right.
Defaults to 0.

***

### volume?

> `optional` **volume?**: `number`

Defined in: [src/sound/interfaces/SoundOptions.ts:21](https://github.com/DRincs-Productions/pixi-vn/blob/7da79ba48b90a23fe0dd76875f4c89389da57bd2/src/sound/interfaces/SoundOptions.ts#L21)

The volume of this sound in the linear range [0, 1], where 0 is silence
and 1 is full volume.  This is converted to decibels internally before
being passed to the Tone.js Player.

#### Inherited from

[`SoundOptions`](SoundOptions.md).[`volume`](SoundOptions.md#volume)
