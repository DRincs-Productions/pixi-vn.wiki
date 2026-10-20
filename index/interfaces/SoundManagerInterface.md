[**@drincs/pixi-vn**](../../index.md)

***

[@drincs/pixi-vn](../../modules.md) / [index](../index.md) / SoundManagerInterface

# Interface: SoundManagerInterface

Defined in: [src/sound/interfaces/SoundManagerInterface.ts:9](https://github.com/DRincs-Productions/pixi-vn/blob/d620d84cd60e7ffe899984e785f8a9c744f6f7be/src/sound/interfaces/SoundManagerInterface.ts#L9)

## Properties

### channels

> `readonly` **channels**: [`SoundChannelsInterface`](SoundChannelsInterface.md)

Defined in: [src/sound/interfaces/SoundManagerInterface.ts:148](https://github.com/DRincs-Productions/pixi-vn/blob/d620d84cd60e7ffe899984e785f8a9c744f6f7be/src/sound/interfaces/SoundManagerInterface.ts#L148)

Namespace for operations on audio channels.

***

### defaultChannelAlias

> **defaultChannelAlias**: `string`

Defined in: [src/sound/interfaces/SoundManagerInterface.ts:21](https://github.com/DRincs-Productions/pixi-vn/blob/d620d84cd60e7ffe899984e785f8a9c744f6f7be/src/sound/interfaces/SoundManagerInterface.ts#L21)

The default channel alias used when playing a sound without specifying a
channel. Defaults to `"general"`.

***

### muted

> `readonly` **muted**: `boolean`

Defined in: [src/sound/interfaces/SoundManagerInterface.ts:76](https://github.com/DRincs-Productions/pixi-vn/blob/d620d84cd60e7ffe899984e785f8a9c744f6f7be/src/sound/interfaces/SoundManagerInterface.ts#L76)

Whether all sounds are currently muted. Note that individual channels or media instances may still be muted or unmuted; this is just the global master mute state.

***

### ~~speedAll~~

> **speedAll**: `number`

Defined in: [src/sound/interfaces/SoundManagerInterface.ts:15](https://github.com/DRincs-Productions/pixi-vn/blob/d620d84cd60e7ffe899984e785f8a9c744f6f7be/src/sound/interfaces/SoundManagerInterface.ts#L15)

#### Deprecated

Global playback speed. This is not a well-supported feature and may be removed in a future release. Use individual sound speed options instead.

***

### unsaved

> `readonly` **unsaved**: [`SoundUnsavedInterface`](SoundUnsavedInterface.md)

Defined in: [src/sound/interfaces/SoundManagerInterface.ts:117](https://github.com/DRincs-Productions/pixi-vn/blob/d620d84cd60e7ffe899984e785f8a9c744f6f7be/src/sound/interfaces/SoundManagerInterface.ts#L117)

Namespace for operations on unsaved / transient playback state (not tracked in save/export state).

***

### volumeAll

> **volumeAll**: `number`

Defined in: [src/sound/interfaces/SoundManagerInterface.ts:11](https://github.com/DRincs-Productions/pixi-vn/blob/d620d84cd60e7ffe899984e785f8a9c744f6f7be/src/sound/interfaces/SoundManagerInterface.ts#L11)

Master volume in the range [0, 1].

## Methods

### ~~add()~~

> **add**(`alias`, `options`): `void`

Defined in: [src/sound/interfaces/SoundManagerInterface.ts:26](https://github.com/DRincs-Productions/pixi-vn/blob/d620d84cd60e7ffe899984e785f8a9c744f6f7be/src/sound/interfaces/SoundManagerInterface.ts#L26)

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

### ~~addChannel()~~

> **addChannel**(`alias`, `options?`): [`AudioChannelInterface`](AudioChannelInterface.md) \| `undefined`

Defined in: [src/sound/interfaces/SoundManagerInterface.ts:134](https://github.com/DRincs-Productions/pixi-vn/blob/d620d84cd60e7ffe899984e785f8a9c744f6f7be/src/sound/interfaces/SoundManagerInterface.ts#L134)

Add a new audio channel.
Returns the created channel, or `undefined` if the alias already exists.

#### Parameters

##### alias

`string` \| `string`[]

##### options?

[`ChannelOptions`](ChannelOptions.md)

#### Returns

[`AudioChannelInterface`](AudioChannelInterface.md) \| `undefined`

#### Deprecated

Use [channels](#channels).add instead.

***

### backgroundLoad()

> **backgroundLoad**(...`alias`): `Promise`\<`void`\>

Defined in: [src/sound/interfaces/SoundManagerInterface.ts:122](https://github.com/DRincs-Productions/pixi-vn/blob/d620d84cd60e7ffe899984e785f8a9c744f6f7be/src/sound/interfaces/SoundManagerInterface.ts#L122)

Trigger background loading of one or more sound assets.

#### Parameters

##### alias

...`string`[]

#### Returns

`Promise`\<`void`\>

***

### backgroundLoadBundle()

> **backgroundLoadBundle**(`alias`): `Promise`\<`void`\>

Defined in: [src/sound/interfaces/SoundManagerInterface.ts:124](https://github.com/DRincs-Productions/pixi-vn/blob/d620d84cd60e7ffe899984e785f8a9c744f6f7be/src/sound/interfaces/SoundManagerInterface.ts#L124)

Trigger background loading of a sound bundle.

#### Parameters

##### alias

`string`

#### Returns

`Promise`\<`void`\>

***

### clear()

> **clear**(): `void`

Defined in: [src/sound/interfaces/SoundManagerInterface.ts:127](https://github.com/DRincs-Productions/pixi-vn/blob/d620d84cd60e7ffe899984e785f8a9c744f6f7be/src/sound/interfaces/SoundManagerInterface.ts#L127)

Stop all sounds and clear internal state.

#### Returns

`void`

***

### duration()

> **duration**(`alias`): `number`

Defined in: [src/sound/interfaces/SoundManagerInterface.ts:69](https://github.com/DRincs-Productions/pixi-vn/blob/d620d84cd60e7ffe899984e785f8a9c744f6f7be/src/sound/interfaces/SoundManagerInterface.ts#L69)

Duration in seconds of the loaded sound with the given alias.

#### Parameters

##### alias

`string`

#### Returns

`number`

***

### export()

> **export**(): [`SoundGameState`](SoundGameState.md)

Defined in: [src/sound/interfaces/SoundManagerInterface.ts:153](https://github.com/DRincs-Productions/pixi-vn/blob/d620d84cd60e7ffe899984e785f8a9c744f6f7be/src/sound/interfaces/SoundManagerInterface.ts#L153)

Export the current sound state, including currently playing sounds and their options, for saving or debugging purposes. This is not guaranteed to be stable across versions and may contain implementation details; it is not intended for use in general application code.

#### Returns

[`SoundGameState`](SoundGameState.md)

***

### find()

> **find**(`alias`): [`MediaInterface`](MediaInterface.md) \| `undefined`

Defined in: [src/sound/interfaces/SoundManagerInterface.ts:51](https://github.com/DRincs-Productions/pixi-vn/blob/d620d84cd60e7ffe899984e785f8a9c744f6f7be/src/sound/interfaces/SoundManagerInterface.ts#L51)

Find a tracked media instance by alias.

#### Parameters

##### alias

`string`

#### Returns

[`MediaInterface`](MediaInterface.md) \| `undefined`

***

### ~~findChannel()~~

> **findChannel**(`alias`): [`AudioChannelInterface`](AudioChannelInterface.md)

Defined in: [src/sound/interfaces/SoundManagerInterface.ts:143](https://github.com/DRincs-Productions/pixi-vn/blob/d620d84cd60e7ffe899984e785f8a9c744f6f7be/src/sound/interfaces/SoundManagerInterface.ts#L143)

Find the channel for the given alias, creating it if it does not yet exist.

#### Parameters

##### alias

`string`

#### Returns

[`AudioChannelInterface`](AudioChannelInterface.md)

#### Deprecated

Use [channels](#channels).find instead.

***

### load()

> **load**(...`alias`): `Promise`\<`void`\>

Defined in: [src/sound/interfaces/SoundManagerInterface.ts:120](https://github.com/DRincs-Productions/pixi-vn/blob/d620d84cd60e7ffe899984e785f8a9c744f6f7be/src/sound/interfaces/SoundManagerInterface.ts#L120)

Load one or more sound assets.

#### Parameters

##### alias

...`string`[]

#### Returns

`Promise`\<`void`\>

***

### muteAll()

> **muteAll**(): `this`

Defined in: [src/sound/interfaces/SoundManagerInterface.ts:78](https://github.com/DRincs-Productions/pixi-vn/blob/d620d84cd60e7ffe899984e785f8a9c744f6f7be/src/sound/interfaces/SoundManagerInterface.ts#L78)

Mute all sounds.

#### Returns

`this`

***

### pause()

> **pause**(`alias`): [`MediaInterface`](MediaInterface.md) \| `undefined`

Defined in: [src/sound/interfaces/SoundManagerInterface.ts:61](https://github.com/DRincs-Productions/pixi-vn/blob/d620d84cd60e7ffe899984e785f8a9c744f6f7be/src/sound/interfaces/SoundManagerInterface.ts#L61)

Pause a tracked media instance.

#### Parameters

##### alias

`string`

#### Returns

[`MediaInterface`](MediaInterface.md) \| `undefined`

***

### pauseAll()

> **pauseAll**(): `this`

Defined in: [src/sound/interfaces/SoundManagerInterface.ts:84](https://github.com/DRincs-Productions/pixi-vn/blob/d620d84cd60e7ffe899984e785f8a9c744f6f7be/src/sound/interfaces/SoundManagerInterface.ts#L84)

Pause all sounds.

#### Returns

`this`

***

### ~~pauseUnsavedAll()~~

> **pauseUnsavedAll**(`channel?`): `this`

Defined in: [src/sound/interfaces/SoundManagerInterface.ts:100](https://github.com/DRincs-Productions/pixi-vn/blob/d620d84cd60e7ffe899984e785f8a9c744f6f7be/src/sound/interfaces/SoundManagerInterface.ts#L100)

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

#### Deprecated

Use [unsaved](#unsaved).pauseAll instead.

***

### play()

#### Call Signature

> **play**(`alias`, `options?`): `Promise`\<[`MediaInterface`](MediaInterface.md)\>

Defined in: [src/sound/interfaces/SoundManagerInterface.ts:34](https://github.com/DRincs-Productions/pixi-vn/blob/d620d84cd60e7ffe899984e785f8a9c744f6f7be/src/sound/interfaces/SoundManagerInterface.ts#L34)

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

Defined in: [src/sound/interfaces/SoundManagerInterface.ts:35](https://github.com/DRincs-Productions/pixi-vn/blob/d620d84cd60e7ffe899984e785f8a9c744f6f7be/src/sound/interfaces/SoundManagerInterface.ts#L35)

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

### ~~playTransient()~~

> **playTransient**(`alias`, `options?`): `Promise`\<`Player`\>

Defined in: [src/sound/interfaces/SoundManagerInterface.ts:46](https://github.com/DRincs-Productions/pixi-vn/blob/d620d84cd60e7ffe899984e785f8a9c744f6f7be/src/sound/interfaces/SoundManagerInterface.ts#L46)

Plays a non-persistent ("transient") sound (e.g. UI / menu sounds).
Transient playback is not tracked in save/export state.

#### Parameters

##### alias

`string`

##### options?

`Partial`\<`PlayerOptions`\>

#### Returns

`Promise`\<`Player`\>

#### Deprecated

Use [unsaved](#unsaved).playTransient instead.

***

### restore()

> **restore**(`data`): `Promise`\<`void`\>

Defined in: [src/sound/interfaces/SoundManagerInterface.ts:157](https://github.com/DRincs-Productions/pixi-vn/blob/d620d84cd60e7ffe899984e785f8a9c744f6f7be/src/sound/interfaces/SoundManagerInterface.ts#L157)

Restore a sound state exported by [export](#export). This will stop any currently playing sounds and replace them with the sounds specified in the exported state. This is not guaranteed to be stable across versions and may contain implementation details; it is not intended for use in general application code.

#### Parameters

##### data

`object`

#### Returns

`Promise`\<`void`\>

***

### resume()

> **resume**(`alias`): [`MediaInterface`](MediaInterface.md) \| `undefined`

Defined in: [src/sound/interfaces/SoundManagerInterface.ts:66](https://github.com/DRincs-Productions/pixi-vn/blob/d620d84cd60e7ffe899984e785f8a9c744f6f7be/src/sound/interfaces/SoundManagerInterface.ts#L66)

Resume a paused media instance.

#### Parameters

##### alias

`string`

#### Returns

[`MediaInterface`](MediaInterface.md) \| `undefined`

***

### resumeAll()

> **resumeAll**(): `this`

Defined in: [src/sound/interfaces/SoundManagerInterface.ts:86](https://github.com/DRincs-Productions/pixi-vn/blob/d620d84cd60e7ffe899984e785f8a9c744f6f7be/src/sound/interfaces/SoundManagerInterface.ts#L86)

Resume all sounds.

#### Returns

`this`

***

### ~~resumeUnsavedAll()~~

> **resumeUnsavedAll**(`channel?`): `this`

Defined in: [src/sound/interfaces/SoundManagerInterface.ts:107](https://github.com/DRincs-Productions/pixi-vn/blob/d620d84cd60e7ffe899984e785f8a9c744f6f7be/src/sound/interfaces/SoundManagerInterface.ts#L107)

Resume all sounds (or just those in the given channel) that were paused by
the most recent call to [pauseUnsavedAll](#pauseunsavedall). Sounds that were already
paused before `pauseUnsavedAll` was called are **not** resumed.

#### Parameters

##### channel?

`string`

#### Returns

`this`

#### Deprecated

Use [unsaved](#unsaved).resumeAll instead.

***

### stop()

> **stop**(`alias`): `void`

Defined in: [src/sound/interfaces/SoundManagerInterface.ts:56](https://github.com/DRincs-Productions/pixi-vn/blob/d620d84cd60e7ffe899984e785f8a9c744f6f7be/src/sound/interfaces/SoundManagerInterface.ts#L56)

Stop a tracked media instance and remove it from the manager.

#### Parameters

##### alias

`string`

#### Returns

`void`

***

### stopAll()

> **stopAll**(): `this`

Defined in: [src/sound/interfaces/SoundManagerInterface.ts:82](https://github.com/DRincs-Productions/pixi-vn/blob/d620d84cd60e7ffe899984e785f8a9c744f6f7be/src/sound/interfaces/SoundManagerInterface.ts#L82)

Stop all sounds.

#### Returns

`this`

***

### ~~stopTransientAll()~~

> **stopTransientAll**(): `this`

Defined in: [src/sound/interfaces/SoundManagerInterface.ts:112](https://github.com/DRincs-Productions/pixi-vn/blob/d620d84cd60e7ffe899984e785f8a9c744f6f7be/src/sound/interfaces/SoundManagerInterface.ts#L112)

Stop all transient media instances started with [playTransient](#playtransient).

#### Returns

`this`

#### Deprecated

Use [unsaved](#unsaved).stopTransientAll instead.

***

### toggleMuteAll()

> **toggleMuteAll**(): `boolean`

Defined in: [src/sound/interfaces/SoundManagerInterface.ts:72](https://github.com/DRincs-Productions/pixi-vn/blob/d620d84cd60e7ffe899984e785f8a9c744f6f7be/src/sound/interfaces/SoundManagerInterface.ts#L72)

Toggle mute on all sounds. Returns the new muted state.

#### Returns

`boolean`

***

### unmuteAll()

> **unmuteAll**(): `this`

Defined in: [src/sound/interfaces/SoundManagerInterface.ts:80](https://github.com/DRincs-Productions/pixi-vn/blob/d620d84cd60e7ffe899984e785f8a9c744f6f7be/src/sound/interfaces/SoundManagerInterface.ts#L80)

Unmute all sounds.

#### Returns

`this`
