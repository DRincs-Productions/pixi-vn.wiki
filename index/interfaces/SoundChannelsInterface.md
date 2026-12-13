[**@drincs/pixi-vn**](../../index.md)

***

[@drincs/pixi-vn](../../modules.md) / [index](../index.md) / SoundChannelsInterface

# Interface: SoundChannelsInterface

Defined in: [src/sound/interfaces/SoundChannelsInterface.ts:4](https://github.com/DRincs-Productions/pixi-vn/blob/3cec582be6fe7b14caef70a3a7cbcfa560fc103a/src/sound/interfaces/SoundChannelsInterface.ts#L4)

## Properties

### values

> `readonly` **values**: [`AudioChannelInterface`](AudioChannelInterface.md)[]

Defined in: [src/sound/interfaces/SoundChannelsInterface.ts:15](https://github.com/DRincs-Productions/pixi-vn/blob/3cec582be6fe7b14caef70a3a7cbcfa560fc103a/src/sound/interfaces/SoundChannelsInterface.ts#L15)

All registered audio channels.

## Methods

### add()

> **add**(`alias`, `options?`): [`AudioChannelInterface`](AudioChannelInterface.md) \| `undefined`

Defined in: [src/sound/interfaces/SoundChannelsInterface.ts:9](https://github.com/DRincs-Productions/pixi-vn/blob/3cec582be6fe7b14caef70a3a7cbcfa560fc103a/src/sound/interfaces/SoundChannelsInterface.ts#L9)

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

### find()

> **find**(`alias`): [`AudioChannelInterface`](AudioChannelInterface.md)

Defined in: [src/sound/interfaces/SoundChannelsInterface.ts:13](https://github.com/DRincs-Productions/pixi-vn/blob/3cec582be6fe7b14caef70a3a7cbcfa560fc103a/src/sound/interfaces/SoundChannelsInterface.ts#L13)

Find the channel for the given alias, creating it if it does not yet exist.

#### Parameters

##### alias

`string`

#### Returns

[`AudioChannelInterface`](AudioChannelInterface.md)
