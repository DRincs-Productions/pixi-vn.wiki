[**@drincs/pixi-vn**](../../index.md)

***

[@drincs/pixi-vn](../../modules.md) / [index](../index.md) / SoundManagerInterface

# Interface: SoundManagerInterface

Defined in: [src/sound/interfaces/SoundManagerInterface.ts:7](https://github.com/DRincs-Productions/pixi-vn/blob/efc9536feda21bc17c50370f5e35fd8d8d88843a/src/sound/interfaces/SoundManagerInterface.ts#L7)

## Properties

### channels

> `readonly` **channels**: [`AudioChannelInterface`](AudioChannelInterface.md)[]

Defined in: [src/sound/interfaces/SoundManagerInterface.ts:133](https://github.com/DRincs-Productions/pixi-vn/blob/efc9536feda21bc17c50370f5e35fd8d8d88843a/src/sound/interfaces/SoundManagerInterface.ts#L133)

All registered audio channels.

***

### defaultChannelAlias

> **defaultChannelAlias**: `string`

Defined in: [src/sound/interfaces/SoundManagerInterface.ts:19](https://github.com/DRincs-Productions/pixi-vn/blob/efc9536feda21bc17c50370f5e35fd8d8d88843a/src/sound/interfaces/SoundManagerInterface.ts#L19)

The default channel alias used when playing a sound without specifying a
channel. Defaults to `"general"`.

***

### muted

> `readonly` **muted**: `boolean`

Defined in: [src/sound/interfaces/SoundManagerInterface.ts:73](https://github.com/DRincs-Productions/pixi-vn/blob/efc9536feda21bc17c50370f5e35fd8d8d88843a/src/sound/interfaces/SoundManagerInterface.ts#L73)

Whether all sounds are currently muted. Note that individual channels or media instances may still be muted or unmuted; this is just the global master mute state.

***

### ~~speedAll~~

> **speedAll**: `number`

Defined in: [src/sound/interfaces/SoundManagerInterface.ts:13](https://github.com/DRincs-Productions/pixi-vn/blob/efc9536feda21bc17c50370f5e35fd8d8d88843a/src/sound/interfaces/SoundManagerInterface.ts#L13)

#### Deprecated

Global playback speed. This is not a well-supported feature and may be removed in a future release. Use individual sound speed options instead.

***

### volumeAll

> **volumeAll**: `number`

Defined in: [src/sound/interfaces/SoundManagerInterface.ts:9](https://github.com/DRincs-Productions/pixi-vn/blob/efc9536feda21bc17c50370f5e35fd8d8d88843a/src/sound/interfaces/SoundManagerInterface.ts#L9)

Master volume in the range [0, 1].

## Methods

### ~~add()~~

> **add**(`alias`, `options`): `void`

Defined in: [src/sound/interfaces/SoundManagerInterface.ts:24](https://github.com/DRincs-Productions/pixi-vn/blob/efc9536feda21bc17c50370f5e35fd8d8d88843a/src/sound/interfaces/SoundManagerInterface.ts#L24)

#### Parameters

##### alias

`string`

##### options

`string`

#### Returns

`void`

#### Deprecated

Register sound assets directly via `PIXI.Assets` instead.

***

### addChannel()

> **addChannel**(`alias`, `options?`): [`AudioChannelInterface`](AudioChannelInterface.md) \| `undefined`

Defined in: [src/sound/interfaces/SoundManagerInterface.ts:122](https://github.com/DRincs-Productions/pixi-vn/blob/efc9536feda21bc17c50370f5e35fd8d8d88843a/src/sound/interfaces/SoundManagerInterface.ts#L122)

Add a new audio channel.
Returns the created channel, or `undefined` if the alias already exists.

#### Parameters

##### alias

`string` \| `string`[]

##### options?

[`ChannelOptions`](ChannelOptions.md)

#### Returns

[`AudioChannelInterface`](AudioChannelInterface.md) \| `undefined`

***

### backgroundLoad()

> **backgroundLoad**(...`alias`): `Promise`\<`void`\>

Defined in: [src/sound/interfaces/SoundManagerInterface.ts:111](https://github.com/DRincs-Productions/pixi-vn/blob/efc9536feda21bc17c50370f5e35fd8d8d88843a/src/sound/interfaces/SoundManagerInterface.ts#L111)

Trigger background loading of one or more sound assets.

#### Parameters

##### alias

...`string`[]

#### Returns

`Promise`\<`void`\>

***

### backgroundLoadBundle()

> **backgroundLoadBundle**(`alias`): `Promise`\<`void`\>

Defined in: [src/sound/interfaces/SoundManagerInterface.ts:113](https://github.com/DRincs-Productions/pixi-vn/blob/efc9536feda21bc17c50370f5e35fd8d8d88843a/src/sound/interfaces/SoundManagerInterface.ts#L113)

Trigger background loading of a sound bundle.

#### Parameters

##### alias

`string`

#### Returns

`Promise`\<`void`\>

***

### clear()

> **clear**(): `void`

Defined in: [src/sound/interfaces/SoundManagerInterface.ts:116](https://github.com/DRincs-Productions/pixi-vn/blob/efc9536feda21bc17c50370f5e35fd8d8d88843a/src/sound/interfaces/SoundManagerInterface.ts#L116)

Stop all sounds and clear internal state.

#### Returns

`void`

***

### duration()

> **duration**(`alias`): `number`

Defined in: [src/sound/interfaces/SoundManagerInterface.ts:66](https://github.com/DRincs-Productions/pixi-vn/blob/efc9536feda21bc17c50370f5e35fd8d8d88843a/src/sound/interfaces/SoundManagerInterface.ts#L66)

Duration in seconds of the loaded sound with the given alias.

#### Parameters

##### alias

`string`

#### Returns

`number`

***

### export()

> **export**(): [`SoundGameState`](SoundGameState.md)

Defined in: [src/sound/interfaces/SoundManagerInterface.ts:138](https://github.com/DRincs-Productions/pixi-vn/blob/efc9536feda21bc17c50370f5e35fd8d8d88843a/src/sound/interfaces/SoundManagerInterface.ts#L138)

Export the current sound state, including currently playing sounds and their options, for saving or debugging purposes. This is not guaranteed to be stable across versions and may contain implementation details; it is not intended for use in general application code.

#### Returns

[`SoundGameState`](SoundGameState.md)

***

### find()

> **find**(`alias`): [`MediaInterface`](MediaInterface.md) \| `undefined`

Defined in: [src/sound/interfaces/SoundManagerInterface.ts:48](https://github.com/DRincs-Productions/pixi-vn/blob/efc9536feda21bc17c50370f5e35fd8d8d88843a/src/sound/interfaces/SoundManagerInterface.ts#L48)

Find a tracked media instance by alias.

#### Parameters

##### alias

`string`

#### Returns

[`MediaInterface`](MediaInterface.md) \| `undefined`

***

### findChannel()

> **findChannel**(`alias`): [`AudioChannelInterface`](AudioChannelInterface.md)

Defined in: [src/sound/interfaces/SoundManagerInterface.ts:130](https://github.com/DRincs-Productions/pixi-vn/blob/efc9536feda21bc17c50370f5e35fd8d8d88843a/src/sound/interfaces/SoundManagerInterface.ts#L130)

Find the channel for the given alias, creating it if it does not yet exist.

#### Parameters

##### alias

`string`

#### Returns

[`AudioChannelInterface`](AudioChannelInterface.md)

***

### load()

> **load**(...`alias`): `Promise`\<`void`\>

Defined in: [src/sound/interfaces/SoundManagerInterface.ts:109](https://github.com/DRincs-Productions/pixi-vn/blob/efc9536feda21bc17c50370f5e35fd8d8d88843a/src/sound/interfaces/SoundManagerInterface.ts#L109)

Load one or more sound assets.

#### Parameters

##### alias

...`string`[]

#### Returns

`Promise`\<`void`\>

***

### muteAll()

> **muteAll**(): `this`

Defined in: [src/sound/interfaces/SoundManagerInterface.ts:75](https://github.com/DRincs-Productions/pixi-vn/blob/efc9536feda21bc17c50370f5e35fd8d8d88843a/src/sound/interfaces/SoundManagerInterface.ts#L75)

Mute all sounds.

#### Returns

`this`

***

### pause()

> **pause**(`alias`): [`MediaInterface`](MediaInterface.md) \| `undefined`

Defined in: [src/sound/interfaces/SoundManagerInterface.ts:58](https://github.com/DRincs-Productions/pixi-vn/blob/efc9536feda21bc17c50370f5e35fd8d8d88843a/src/sound/interfaces/SoundManagerInterface.ts#L58)

Pause a tracked media instance.

#### Parameters

##### alias

`string`

#### Returns

[`MediaInterface`](MediaInterface.md) \| `undefined`

***

### pauseAll()

> **pauseAll**(): `this`

Defined in: [src/sound/interfaces/SoundManagerInterface.ts:81](https://github.com/DRincs-Productions/pixi-vn/blob/efc9536feda21bc17c50370f5e35fd8d8d88843a/src/sound/interfaces/SoundManagerInterface.ts#L81)

Pause all sounds.

#### Returns

`this`

***

### pauseUnsavedAll()

> **pauseUnsavedAll**(`channel?`): `this`

Defined in: [src/sound/interfaces/SoundManagerInterface.ts:96](https://github.com/DRincs-Productions/pixi-vn/blob/efc9536feda21bc17c50370f5e35fd8d8d88843a/src/sound/interfaces/SoundManagerInterface.ts#L96)

Temporarily pause all currently-playing sounds (or just those in the given
channel) without persisting the paused state. Useful for overlays / pause
menus.

Only sounds that are **actively playing** at the time of the call are paused;
sounds that were already paused beforehand are left untouched so that they
remain paused when [resumeUnsavedAll](#resumeunsavedall) is called later.

When called without a channel argument all transient players started with
[playTransient](#playtransient) are also stopped.

#### Parameters

##### channel?

`string`

#### Returns

`this`

***

### play()

#### Call Signature

> **play**(`alias`, `options?`): `Promise`\<[`MediaInterface`](MediaInterface.md)\>

Defined in: [src/sound/interfaces/SoundManagerInterface.ts:32](https://github.com/DRincs-Productions/pixi-vn/blob/efc9536feda21bc17c50370f5e35fd8d8d88843a/src/sound/interfaces/SoundManagerInterface.ts#L32)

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

Defined in: [src/sound/interfaces/SoundManagerInterface.ts:33](https://github.com/DRincs-Productions/pixi-vn/blob/efc9536feda21bc17c50370f5e35fd8d8d88843a/src/sound/interfaces/SoundManagerInterface.ts#L33)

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

### playTransient()

> **playTransient**(`alias`, `options?`): `Promise`\<`Player`\>

Defined in: [src/sound/interfaces/SoundManagerInterface.ts:43](https://github.com/DRincs-Productions/pixi-vn/blob/efc9536feda21bc17c50370f5e35fd8d8d88843a/src/sound/interfaces/SoundManagerInterface.ts#L43)

Plays a non-persistent ("transient") sound (e.g. UI / menu sounds).
Transient playback is not tracked in save/export state.

#### Parameters

##### alias

`string`

##### options?

`Partial`\<`PlayerOptions`\>

#### Returns

`Promise`\<`Player`\>

***

### restore()

> **restore**(`data`): `Promise`\<`void`\>

Defined in: [src/sound/interfaces/SoundManagerInterface.ts:142](https://github.com/DRincs-Productions/pixi-vn/blob/efc9536feda21bc17c50370f5e35fd8d8d88843a/src/sound/interfaces/SoundManagerInterface.ts#L142)

Restore a sound state exported by [export](#export). This will stop any currently playing sounds and replace them with the sounds specified in the exported state. This is not guaranteed to be stable across versions and may contain implementation details; it is not intended for use in general application code.

#### Parameters

##### data

`object`

#### Returns

`Promise`\<`void`\>

***

### resume()

> **resume**(`alias`): [`MediaInterface`](MediaInterface.md) \| `undefined`

Defined in: [src/sound/interfaces/SoundManagerInterface.ts:63](https://github.com/DRincs-Productions/pixi-vn/blob/efc9536feda21bc17c50370f5e35fd8d8d88843a/src/sound/interfaces/SoundManagerInterface.ts#L63)

Resume a paused media instance.

#### Parameters

##### alias

`string`

#### Returns

[`MediaInterface`](MediaInterface.md) \| `undefined`

***

### resumeAll()

> **resumeAll**(): `this`

Defined in: [src/sound/interfaces/SoundManagerInterface.ts:83](https://github.com/DRincs-Productions/pixi-vn/blob/efc9536feda21bc17c50370f5e35fd8d8d88843a/src/sound/interfaces/SoundManagerInterface.ts#L83)

Resume all sounds.

#### Returns

`this`

***

### resumeUnsavedAll()

> **resumeUnsavedAll**(`channel?`): `this`

Defined in: [src/sound/interfaces/SoundManagerInterface.ts:102](https://github.com/DRincs-Productions/pixi-vn/blob/efc9536feda21bc17c50370f5e35fd8d8d88843a/src/sound/interfaces/SoundManagerInterface.ts#L102)

Resume all sounds (or just those in the given channel) that were paused by
the most recent call to [pauseUnsavedAll](#pauseunsavedall). Sounds that were already
paused before `pauseUnsavedAll` was called are **not** resumed.

#### Parameters

##### channel?

`string`

#### Returns

`this`

***

### stop()

> **stop**(`alias`): `void`

Defined in: [src/sound/interfaces/SoundManagerInterface.ts:53](https://github.com/DRincs-Productions/pixi-vn/blob/efc9536feda21bc17c50370f5e35fd8d8d88843a/src/sound/interfaces/SoundManagerInterface.ts#L53)

Stop a tracked media instance and remove it from the manager.

#### Parameters

##### alias

`string`

#### Returns

`void`

***

### stopAll()

> **stopAll**(): `this`

Defined in: [src/sound/interfaces/SoundManagerInterface.ts:79](https://github.com/DRincs-Productions/pixi-vn/blob/efc9536feda21bc17c50370f5e35fd8d8d88843a/src/sound/interfaces/SoundManagerInterface.ts#L79)

Stop all sounds.

#### Returns

`this`

***

### stopTransientAll()

> **stopTransientAll**(): `this`

Defined in: [src/sound/interfaces/SoundManagerInterface.ts:106](https://github.com/DRincs-Productions/pixi-vn/blob/efc9536feda21bc17c50370f5e35fd8d8d88843a/src/sound/interfaces/SoundManagerInterface.ts#L106)

Stop all transient media instances started with [playTransient](#playtransient).

#### Returns

`this`

***

### toggleMuteAll()

> **toggleMuteAll**(): `boolean`

Defined in: [src/sound/interfaces/SoundManagerInterface.ts:69](https://github.com/DRincs-Productions/pixi-vn/blob/efc9536feda21bc17c50370f5e35fd8d8d88843a/src/sound/interfaces/SoundManagerInterface.ts#L69)

Toggle mute on all sounds. Returns the new muted state.

#### Returns

`boolean`

***

### unmuteAll()

> **unmuteAll**(): `this`

Defined in: [src/sound/interfaces/SoundManagerInterface.ts:77](https://github.com/DRincs-Productions/pixi-vn/blob/efc9536feda21bc17c50370f5e35fd8d8d88843a/src/sound/interfaces/SoundManagerInterface.ts#L77)

Unmute all sounds.

#### Returns

`this`
