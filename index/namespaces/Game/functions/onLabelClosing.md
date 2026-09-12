[**@drincs/pixi-vn**](../../../../index.md)

***

[@drincs/pixi-vn](../../../../modules.md) / [index](../../../index.md) / [Game](../index.md) / onLabelClosing

# Function: onLabelClosing()

> **onLabelClosing**(`value`): `void`

Defined in: [src/index.ts:439](https://github.com/DRincs-Productions/pixi-vn/blob/42740243bb158d7dd90787eac6f766a8866b6d14/src/index.ts#L439)

Is a function that will be executed every time the current label is about to close because it
naturally ran out of steps and control is returning to the label that called it.

By default (when this is not set), the label closes immediately, exactly like before this hook
existed. If you set it, you take control: call `defaultClose()` yourself whenever you actually
want the label to close — right away, or later (e.g. on a subsequent player action in your
template). Until `defaultClose()` is called, the label stays open and narration does not
continue into the parent label.

This does not fire for a `jump` or a choice's `closeCurrentLabel` option - those close the
current label as part of starting a new one, so [onLabelStarting](onLabelStarting.md) already covers
deferring them.

## Parameters

### value

(`labelId`, `props`, `defaultClose`) => [`StepLabelResultType`](../../../type-aliases/StepLabelResultType.md) \| `Promise`\<[`StepLabelResultType`](../../../type-aliases/StepLabelResultType.md)\>

## Returns

`void`

## Example

```ts
Game.onLabelClosing((labelId, props, defaultClose) => {
    pendingLabelClose = defaultClose; // keep it for later, don't run it now
})
```
