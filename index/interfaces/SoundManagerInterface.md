[**@drincs/pixi-vn**](../../index.md)

***

[@drincs/pixi-vn](../../modules.md) / [index](../index.md) / SoundManagerInterface

# Interface: SoundManagerInterface

Defined in: [src/sound/interfaces/SoundManagerInterface.ts:7](https://github.com/DRincs-Productions/pixi-vn/blob/7defa306ed48369b7d29fdbd5eda5b6241ee2633/src/sound/interfaces/SoundManagerInterface.ts#L7)

## Properties

### channels

> `readonly` **channels**: [`SoundChannelsInterface`](SoundChannelsInterface.md)

Defined in: [src/sound/interfaces/SoundManagerInterface.ts:87](https://github.com/DRincs-Productions/pixi-vn/blob/7defa306ed48369b7d29fdbd5eda5b6241ee2633/src/sound/interfaces/SoundManagerInterface.ts#L87)

Namespace for operations on audio channels.

***

### defaultChannelAlias

> **defaultChannelAlias**: `string`

Defined in: [src/sound/interfaces/SoundManagerInterface.ts:15](https://github.com/DRincs-Productions/pixi-vn/blob/7defa306ed48369b7d29fdbd5eda5b6241ee2633/src/sound/interfaces/SoundManagerInterface.ts#L15)

The default channel alias used when playing a sound without specifying a
channel. Defaults to `"general"`.

***

### muted

> `readonly` **muted**: `boolean`

Defined in: [src/sound/interfaces/SoundManagerInterface.ts:58](https://github.com/DRincs-Productions/pixi-vn/blob/7defa306ed48369b7d29fdbd5eda5b6241ee2633/src/sound/interfaces/SoundManagerInterface.ts#L58)

Whether all sounds are currently muted. Note that individual channels or media instances may still be muted or unmuted; this is just the global master mute state.

***

### unsaved

> `readonly` **unsaved**: [`SoundUnsavedInterface`](SoundUnsavedInterface.md)

Defined in: [src/sound/interfaces/SoundManagerInterface.ts:72](https://github.com/DRincs-Productions/pixi-vn/blob/7defa306ed48369b7d29fdbd5eda5b6241ee2633/src/sound/interfaces/SoundManagerInterface.ts#L72)

Namespace for operations on unsaved / transient playback state (not tracked in save/export state).

***

### volumeAll

> **volumeAll**: `number`

Defined in: [src/sound/interfaces/SoundManagerInterface.ts:9](https://github.com/DRincs-Productions/pixi-vn/blob/7defa306ed48369b7d29fdbd5eda5b6241ee2633/src/sound/interfaces/SoundManagerInterface.ts#L9)

Master volume in the range [0, 1].

## Methods

### backgroundLoad()

> **backgroundLoad**(...`alias`): `Promise`\<`void`\>

Defined in: [src/sound/interfaces/SoundManagerInterface.ts:77](https://github.com/DRincs-Productions/pixi-vn/blob/7defa306ed48369b7d29fdbd5eda5b6241ee2633/src/sound/interfaces/SoundManagerInterface.ts#L77)

Trigger background loading of one or more sound assets.

#### Parameters

##### alias

...`string`[]

#### Returns

`Promise`\<`void`\>

***

### backgroundLoadBundle()

> **backgroundLoadBundle**(`alias`): `Promise`\<`void`\>

Defined in: [src/sound/interfaces/SoundManagerInterface.ts:79](https://github.com/DRincs-Productions/pixi-vn/blob/7defa306ed48369b7d29fdbd5eda5b6241ee2633/src/sound/interfaces/SoundManagerInterface.ts#L79)

Trigger background loading of a sound bundle.

#### Parameters

##### alias

`string`

#### Returns

`Promise`\<`void`\>

***

### clear()

> **clear**(): `void`

Defined in: [src/sound/interfaces/SoundManagerInterface.ts:82](https://github.com/DRincs-Productions/pixi-vn/blob/7defa306ed48369b7d29fdbd5eda5b6241ee2633/src/sound/interfaces/SoundManagerInterface.ts#L82)

Stop all sounds and clear internal state.

#### Returns

`void`

***

### duration()

> **duration**(`alias`): `number`

Defined in: [src/sound/interfaces/SoundManagerInterface.ts:51](https://github.com/DRincs-Productions/pixi-vn/blob/7defa306ed48369b7d29fdbd5eda5b6241ee2633/src/sound/interfaces/SoundManagerInterface.ts#L51)

Duration in seconds of the loaded sound with the given alias.

#### Parameters

##### alias

`string`

#### Returns

`number`

***

### export()

> **export**(): [`SoundGameState`](SoundGameState.md)

Defined in: [src/sound/interfaces/SoundManagerInterface.ts:92](https://github.com/DRincs-Productions/pixi-vn/blob/7defa306ed48369b7d29fdbd5eda5b6241ee2633/src/sound/interfaces/SoundManagerInterface.ts#L92)

Export the current sound state, including currently playing sounds and their options, for saving or debugging purposes. This is not guaranteed to be stable across versions and may contain implementation details; it is not intended for use in general application code.

#### Returns

[`SoundGameState`](SoundGameState.md)

***

### find()

> **find**(`alias`): [`MediaInterface`](MediaInterface.md) \| `undefined`

Defined in: [src/sound/interfaces/SoundManagerInterface.ts:33](https://github.com/DRincs-Productions/pixi-vn/blob/7defa306ed48369b7d29fdbd5eda5b6241ee2633/src/sound/interfaces/SoundManagerInterface.ts#L33)

Find a tracked media instance by alias.

#### Parameters

##### alias

`string`

#### Returns

[`MediaInterface`](MediaInterface.md) \| `undefined`

***

### load()

> **load**(...`alias`): `Promise`\<`void`\>

Defined in: [src/sound/interfaces/SoundManagerInterface.ts:75](https://github.com/DRincs-Productions/pixi-vn/blob/7defa306ed48369b7d29fdbd5eda5b6241ee2633/src/sound/interfaces/SoundManagerInterface.ts#L75)

Load one or more sound assets.

#### Parameters

##### alias

...`string`[]

#### Returns

`Promise`\<`void`\>

***

### muteAll()

> **muteAll**(): `this`

Defined in: [src/sound/interfaces/SoundManagerInterface.ts:60](https://github.com/DRincs-Productions/pixi-vn/blob/7defa306ed48369b7d29fdbd5eda5b6241ee2633/src/sound/interfaces/SoundManagerInterface.ts#L60)

Mute all sounds.

#### Returns

`this`

***

### pause()

> **pause**(`alias`): [`MediaInterface`](MediaInterface.md) \| `undefined`

Defined in: [src/sound/interfaces/SoundManagerInterface.ts:43](https://github.com/DRincs-Productions/pixi-vn/blob/7defa306ed48369b7d29fdbd5eda5b6241ee2633/src/sound/interfaces/SoundManagerInterface.ts#L43)

Pause a tracked media instance.

#### Parameters

##### alias

`string`

#### Returns

[`MediaInterface`](MediaInterface.md) \| `undefined`

***

### pauseAll()

> **pauseAll**(): `this`

Defined in: [src/sound/interfaces/SoundManagerInterface.ts:66](https://github.com/DRincs-Productions/pixi-vn/blob/7defa306ed48369b7d29fdbd5eda5b6241ee2633/src/sound/interfaces/SoundManagerInterface.ts#L66)

Pause all sounds.

#### Returns

`this`

***

### play()

#### Call Signature

> **play**(`alias`, `options?`): `Promise`\<[`MediaInterface`](MediaInterface.md)\>

Defined in: [src/sound/interfaces/SoundManagerInterface.ts:23](https://github.com/DRincs-Productions/pixi-vn/blob/7defa306ed48369b7d29fdbd5eda5b6241ee2633/src/sound/interfaces/SoundManagerInterface.ts#L23)

Plays a sound.

##### Parameters

###### alias

`string`

The media and sound (asset) alias reference.

###### options?

[`SoundPlayOptionsWithChannel`](SoundPlayOptionsWithChannel.md)

The options.

##### Returns

`Promise`\<[`MediaInterface`](MediaInterface.md)\>

The media instance (resolves immediately if already loaded).

#### Call Signature

> **play**(`mediaAlias`, `soundAlias`, `options?`): `Promise`\<[`MediaInterface`](MediaInterface.md)\>

Defined in: [src/sound/interfaces/SoundManagerInterface.ts:24](https://github.com/DRincs-Productions/pixi-vn/blob/7defa306ed48369b7d29fdbd5eda5b6241ee2633/src/sound/interfaces/SoundManagerInterface.ts#L24)

##### Parameters

###### mediaAlias

`string`

###### soundAlias

`string`

###### options?

[`SoundPlayOptionsWithChannel`](SoundPlayOptionsWithChannel.md)

##### Returns

`Promise`\<[`MediaInterface`](MediaInterface.md)\>

***

### restore()

> **restore**(`data`): `Promise`\<`void`\>

Defined in: [src/sound/interfaces/SoundManagerInterface.ts:96](https://github.com/DRincs-Productions/pixi-vn/blob/7defa306ed48369b7d29fdbd5eda5b6241ee2633/src/sound/interfaces/SoundManagerInterface.ts#L96)

Restore a sound state exported by [export](#export). This will stop any currently playing sounds and replace them with the sounds specified in the exported state. This is not guaranteed to be stable across versions and may contain implementation details; it is not intended for use in general application code.

#### Parameters

##### data

`object`

#### Returns

`Promise`\<`void`\>

***

### resume()

> **resume**(`alias`): [`MediaInterface`](MediaInterface.md) \| `undefined`

Defined in: [src/sound/interfaces/SoundManagerInterface.ts:48](https://github.com/DRincs-Productions/pixi-vn/blob/7defa306ed48369b7d29fdbd5eda5b6241ee2633/src/sound/interfaces/SoundManagerInterface.ts#L48)

Resume a paused media instance.

#### Parameters

##### alias

`string`

#### Returns

[`MediaInterface`](MediaInterface.md) \| `undefined`

***

### resumeAll()

> **resumeAll**(): `this`

Defined in: [src/sound/interfaces/SoundManagerInterface.ts:68](https://github.com/DRincs-Productions/pixi-vn/blob/7defa306ed48369b7d29fdbd5eda5b6241ee2633/src/sound/interfaces/SoundManagerInterface.ts#L68)

Resume all sounds.

#### Returns

`this`

***

### stop()

> **stop**(`alias`): `void`

Defined in: [src/sound/interfaces/SoundManagerInterface.ts:38](https://github.com/DRincs-Productions/pixi-vn/blob/7defa306ed48369b7d29fdbd5eda5b6241ee2633/src/sound/interfaces/SoundManagerInterface.ts#L38)

Stop a tracked media instance and remove it from the manager.

#### Parameters

##### alias

`string`

#### Returns

`void`

***

### stopAll()

> **stopAll**(): `this`

Defined in: [src/sound/interfaces/SoundManagerInterface.ts:64](https://github.com/DRincs-Productions/pixi-vn/blob/7defa306ed48369b7d29fdbd5eda5b6241ee2633/src/sound/interfaces/SoundManagerInterface.ts#L64)

Stop all sounds.

#### Returns

`this`

***

### toggleMuteAll()

> **toggleMuteAll**(): `boolean`

Defined in: [src/sound/interfaces/SoundManagerInterface.ts:54](https://github.com/DRincs-Productions/pixi-vn/blob/7defa306ed48369b7d29fdbd5eda5b6241ee2633/src/sound/interfaces/SoundManagerInterface.ts#L54)

Toggle mute on all sounds. Returns the new muted state.

#### Returns

`boolean`

***

### unmuteAll()

> **unmuteAll**(): `this`

Defined in: [src/sound/interfaces/SoundManagerInterface.ts:62](https://github.com/DRincs-Productions/pixi-vn/blob/7defa306ed48369b7d29fdbd5eda5b6241ee2633/src/sound/interfaces/SoundManagerInterface.ts#L62)

Unmute all sounds.

#### Returns

`this`
