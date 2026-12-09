[**@drincs/pixi-vn**](../../index.md)

***

[@drincs/pixi-vn](../../modules.md) / [index](../index.md) / SoundUnsavedInterface

# Interface: SoundUnsavedInterface

Defined in: [src/sound/interfaces/SoundUnsavedInterface.ts:3](https://github.com/DRincs-Productions/pixi-vn/blob/cad46162d754068aadcfa103ebe3f19670625643/src/sound/interfaces/SoundUnsavedInterface.ts#L3)

## Methods

### pauseAll()

> **pauseAll**(`channel?`): `this`

Defined in: [src/sound/interfaces/SoundUnsavedInterface.ts:26](https://github.com/DRincs-Productions/pixi-vn/blob/cad46162d754068aadcfa103ebe3f19670625643/src/sound/interfaces/SoundUnsavedInterface.ts#L26)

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

Defined in: [src/sound/interfaces/SoundUnsavedInterface.ts:10](https://github.com/DRincs-Productions/pixi-vn/blob/cad46162d754068aadcfa103ebe3f19670625643/src/sound/interfaces/SoundUnsavedInterface.ts#L10)

Plays a non-persistent ("transient") sound (e.g. UI / menu sounds).
Transient playback is not tracked in save/export state.
Pass `channel` to route the player through an audio channel. The player
remains transient while using that channel's volume, mute, and filters.

#### Parameters

##### alias

`string`

##### options?

`Partial`\<`PlayerOptions`\> & `object`

#### Returns

`Promise`\<`Player`\>

***

### resumeAll()

> **resumeAll**(`channel?`): `this`

Defined in: [src/sound/interfaces/SoundUnsavedInterface.ts:32](https://github.com/DRincs-Productions/pixi-vn/blob/cad46162d754068aadcfa103ebe3f19670625643/src/sound/interfaces/SoundUnsavedInterface.ts#L32)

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

Defined in: [src/sound/interfaces/SoundUnsavedInterface.ts:36](https://github.com/DRincs-Productions/pixi-vn/blob/cad46162d754068aadcfa103ebe3f19670625643/src/sound/interfaces/SoundUnsavedInterface.ts#L36)

Stop all transient media instances started with [playTransient](#playtransient).

#### Returns

`this`
