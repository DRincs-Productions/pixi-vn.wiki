[**@drincs/pixi-vn**](../../../../index.md)

***

[@drincs/pixi-vn](../../../../modules.md) / [index](../../../index.md) / [Game](../index.md) / testing

# Variable: testing

> `const` **testing**: `object`

Defined in: [src/index.ts:565](https://github.com/DRincs-Productions/pixi-vn/blob/0d309c5a4266b06dae75ef8614ecefb32041c5d4/src/index.ts#L565)

Lets an AI agent (or any external script/browser console) drive and inspect a running game
through `window`, without needing to know the app's own UI wiring. Not enabled by default —
something must opt in, typically only in development. Two pieces are needed:
- `enable()`/`disable()` turn the `window` bridge on/off — the `@drincs/pixi-vn/vite` plugin's
  `testing` option does this automatically while its dev server is running, with no extra code.
- `setProps(props)` keeps the live app props (`navigate`/`t`/`toast`/etc.) available to every
  action — call it unconditionally from wherever your app builds those props (e.g. at the end
  of a `useGameProps()`-style hook), since every action needs up-to-date props whether or not
  testing happens to be enabled right now.
- `setActions(actions)` is optional: if the app wraps `narration`/`stepHistory` in its own
  functions to handle UI-only concerns (a loading indicator, blocking while a menu is open,
  refreshing cached interface data, ...), it can register those functions so `continue()`,
  `goBack()`, `selectChoice()`, `start()`, `jump()` and `call()` drive the game through them
  instead of calling `narration`/`stepHistory` directly — same as a real player action would.
See the `pixi-vn-testing` skill for the full guide (activation patterns, the complete command
surface, and cookbook snippets for a browser-driven test session).

## Type Declaration

### disable

> **disable**: () => `void`

Disables a session started with `enable`: removes the error handler and, if it's
still the current value, deletes `window[windowKey]`. No-op if testing isn't enabled.

#### Returns

`void`

### enable

> **enable**: \<`T`\>(`options?`) => [`GameTestingAPI`](../../../interfaces/GameTestingAPI.md)\<*typeof* [`Game`](../index.md), `T`\>

Enables the testing API: builds it, attaches it to `window[windowKey]` (default
`"pixiVN"`), and returns it. Calling this again replaces the previous session.

#### Type Parameters

##### T

`T` *extends* `object` = \{ \}

#### Parameters

##### options?

###### windowKey?

`string`

The property name to attach the API under on `window`.

#### Returns

[`GameTestingAPI`](../../../interfaces/GameTestingAPI.md)\<*typeof* [`Game`](../index.md), `T`\>

#### Default

```ts
"pixiVN"
```

### isEnabled

> **isEnabled**: () => `boolean`

Whether a testing session is currently active.

#### Returns

`boolean`

### setActions

> **setActions**: \<`T`\>(`actions`) => `void`

Registers the app's own narration functions so [GameTestingAPI](../../../interfaces/GameTestingAPI.md)'s `continue`,
`goBack`, `selectChoice`, `start`, `jump` and `call` call them instead of going straight to
`narration`/`stepHistory` — useful when the app wraps those with UI-only concerns (e.g. a
loading indicator, blocking while a menu is open, refreshing cached interface data) that a
test session driving the game through `window` should also go through, exactly like a real
player action would. Safe to call whether or not testing is currently `enable`d, and
safe to call again to update the registered functions (e.g. when they close over fresh
props). Persists across `disable`/`enable`, same as `setProps`.

#### Type Parameters

##### T

`T` *extends* `object` = \{ \}

#### Parameters

##### actions

[`GameTestingActions`](../../../interfaces/GameTestingActions.md)\<`T`\>

The app's own narration functions to use in place of the defaults. Pass `{}`
(or omit an action) to keep/restore the default behavior for that action.

#### Returns

`void`

### setProps

> **setProps**: \<`T`\>(`props`) => `void`

Updates the live props every [GameTestingAPI](../../../interfaces/GameTestingAPI.md) action merges `extraProps` on top of.
Call this unconditionally from wherever your app builds its `StepLabelProps` (e.g. the end
of a `useGameProps()`-style hook that already runs throughout the app) — it's a cheap
assignment, safe to call whether or not testing is currently `enable`d.

#### Type Parameters

##### T

`T` *extends* `object` = \{ \}

#### Parameters

##### props

[`StepLabelPropsType`](../../../type-aliases/StepLabelPropsType.md)\<`T`\>

The app's current `StepLabelProps` (the same object your UI passes to
`narration.continue`/`Game.start`).

#### Returns

`void`
