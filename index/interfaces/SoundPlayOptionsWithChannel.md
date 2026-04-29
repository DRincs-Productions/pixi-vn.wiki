[**@drincs/pixi-vn**](../../README.md)

***

[@drincs/pixi-vn](../../README.md) / [index](../README.md) / SoundPlayOptionsWithChannel

# Interface: SoundPlayOptionsWithChannel

Defined in: [src/sound/interfaces/SoundOptions.ts:58](https://github.com/DRincs-Productions/pixi-vn/blob/813ff9b73315ac4104347e96283da0282e312af8/src/sound/interfaces/SoundOptions.ts#L58)

## Extends

- [`SoundPlayOptions`](SoundPlayOptions.md)

## Properties

### autostart?

> `optional` **autostart?**: `boolean`

Defined in: node\_modules/tone/build/esm/source/buffer/Player.d.ts:9

#### Inherited from

[`SoundPlayOptions`](SoundPlayOptions.md).[`autostart`](SoundPlayOptions.md#autostart)

***

### channel?

> `optional` **channel?**: `string`

Defined in: [src/sound/interfaces/SoundOptions.ts:64](https://github.com/DRincs-Productions/pixi-vn/blob/813ff9b73315ac4104347e96283da0282e312af8/src/sound/interfaces/SoundOptions.ts#L64)

The alias of the audio channel to play the sound on. If the channel does
not exist it will be created automatically.
Defaults to `SoundManagerInterface.defaultChannelAlias` ("general").

***

### delay?

> `optional` **delay?**: `number`

Defined in: [src/sound/interfaces/SoundOptions.ts:51](https://github.com/DRincs-Productions/pixi-vn/blob/813ff9b73315ac4104347e96283da0282e312af8/src/sound/interfaces/SoundOptions.ts#L51)

The delay in seconds before playback starts. If specified, playback is
scheduled to begin after the delay has elapsed rather than starting
immediately in a paused state.

#### Inherited from

[`SoundPlayOptions`](SoundPlayOptions.md).[`delay`](SoundPlayOptions.md#delay)

***

### elapsed?

> `optional` **elapsed?**: `number`

Defined in: [src/sound/interfaces/SoundOptions.ts:55](https://github.com/DRincs-Productions/pixi-vn/blob/813ff9b73315ac4104347e96283da0282e312af8/src/sound/interfaces/SoundOptions.ts#L55)

The offset in seconds from the start of the sound at which to begin playback.

#### Inherited from

[`SoundPlayOptions`](SoundPlayOptions.md).[`elapsed`](SoundPlayOptions.md#elapsed)

***

### fadeIn?

> `optional` **fadeIn?**: `Time`

Defined in: node\_modules/tone/build/esm/source/buffer/Player.d.ts:13

#### Inherited from

[`SoundPlayOptions`](SoundPlayOptions.md).[`fadeIn`](SoundPlayOptions.md#fadein)

***

### fadeOut?

> `optional` **fadeOut?**: `Time`

Defined in: node\_modules/tone/build/esm/source/buffer/Player.d.ts:14

#### Inherited from

[`SoundPlayOptions`](SoundPlayOptions.md).[`fadeOut`](SoundPlayOptions.md#fadeout)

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

[`SoundPlayOptions`](SoundPlayOptions.md).[`filters`](SoundPlayOptions.md#filters)

***

### loop?

> `optional` **loop?**: `boolean`

Defined in: node\_modules/tone/build/esm/source/buffer/Player.d.ts:8

#### Inherited from

[`SoundPlayOptions`](SoundPlayOptions.md).[`loop`](SoundPlayOptions.md#loop)

***

### loopEnd?

> `optional` **loopEnd?**: `Time`

Defined in: node\_modules/tone/build/esm/source/buffer/Player.d.ts:11

#### Inherited from

[`SoundPlayOptions`](SoundPlayOptions.md).[`loopEnd`](SoundPlayOptions.md#loopend)

***

### loopStart?

> `optional` **loopStart?**: `Time`

Defined in: node\_modules/tone/build/esm/source/buffer/Player.d.ts:10

#### Inherited from

[`SoundPlayOptions`](SoundPlayOptions.md).[`loopStart`](SoundPlayOptions.md#loopstart)

***

### mute?

> `optional` **mute?**: `boolean`

Defined in: node\_modules/tone/build/esm/source/Source.d.ts:10

#### Inherited from

[`SoundPlayOptions`](SoundPlayOptions.md).[`mute`](SoundPlayOptions.md#mute)

***

### ~~muted?~~

> `optional` **muted?**: `boolean`

Defined in: [src/sound/interfaces/SoundOptions.ts:42](https://github.com/DRincs-Productions/pixi-vn/blob/813ff9b73315ac4104347e96283da0282e312af8/src/sound/interfaces/SoundOptions.ts#L42)

#### Deprecated

Use [mute](SoundOptions.md#mute) instead.

#### Inherited from

[`SoundPlayOptions`](SoundPlayOptions.md).[`muted`](SoundPlayOptions.md#muted)

***

### playbackRate?

> `optional` **playbackRate?**: `number`

Defined in: node\_modules/tone/build/esm/source/buffer/Player.d.ts:7

#### Inherited from

[`SoundPlayOptions`](SoundPlayOptions.md).[`playbackRate`](SoundPlayOptions.md#playbackrate)

***

### reverse?

> `optional` **reverse?**: `boolean`

Defined in: node\_modules/tone/build/esm/source/buffer/Player.d.ts:12

#### Inherited from

[`SoundPlayOptions`](SoundPlayOptions.md).[`reverse`](SoundPlayOptions.md#reverse)

***

### ~~speed?~~

> `optional` **speed?**: `number`

Defined in: [src/sound/interfaces/SoundOptions.ts:38](https://github.com/DRincs-Productions/pixi-vn/blob/813ff9b73315ac4104347e96283da0282e312af8/src/sound/interfaces/SoundOptions.ts#L38)

#### Deprecated

Use [playbackRate](SoundOptions.md#playbackrate) instead.

#### Inherited from

[`SoundPlayOptions`](SoundPlayOptions.md).[`speed`](SoundPlayOptions.md#speed)

***

### volume?

> `optional` **volume?**: `number`

Defined in: [src/sound/interfaces/SoundOptions.ts:21](https://github.com/DRincs-Productions/pixi-vn/blob/813ff9b73315ac4104347e96283da0282e312af8/src/sound/interfaces/SoundOptions.ts#L21)

The volume of this sound in the linear range [0, 1], where 0 is silence
and 1 is full volume.  This is converted to decibels internally before
being passed to the Tone.js Player.

#### Inherited from

[`SoundPlayOptions`](SoundPlayOptions.md).[`volume`](SoundPlayOptions.md#volume)
