[**@drincs/pixi-vn**](../../index.md)

***

[@drincs/pixi-vn](../../modules.md) / [vite](../index.md) / vitePluginPixivn

# Function: vitePluginPixivn()

> **vitePluginPixivn**(`options?`): `Plugin`

Defined in: [src/vite/plugins.ts:122](https://github.com/DRincs-Productions/pixi-vn/blob/998c1a75c5978f24c0dc137af5f42b90b2803967/src/vite/plugins.ts#L122)

Creates a Vite plugin for Pixi'VN integration.

**Static content loading**

When [VitePluginPixivnOptions.content](../interfaces/VitePluginPixivnOptions.md#content), [VitePluginPixivnOptions.characters](../interfaces/VitePluginPixivnOptions.md#characters), or
[VitePluginPixivnOptions.labels](../interfaces/VitePluginPixivnOptions.md#labels) are provided, the matched files are executed server-side
via Vite SSR at startup, populating `RegisteredCharacters`, `RegisteredLabels`, and any other
singletons before downstream plugins (such as `vitePluginInk`) run — including during
`vite build`.

**Dev-server HTTP endpoints**

- `GET  /__pixi-vn/characters` — retrieve registered characters
- `POST /__pixi-vn/characters` — *(deprecated)* update from client; use the `characters` option instead
- `GET  /__pixi-vn/labels` — retrieve narration labels
- `POST /__pixi-vn/labels` — *(deprecated)* update from client; use the `labels` / `content` option instead
- `GET  /__pixi-vn/assets/manifest` — retrieve PIXI assets manifest
- `POST /__pixi-vn/assets/manifest` — update assets manifest from client
- `GET  /__pixi-vn/canvas-options` — retrieve canvas rendering options
- `POST /__pixi-vn/canvas-options` — update canvas options from client

**Plugin API** (consumed by `vitePluginInk`):
- `api.contentLoaded` — `Promise<void>` that resolves once all content modules have finished
  loading.  Await this before generating JSON files.

## Parameters

### options?

[`VitePluginPixivnOptions`](../interfaces/VitePluginPixivnOptions.md)

Optional plugin configuration.

## Returns

`Plugin`

A Vite plugin.

## Example

```typescript
// vite.config.ts
import { defineConfig } from "vite";
import { vitePluginPixivn } from "@drincs/pixi-vn/vite";

export default defineConfig({
  plugins: [
    vitePluginPixivn({ content: "./src/content/index.ts" }),
  ],
});
```
