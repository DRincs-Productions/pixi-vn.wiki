[**@drincs/pixi-vn**](../../index.md)

***

[@drincs/pixi-vn](../../modules.md) / [vite-listener](../index.md) / setupPixivnViteData

# Function: setupPixivnViteData()

> **setupPixivnViteData**(): `Promise`\<`void`\>

Defined in: [src/vite-listener/plugins.ts:93](https://github.com/DRincs-Productions/pixi-vn/blob/5e0d54c95bb348c9641872531a9c74bf6144c042/src/vite-listener/plugins.ts#L93)

Initializes Pixi VN development tools by syncing game state with the Vite dev server.
Sends registered characters, labels, assets manifest, and canvas options.

**Note:** This function only operates in Vite development mode and is a no-op in production.

**Call this function:** After RegisteredCharacters and RegisteredLabels are populated,
typically in your client-side initialization code.

## Returns

`Promise`\<`void`\>

## Example

```typescript
// In your main game initialization file
import { setupPixivnViteData } from '@drincs/pixi-vn/vite-listener';

await Promise.all([import("@/content")]);
// After game setup
await setupPixivnViteData();
```
