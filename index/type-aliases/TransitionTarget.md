[**@drincs/pixi-vn**](../../index.md)

***

[@drincs/pixi-vn](../../modules.md) / [index](../index.md) / TransitionTarget

# Type Alias: TransitionTarget

> **TransitionTarget** = `string` \| \{ `alias`: `string`; `component?`: [`TransitionComponent`](TransitionComponent.md); \}

Defined in: [src/canvas/interfaces/transition-props.ts:35](https://github.com/DRincs-Productions/pixi-vn/blob/e728006e6cc5b0b9f8f48ad09ad77827e9f650c5/src/canvas/interfaces/transition-props.ts#L35)

The first argument of an entrance transition: the alias of the canvas element, which is also the asset
to show, or `{ alias, component }` to show a different asset (or an existing canvas element) under that
alias.

## Union Members

`string`

***

### Type Literal

\{ `alias`: `string`; `component?`: [`TransitionComponent`](TransitionComponent.md); \}

#### alias

> **alias**: `string`

The unique alias of the canvas element.

#### component?

> `optional` **component?**: [`TransitionComponent`](TransitionComponent.md)

What to show under `alias`. Without it, `alias` is used as the asset alias or URL.

## Example

```ts
transitions.moveIn("liam", { duration: 0.5 });
transitions.moveIn({ alias: "liam", component: "liam-smile" }, { duration: 0.5 });
```
