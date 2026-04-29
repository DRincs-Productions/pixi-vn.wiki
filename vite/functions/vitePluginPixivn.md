[**@drincs/pixi-vn**](../../README.md)

***

[@drincs/pixi-vn](../../README.md) / [vite](../README.md) / vitePluginPixivn

# Function: vitePluginPixivn()

> **vitePluginPixivn**(): `Plugin`

Defined in: [src/vite/plugins.ts:34](https://github.com/DRincs-Productions/pixi-vn/blob/813ff9b73315ac4104347e96283da0282e312af8/src/vite/plugins.ts#L34)

Vite plugin to handle pixi-vn related endpoints.
This plugin only runs in development mode (serve).
Endpoints:
- GET  /pixi-vn/characters       -> list of registered characters
- POST /pixi-vn/characters       -> update the list of registered characters
- GET  /pixi-vn/labels           -> list of registered labels
- POST /pixi-vn/labels           -> update the list of registered labels
- GET  /pixi-vn/assets/manifest  -> assets manifest
- POST /pixi-vn/assets/manifest  -> update assets manifest

## Returns

`Plugin`
