[**@drincs/pixi-vn**](../../index.md)

***

[@drincs/pixi-vn](../../modules.md) / [index](../index.md) / SoundUnsavedInterface

# Interface: SoundUnsavedInterface

Defined in: [src/sound/interfaces/SoundUnsavedInterface.ts:3](https://github.com/DRincs-Productions/pixi-vn/blob/42740243bb158d7dd90787eac6f766a8866b6d14/src/sound/interfaces/SoundUnsavedInterface.ts#L3)

## Methods

### pauseAll()

> **pauseAll**(`channel?`): `this`

Defined in: [src/sound/interfaces/SoundUnsavedInterface.ts:21](https://github.com/DRincs-Productions/pixi-vn/blob/42740243bb158d7dd90787eac6f766a8866b6d14/src/sound/interfaces/SoundUnsavedInterface.ts#L21)

Temporarily pause all currently-playing sounds (or just those in the given
channel) without persisting the paused state. Useful for overlays / pause
menus.

Only sounds that are **actively playing** at the time of the call are paused;
sounds that were already paused beforehand are left untouched so that they
remain paused when [resumeAll](#resumeall) is called later.

When called without a channel argument all transient players started with
[playTransient](#playtransient) are also stopped.

#### Parameters

##### channel?

`string`

#### Returns

`this`

***

### playTransient()

> **playTransient**(`alias`, `options?`): `Promise`\<`Player`\>

Defined in: [src/sound/interfaces/SoundUnsavedInterface.ts:8](https://github.com/DRincs-Productions/pixi-vn/blob/42740243bb158d7dd90787eac6f766a8866b6d14/src/sound/interfaces/SoundUnsavedInterface.ts#L8)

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

### resumeAll()

> **resumeAll**(`channel?`): `this`

Defined in: [src/sound/interfaces/SoundUnsavedInterface.ts:27](https://github.com/DRincs-Productions/pixi-vn/blob/42740243bb158d7dd90787eac6f766a8866b6d14/src/sound/interfaces/SoundUnsavedInterface.ts#L27)

Resume all sounds (or just those in the given channel) that were paused by
the most recent call to [pauseAll](#pauseall). Sounds that were already
paused before `pauseAll` was called are **not** resumed.

#### Parameters

##### channel?

`string`

#### Returns

`this`

***

### stopTransientAll()

> **stopTransientAll**(): `this`

Defined in: [src/sound/interfaces/SoundUnsavedInterface.ts:31](https://github.com/DRincs-Productions/pixi-vn/blob/42740243bb158d7dd90787eac6f766a8866b6d14/src/sound/interfaces/SoundUnsavedInterface.ts#L31)

Stop all transient media instances started with [playTransient](#playtransient).

#### Returns

`this`
