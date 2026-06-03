[**@drincs/pixi-vn**](../../index.md)

***

[@drincs/pixi-vn](../../modules.md) / [vite](../index.md) / VitePluginPixivnOptions

# Interface: VitePluginPixivnOptions

Defined in: [src/vite/plugins.ts:44](https://github.com/DRincs-Productions/pixi-vn/blob/f6c330666dca94348a19a23f7c5ebd0f203c19e3/src/vite/plugins.ts#L44)

Options for [vitePluginPixivn](../functions/vitePluginPixivn.md).

## Properties

### characters?

> `optional` **characters?**: `string` \| `string`[]

Defined in: [src/vite/plugins.ts:70](https://github.com/DRincs-Productions/pixi-vn/blob/f6c330666dca94348a19a23f7c5ebd0f203c19e3/src/vite/plugins.ts#L70)

Glob / path of module(s) whose side effects register characters via
`RegisteredCharacters.add(...)`.

Use when characters are defined separately from other content.

#### Example

```ts
"./src/characters.ts"
```

***

### content?

> `optional` **content?**: `string` \| `string`[]

Defined in: [src/vite/plugins.ts:60](https://github.com/DRincs-Productions/pixi-vn/blob/f6c330666dca94348a19a23f7c5ebd0f203c19e3/src/vite/plugins.ts#L60)

Glob / path of module(s) that set up all game content as side effects:
characters, labels, hashtag-command handlers, text-replace handlers, etc.

The plugin loads these files server-side (via Vite SSR) at startup so that
every downstream plugin that depends on the registered data — most notably
`vitePluginInk` for JSON compilation — has the full registry available
before it runs.  This also works during `vite build`.

Pointing to a barrel file that re-exports everything is the simplest option.
All patterns are resolved relative to Vite `root`.

#### Examples

```ts
"./src/content/index.ts"
```

```ts
"./src/content/*.ts"
```

***

### labels?

> `optional` **labels?**: `string` \| `string`[]

Defined in: [src/vite/plugins.ts:78](https://github.com/DRincs-Productions/pixi-vn/blob/f6c330666dca94348a19a23f7c5ebd0f203c19e3/src/vite/plugins.ts#L78)

Glob / path of module(s) whose side effects register narration labels via
`RegisteredLabels.register(...)`.

#### Example

```ts
"./src/*.label.ts"
```

***

### typeFilePath?

> `optional` **typeFilePath?**: `string`

Defined in: [src/vite/plugins.ts:97](https://github.com/DRincs-Productions/pixi-vn/blob/f6c330666dca94348a19a23f7c5ebd0f203c19e3/src/vite/plugins.ts#L97)

Path to the auto-generated TypeScript declaration file that augments
`PixivnCharacterIds` (in `@drincs/pixi-vn/characters`) and `PixivnLabelIds`
(in `@drincs/pixi-vn/narration`) with all currently known IDs.

When provided, the plugin generates (or overwrites) this file:
- after all content modules have been loaded at startup,
- after every hot-reload of a watched content file,
- whenever `api.setExternalLabels` or `api.clearExternalLabels` is called.

The generated file is **excluded from HMR** so that updating it never
triggers a full-page reload.

The path may be absolute or relative to Vite `root`.

#### Example

```ts
"./src/pixi-vn.gen.d.ts"
```
