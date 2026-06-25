[**@drincs/pixi-vn**](../../index.md)

***

[@drincs/pixi-vn](../../modules.md) / [vite](../index.md) / VitePluginPixivnOptions

# Interface: VitePluginPixivnOptions

Defined in: [src/vite/plugins.ts:44](https://github.com/DRincs-Productions/pixi-vn/blob/d8a24ec553eba2abc32cf52308460ce94e1485a2/src/vite/plugins.ts#L44)

Options for [vitePluginPixivn](../functions/vitePluginPixivn.md).

## Properties

### characters?

> `optional` **characters?**: `string` \| `string`[]

Defined in: [src/vite/plugins.ts:70](https://github.com/DRincs-Productions/pixi-vn/blob/d8a24ec553eba2abc32cf52308460ce94e1485a2/src/vite/plugins.ts#L70)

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

Defined in: [src/vite/plugins.ts:60](https://github.com/DRincs-Productions/pixi-vn/blob/d8a24ec553eba2abc32cf52308460ce94e1485a2/src/vite/plugins.ts#L60)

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

Defined in: [src/vite/plugins.ts:78](https://github.com/DRincs-Productions/pixi-vn/blob/d8a24ec553eba2abc32cf52308460ce94e1485a2/src/vite/plugins.ts#L78)

Glob / path of module(s) whose side effects register narration labels via
`RegisteredLabels.register(...)`.

#### Example

```ts
"./src/*.label.ts"
```

***

### typeFilePath?

> `optional` **typeFilePath?**: `string`

Defined in: [src/vite/plugins.ts:102](https://github.com/DRincs-Productions/pixi-vn/blob/d8a24ec553eba2abc32cf52308460ce94e1485a2/src/vite/plugins.ts#L102)

Path to the auto-generated TypeScript file that combines compile-time type
augmentations and runtime `as const` arrays for all currently known entity IDs.

When provided, the plugin generates (or overwrites) this file:
- after all content modules have been loaded at startup,
- after every hot-reload of a watched content file,
- whenever `api.setExternalLabels` or `api.clearExternalLabels` is called.

The generated file contains:
- `declare module` augmentations for `PixivnCharacterIds` and `PixivnLabelIds`,
  narrowing `CharacterIdType` / `LabelIdType` to unions of known string literals.
- `export const characterIds` and `export const labelIds` as `as const` arrays,
  usable at runtime for validation (e.g. `z.enum(characterIds)`).

The generated file is **excluded from HMR** so that updating it never
triggers a full-page reload.

The path may be absolute or relative to Vite `root`.

#### Example

```ts
"./src/pixi-vn.keys.gen.ts"
```
