[**@drincs/pixi-vn**](../../index.md)

***

[@drincs/pixi-vn](../../modules.md) / [index](../index.md) / getSpritesheet

# Function: getSpritesheet()

> **getSpritesheet**(`spritesheetAlias?`): `Promise`\<`Spritesheet`\<`SpritesheetData`\>\>

Defined in: [src/canvas/functions/spritesheet-utility.ts:29](https://github.com/DRincs-Productions/pixi-vn/blob/3cec582be6fe7b14caef70a3a7cbcfa560fc103a/src/canvas/functions/spritesheet-utility.ts#L29)

Get a spritesheet from its alias or URL. If it is not in the cache, it is loaded with `Assets.load`.

## Parameters

### spritesheetAlias?

`string`

The alias or URL of the spritesheet JSON.

## Returns

`Promise`\<`Spritesheet`\<`SpritesheetData`\>\>

The PixiJS `Spritesheet`.

## Throws

when the alias is missing, the asset can't be loaded, or the asset is not a `Spritesheet`.

## Example

```ts
Assets.add({ alias: "fighter", src: "https://pixijs.com/assets/spritesheet/fighter.json" });
const sheet = await getSpritesheet("fighter");
const textures = Object.values(sheet.textures);
```
