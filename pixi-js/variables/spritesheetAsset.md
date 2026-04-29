[**@drincs/pixi-vn**](../../README.md)

***

[@drincs/pixi-vn](../../README.md) / [pixi-js](../README.md) / spritesheetAsset

# Variable: spritesheetAsset

> `const` **spritesheetAsset**: `object`

Defined in: node\_modules/pixi.js/lib/spritesheet/spritesheetAsset.d.ts:44

Asset extension for loading spritesheets

## Type Declaration

### cache

> **cache**: `object`

Handle the caching of the related Spritesheet Textures

#### cache.getCacheableAssets

> **getCacheableAssets**: (`keys`, `asset`) => `Record`\<`string`, `any`\>

##### Parameters

###### keys

`string`[]

###### asset

[`Spritesheet`](../classes/Spritesheet.md)

##### Returns

`Record`\<`string`, `any`\>

#### cache.test

> **test**: (`asset`) => `boolean`

##### Parameters

###### asset

[`Spritesheet`](../classes/Spritesheet.md)

##### Returns

`boolean`

### extension

> **extension**: [`Asset`](../enumerations/ExtensionType.md#asset)

### loader

> **loader**: `object`

Loader plugin that parses sprite sheets!
once the JSON has been loaded this checks to see if the JSON is spritesheet data.
If it is, we load the spritesheets image and parse the data into Spritesheet
All textures in the sprite sheet are then added to the cache

#### loader.extension

> **extension**: `object`

#### loader.extension.name

> **name**: `string`

#### loader.extension.priority

> **priority**: [`LoaderParserPriority`](../enumerations/LoaderParserPriority.md)

#### loader.extension.type

> **type**: [`LoadParser`](../enumerations/ExtensionType.md#loadparser)

#### loader.id

> **id**: `string`

#### loader.name

> **name**: `string`

used for deprecation purposes

#### loader.parse()

> **parse**\<`T`\>(`asset`, `options`, `loader?`): `Promise`\<[`Spritesheet`](../classes/Spritesheet.md)\<[`SpritesheetData`](../interfaces/SpritesheetData.md)\>\>

##### Type Parameters

###### T

`T`

##### Parameters

###### asset

[`SpriteSheetJson`](../interfaces/SpriteSheetJson.md)

###### options

[`ResolvedAsset`](../interfaces/ResolvedAsset.md)\<\{ `cachePrefix?`: `string`; `ignoreMultiPack?`: `boolean`; `imageFilename?`: `string`; `texture?`: [`Texture`](../classes/Texture.md); `textureOptions?`: [`TextureSourceOptions`](../interfaces/TextureSourceOptions.md); \}\>

###### loader?

[`Loader`](../classes/Loader.md)

##### Returns

`Promise`\<[`Spritesheet`](../classes/Spritesheet.md)\<[`SpritesheetData`](../interfaces/SpritesheetData.md)\>\>

#### loader.testParse()

> **testParse**(`asset`, `options`): `Promise`\<`boolean`\>

##### Parameters

###### asset

[`SpriteSheetJson`](../interfaces/SpriteSheetJson.md)

###### options

[`ResolvedAsset`](../interfaces/ResolvedAsset.md)

##### Returns

`Promise`\<`boolean`\>

#### loader.unload()

> **unload**(`spritesheet`, `_resolvedAsset`, `loader`): `Promise`\<`void`\>

##### Parameters

###### spritesheet

[`Spritesheet`](../classes/Spritesheet.md)

###### \_resolvedAsset

[`ResolvedAsset`](../interfaces/ResolvedAsset.md)\<`any`\>

###### loader

[`Loader`](../classes/Loader.md)

##### Returns

`Promise`\<`void`\>

### resolver

> **resolver**: `object`

Resolve the resolution of the asset.

#### resolver.extension

> **extension**: `object`

#### resolver.extension.name

> **name**: `string`

#### resolver.extension.type

> **type**: [`ResolveParser`](../enumerations/ExtensionType.md#resolveparser)

#### resolver.parse

> **parse**: (`value`) => `object`

##### Parameters

###### value

`string`

##### Returns

`object`

###### format

> **format**: `string`

###### resolution

> **resolution**: `number`

###### src

> **src**: `string`

#### resolver.test

> **test**: (`value`) => `boolean`

##### Parameters

###### value

`string`

##### Returns

`boolean`

## Example

```ts
import { Assets } from 'pixi.js';

Assets.load({
    alias: 'spritesheet',
    src: 'path/to/spritesheet.json',
    data: {
        ignoreMultiPack: true,
        textureOptions: {
            scaleMode: "nearest"
        }
    }
})
```

## Advanced
