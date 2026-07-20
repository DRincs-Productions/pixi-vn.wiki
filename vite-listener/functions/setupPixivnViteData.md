[**@drincs/pixi-vn**](../../index.md)

***

[@drincs/pixi-vn](../../modules.md) / [vite-listener](../index.md) / setupPixivnViteData

# Function: setupPixivnViteData()

> **setupPixivnViteData**(): `Promise`\<`void`\>

Defined in: [src/vite-listener/plugins.ts:86](https://github.com/DRincs-Productions/pixi-vn/blob/efc9536feda21bc17c50370f5e35fd8d8d88843a/src/vite-listener/plugins.ts#L86)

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
