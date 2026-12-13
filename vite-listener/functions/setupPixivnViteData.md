[**@drincs/pixi-vn**](../../index.md)

***

[@drincs/pixi-vn](../../modules.md) / [vite-listener](../index.md) / setupPixivnViteData

# Function: setupPixivnViteData()

> **setupPixivnViteData**(): `Promise`\<`void`\>

Defined in: [src/vite-listener/plugins.ts:70](https://github.com/DRincs-Productions/pixi-vn/blob/3cec582be6fe7b14caef70a3a7cbcfa560fc103a/src/vite-listener/plugins.ts#L70)

Initializes Pixi VN development tools by syncing game state with the Vite dev server.
Sends the canvas options (the canvas size), if the canvas is initialized.

The assets manifest, characters and labels are not sent: the Vite plugin reads them from its
`assetsManifest`, `characters`, `labels` and `content` options.

**Note:** This function only operates in Vite development mode and is a no-op in production.

**Call this function:** After the canvas is initialized, typically in your client-side
initialization code.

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
