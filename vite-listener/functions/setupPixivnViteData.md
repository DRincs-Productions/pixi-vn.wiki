[**@drincs/pixi-vn**](../../index.md)

***

[@drincs/pixi-vn](../../modules.md) / [vite-listener](../index.md) / setupPixivnViteData

# Function: setupPixivnViteData()

> **setupPixivnViteData**(): `Promise`\<`void`\>

Defined in: [src/vite-listener/plugins.ts:86](https://github.com/DRincs-Productions/pixi-vn/blob/9b7bc9891b24747f473d7531e803a2f85e947822/src/vite-listener/plugins.ts#L86)

Initializes Pixi VN development tools by syncing game state with the Vite dev server.
Sends assets manifest and canvas options.

**Note:** This function only operates in Vite development mode and is a no-op in production.

**Call this function:** After RegisteredCharacters and RegisteredLabels are populated,
typically in your client-side initialization code.

## Returns

`Promise`\<`void`\>

## Example

```ts
// In your main game initialization file
import { setupPixivnViteData } from '@drincs/pixi-vn/vite-listener';

await Promise.all([import("@/content")]);
// After game setup
await setupPixivnViteData();
```
