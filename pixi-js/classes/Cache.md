[**@drincs/pixi-vn**](../../README.md)

***

[@drincs/pixi-vn](../../README.md) / [pixi-js](../README.md) / Cache

# Class: Cache

Defined in: node\_modules/pixi.js/lib/assets/cache/Cache.d.ts:88

A global cache for all assets in your PixiJS application. The cache system provides fast
access to loaded assets and prevents duplicate loading.

Key Features:
- Automatic caching of loaded assets
- Support for custom cache parsers
- Automatic parsing of complex assets (e.g., spritesheets)
- Memory management utilities
> [!IMPORTANT] You typically do not need to use this class directly.
> Use the main [Assets](Assets.md) class for high-level asset management.
> `Assets.get(key)` will automatically use the cache.

## Example

```ts
import { Cache } from 'pixi.js';

// Store an asset in the cache
Cache.set('myTexture', texture);

// Retrieve an asset
const texture = Cache.get('myTexture');

// Check if an asset exists
if (Cache.has('myTexture')) {
    // Use the cached asset
    const sprite = new Sprite(Cache.get('myTexture'));
}

// Remove an asset from cache
Cache.remove('myTexture');

// Clear all cached assets
Cache.reset();
```

## Remarks

The Cache is a core component of PixiJS' asset management system:
- Used internally by the [Assets](Assets.md) class
- Supports automatic parsing via [CacheParser](../interfaces/CacheParser.md)
- Handles complex asset types like spritesheets
- Manages memory through asset removal

> [!IMPORTANT]
> This is a singleton class and should not be instantiated directly.
> Use the exported `Cache` instance instead.

## See

 - [Assets](Assets.md) For high-level asset management
 - [CacheParser](../interfaces/CacheParser.md) For custom cache parsing

## Advanced

## Accessors

### parsers

#### Get Signature

> **get** `static` **parsers**(): [`CacheParser`](../interfaces/CacheParser.md)\<`any`\>[]

Defined in: node\_modules/pixi.js/lib/assets/cache/Cache.d.ts:36

All loader parsers registered

##### Advanced

##### Returns

[`CacheParser`](../interfaces/CacheParser.md)\<`any`\>[]

## Methods

### get()

> `static` **get**\<`T`\>(`key`): `T`

Defined in: node\_modules/pixi.js/lib/assets/cache/Cache.d.ts:18

Fetch entry by key

#### Type Parameters

##### T

`T` = `any`

#### Parameters

##### key

`any`

The key of the entry to get

#### Returns

`T`

***

### has()

> `static` **has**(`key`): `boolean`

Defined in: node\_modules/pixi.js/lib/assets/cache/Cache.d.ts:13

Check if the key exists

#### Parameters

##### key

`any`

The key to check

#### Returns

`boolean`

***

### remove()

> `static` **remove**(`key`): `void`

Defined in: node\_modules/pixi.js/lib/assets/cache/Cache.d.ts:31

Remove entry by key

This function will also remove any associated alias from the cache also.

#### Parameters

##### key

`any`

The key of the entry to remove

#### Returns

`void`

***

### reset()

> `static` **reset**(): `void`

Defined in: node\_modules/pixi.js/lib/assets/cache/Cache.d.ts:8

Clear all entries.

#### Returns

`void`

***

### set()

> `static` **set**\<`T`\>(`key`, `value`): `void`

Defined in: node\_modules/pixi.js/lib/assets/cache/Cache.d.ts:24

Set a value by key or keys name

#### Type Parameters

##### T

`T` = `any`

#### Parameters

##### key

`any`

The key or keys to set

##### value

`T`

The value to store in the cache or from which cacheable assets will be derived.

#### Returns

`void`
