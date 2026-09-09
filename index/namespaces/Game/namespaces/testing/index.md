[**@drincs/pixi-vn**](../../../../../index.md)

***

[@drincs/pixi-vn](../../../../../modules.md) / [index](../../../../index.md) / [Game](../../index.md) / testing

# testing

Lets an AI agent (or any external script/browser console) drive and inspect a running game
through `window`, without needing to know the app's own UI wiring. Not enabled by default —
something must opt in, typically only in development. Two pieces are needed:
- `enable()`/`disable()` turn the `window` bridge on/off — the `@drincs/pixi-vn/vite` plugin's
  `testing` option does this automatically while its dev server is running, with no extra code.
- `setProps(props)` keeps the live app props (`navigate`/`t`/`toast`/etc.) available to every
  action — call it unconditionally from wherever your app builds those props (e.g. at the end
  of a `useGameProps()`-style hook), since every action needs up-to-date props whether or not
  testing happens to be enabled right now.
See the `pixi-vn-testing` skill for the full guide (activation patterns, the complete command
surface, and cookbook snippets for a browser-driven test session).

## Interfaces

- [GameTestingAPI](interfaces/GameTestingAPI.md)
- [GameTestingErrorEntry](interfaces/GameTestingErrorEntry.md)
- [GameTestingState](interfaces/GameTestingState.md)

## Functions

- [disable](functions/disable.md)
- [enable](functions/enable.md)
- [isEnabled](functions/isEnabled.md)
- [setProps](functions/setProps.md)
