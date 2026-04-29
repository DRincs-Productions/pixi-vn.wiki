[**@drincs/pixi-vn**](../../README.md)

***

[@drincs/pixi-vn](../../README.md) / [pixi-js](../README.md) / ContainerEvents

# Interface: ContainerEvents\<C\>

Defined in: node\_modules/pixi.js/lib/scene/container/Container.d.ts:59

Events that can be emitted by a Container. These events provide lifecycle hooks and notifications
for container state changes.

## Example

```ts
import { Container, Sprite } from 'pixi.js';

// Setup container with event listeners
const container = new Container();

// Listen for child additions
container.on('childAdded', (child, container, index) => {
    console.log(`Child added at index ${index}:`, child);
});

// Listen for child removals
container.on('childRemoved', (child, container, index) => {
    console.log(`Child removed from index ${index}:`, child);
});

// Listen for when container is added to parent
container.on('added', (parent) => {
    console.log('Added to parent:', parent);
});

// Listen for when container is removed from parent
container.on('removed', (parent) => {
    console.log('Removed from parent:', parent);
});

// Listen for container destruction
container.on('destroyed', (container) => {
    console.log('Container destroyed:', container);
});
```

## Standard

## Extends

- `ContainerEvents`

## Type Parameters

### C

`C` *extends* [`ContainerChild`](../type-aliases/ContainerChild.md)

## Properties

### added

> **added**: \[[`Container`](../classes/Container.md)\<[`ContainerChild`](../type-aliases/ContainerChild.md)\>\]

Defined in: node\_modules/pixi.js/lib/scene/container/Container.d.ts:73

Emitted when this container is added to a new container.
Useful for setting up parent-specific behaviors.

#### Param

The parent container this was added to

#### Example

```ts
const child = new Container();
child.on('added', (parent) => {
    console.log('Child added to parent:', parent.label);
});
parentContainer.addChild(child);
```

***

### childAdded

> **childAdded**: \[`C`, [`Container`](../classes/Container.md)\<[`ContainerChild`](../type-aliases/ContainerChild.md)\>, `number`\]

Defined in: node\_modules/pixi.js/lib/scene/container/Container.d.ts:88

Emitted when a child is added to this container.
Useful for tracking container composition changes.

#### Param

The child that was added

#### Param

The container the child was added to (this container)

#### Param

The index at which the child was added

#### Example

```ts
const parent = new Container();
parent.on('childAdded', (child, container, index) => {
    console.log(`New child at index ${index}:`, child);
});
```

***

### childRemoved

> **childRemoved**: \[`C`, [`Container`](../classes/Container.md)\<[`ContainerChild`](../type-aliases/ContainerChild.md)\>, `number`\]

Defined in: node\_modules/pixi.js/lib/scene/container/Container.d.ts:116

Emitted when a child is removed from this container.
Useful for cleanup and maintaining container state.

#### Param

The child that was removed

#### Param

The container the child was removed from (this container)

#### Param

The index from which the child was removed

#### Example

```ts
const parent = new Container();
parent.on('childRemoved', (child, container, index) => {
    console.log(`Child removed from index ${index}:`, child);
});
```

***

### click

> **click**: \[[`FederatedPointerEvent`](../classes/FederatedPointerEvent.md)\]

#### Inherited from

`PixiMixins.ContainerEvents.click`

***

### clickcapture

> **clickcapture**: \[[`FederatedPointerEvent`](../classes/FederatedPointerEvent.md)\]

#### Inherited from

`PixiMixins.ContainerEvents.clickcapture`

***

### destroyed

> **destroyed**: \[[`Container`](../classes/Container.md)\<[`ContainerChild`](../type-aliases/ContainerChild.md)\>\]

Defined in: node\_modules/pixi.js/lib/scene/container/Container.d.ts:129

Emitted when the container is destroyed.
Useful for final cleanup and resource management.

#### Param

The container that was destroyed

#### Example

```ts
const container = new Container();
container.on('destroyed', (container) => {
    console.log('Container destroyed:', container.label);
});
```

***

### globalmousemove

> **globalmousemove**: \[[`FederatedPointerEvent`](../classes/FederatedPointerEvent.md)\]

Defined in: node\_modules/pixi.js/lib/events/FederatedEventMap.d.ts:46

#### Inherited from

`PixiMixins.ContainerEvents.globalmousemove`

***

### globalpointermove

> **globalpointermove**: \[[`FederatedPointerEvent`](../classes/FederatedPointerEvent.md)\]

Defined in: node\_modules/pixi.js/lib/events/FederatedEventMap.d.ts:47

#### Inherited from

`PixiMixins.ContainerEvents.globalpointermove`

***

### globaltouchmove

> **globaltouchmove**: \[[`FederatedPointerEvent`](../classes/FederatedPointerEvent.md)\]

Defined in: node\_modules/pixi.js/lib/events/FederatedEventMap.d.ts:48

#### Inherited from

`PixiMixins.ContainerEvents.globaltouchmove`

***

### mousedown

> **mousedown**: \[[`FederatedPointerEvent`](../classes/FederatedPointerEvent.md)\]

#### Inherited from

`PixiMixins.ContainerEvents.mousedown`

***

### mousedowncapture

> **mousedowncapture**: \[[`FederatedPointerEvent`](../classes/FederatedPointerEvent.md)\]

#### Inherited from

`PixiMixins.ContainerEvents.mousedowncapture`

***

### mouseenter

> **mouseenter**: \[[`FederatedPointerEvent`](../classes/FederatedPointerEvent.md)\]

#### Inherited from

`PixiMixins.ContainerEvents.mouseenter`

***

### mouseentercapture

> **mouseentercapture**: \[[`FederatedPointerEvent`](../classes/FederatedPointerEvent.md)\]

#### Inherited from

`PixiMixins.ContainerEvents.mouseentercapture`

***

### mouseleave

> **mouseleave**: \[[`FederatedPointerEvent`](../classes/FederatedPointerEvent.md)\]

#### Inherited from

`PixiMixins.ContainerEvents.mouseleave`

***

### mouseleavecapture

> **mouseleavecapture**: \[[`FederatedPointerEvent`](../classes/FederatedPointerEvent.md)\]

#### Inherited from

`PixiMixins.ContainerEvents.mouseleavecapture`

***

### mousemove

> **mousemove**: \[[`FederatedPointerEvent`](../classes/FederatedPointerEvent.md)\]

#### Inherited from

`PixiMixins.ContainerEvents.mousemove`

***

### mousemovecapture

> **mousemovecapture**: \[[`FederatedPointerEvent`](../classes/FederatedPointerEvent.md)\]

#### Inherited from

`PixiMixins.ContainerEvents.mousemovecapture`

***

### mouseout

> **mouseout**: \[[`FederatedPointerEvent`](../classes/FederatedPointerEvent.md)\]

#### Inherited from

`PixiMixins.ContainerEvents.mouseout`

***

### mouseoutcapture

> **mouseoutcapture**: \[[`FederatedPointerEvent`](../classes/FederatedPointerEvent.md)\]

#### Inherited from

`PixiMixins.ContainerEvents.mouseoutcapture`

***

### mouseover

> **mouseover**: \[[`FederatedPointerEvent`](../classes/FederatedPointerEvent.md)\]

#### Inherited from

`PixiMixins.ContainerEvents.mouseover`

***

### mouseovercapture

> **mouseovercapture**: \[[`FederatedPointerEvent`](../classes/FederatedPointerEvent.md)\]

#### Inherited from

`PixiMixins.ContainerEvents.mouseovercapture`

***

### mouseup

> **mouseup**: \[[`FederatedPointerEvent`](../classes/FederatedPointerEvent.md)\]

#### Inherited from

`PixiMixins.ContainerEvents.mouseup`

***

### mouseupcapture

> **mouseupcapture**: \[[`FederatedPointerEvent`](../classes/FederatedPointerEvent.md)\]

#### Inherited from

`PixiMixins.ContainerEvents.mouseupcapture`

***

### mouseupoutside

> **mouseupoutside**: \[[`FederatedPointerEvent`](../classes/FederatedPointerEvent.md)\]

#### Inherited from

`PixiMixins.ContainerEvents.mouseupoutside`

***

### mouseupoutsidecapture

> **mouseupoutsidecapture**: \[[`FederatedPointerEvent`](../classes/FederatedPointerEvent.md)\]

#### Inherited from

`PixiMixins.ContainerEvents.mouseupoutsidecapture`

***

### pointercancel

> **pointercancel**: \[[`FederatedPointerEvent`](../classes/FederatedPointerEvent.md)\]

#### Inherited from

`PixiMixins.ContainerEvents.pointercancel`

***

### pointercancelcapture

> **pointercancelcapture**: \[[`FederatedPointerEvent`](../classes/FederatedPointerEvent.md)\]

#### Inherited from

`PixiMixins.ContainerEvents.pointercancelcapture`

***

### pointerdown

> **pointerdown**: \[[`FederatedPointerEvent`](../classes/FederatedPointerEvent.md)\]

#### Inherited from

`PixiMixins.ContainerEvents.pointerdown`

***

### pointerdowncapture

> **pointerdowncapture**: \[[`FederatedPointerEvent`](../classes/FederatedPointerEvent.md)\]

#### Inherited from

`PixiMixins.ContainerEvents.pointerdowncapture`

***

### pointerenter

> **pointerenter**: \[[`FederatedPointerEvent`](../classes/FederatedPointerEvent.md)\]

#### Inherited from

`PixiMixins.ContainerEvents.pointerenter`

***

### pointerentercapture

> **pointerentercapture**: \[[`FederatedPointerEvent`](../classes/FederatedPointerEvent.md)\]

#### Inherited from

`PixiMixins.ContainerEvents.pointerentercapture`

***

### pointerleave

> **pointerleave**: \[[`FederatedPointerEvent`](../classes/FederatedPointerEvent.md)\]

#### Inherited from

`PixiMixins.ContainerEvents.pointerleave`

***

### pointerleavecapture

> **pointerleavecapture**: \[[`FederatedPointerEvent`](../classes/FederatedPointerEvent.md)\]

#### Inherited from

`PixiMixins.ContainerEvents.pointerleavecapture`

***

### pointermove

> **pointermove**: \[[`FederatedPointerEvent`](../classes/FederatedPointerEvent.md)\]

#### Inherited from

`PixiMixins.ContainerEvents.pointermove`

***

### pointermovecapture

> **pointermovecapture**: \[[`FederatedPointerEvent`](../classes/FederatedPointerEvent.md)\]

#### Inherited from

`PixiMixins.ContainerEvents.pointermovecapture`

***

### pointerout

> **pointerout**: \[[`FederatedPointerEvent`](../classes/FederatedPointerEvent.md)\]

#### Inherited from

`PixiMixins.ContainerEvents.pointerout`

***

### pointeroutcapture

> **pointeroutcapture**: \[[`FederatedPointerEvent`](../classes/FederatedPointerEvent.md)\]

#### Inherited from

`PixiMixins.ContainerEvents.pointeroutcapture`

***

### pointerover

> **pointerover**: \[[`FederatedPointerEvent`](../classes/FederatedPointerEvent.md)\]

#### Inherited from

`PixiMixins.ContainerEvents.pointerover`

***

### pointerovercapture

> **pointerovercapture**: \[[`FederatedPointerEvent`](../classes/FederatedPointerEvent.md)\]

#### Inherited from

`PixiMixins.ContainerEvents.pointerovercapture`

***

### pointertap

> **pointertap**: \[[`FederatedPointerEvent`](../classes/FederatedPointerEvent.md)\]

#### Inherited from

`PixiMixins.ContainerEvents.pointertap`

***

### pointertapcapture

> **pointertapcapture**: \[[`FederatedPointerEvent`](../classes/FederatedPointerEvent.md)\]

#### Inherited from

`PixiMixins.ContainerEvents.pointertapcapture`

***

### pointerup

> **pointerup**: \[[`FederatedPointerEvent`](../classes/FederatedPointerEvent.md)\]

#### Inherited from

`PixiMixins.ContainerEvents.pointerup`

***

### pointerupcapture

> **pointerupcapture**: \[[`FederatedPointerEvent`](../classes/FederatedPointerEvent.md)\]

#### Inherited from

`PixiMixins.ContainerEvents.pointerupcapture`

***

### pointerupoutside

> **pointerupoutside**: \[[`FederatedPointerEvent`](../classes/FederatedPointerEvent.md)\]

#### Inherited from

`PixiMixins.ContainerEvents.pointerupoutside`

***

### pointerupoutsidecapture

> **pointerupoutsidecapture**: \[[`FederatedPointerEvent`](../classes/FederatedPointerEvent.md)\]

#### Inherited from

`PixiMixins.ContainerEvents.pointerupoutsidecapture`

***

### removed

> **removed**: \[[`Container`](../classes/Container.md)\<[`ContainerChild`](../type-aliases/ContainerChild.md)\>\]

Defined in: node\_modules/pixi.js/lib/scene/container/Container.d.ts:101

Emitted when this container is removed from its parent.
Useful for cleanup and state management.

#### Param

The parent container this was removed from

#### Example

```ts
const child = new Container();
child.on('removed', (oldParent) => {
    console.log('Child removed from parent:', oldParent.label);
});
```

***

### rightclick

> **rightclick**: \[[`FederatedPointerEvent`](../classes/FederatedPointerEvent.md)\]

#### Inherited from

`PixiMixins.ContainerEvents.rightclick`

***

### rightclickcapture

> **rightclickcapture**: \[[`FederatedPointerEvent`](../classes/FederatedPointerEvent.md)\]

#### Inherited from

`PixiMixins.ContainerEvents.rightclickcapture`

***

### rightdown

> **rightdown**: \[[`FederatedPointerEvent`](../classes/FederatedPointerEvent.md)\]

#### Inherited from

`PixiMixins.ContainerEvents.rightdown`

***

### rightdowncapture

> **rightdowncapture**: \[[`FederatedPointerEvent`](../classes/FederatedPointerEvent.md)\]

#### Inherited from

`PixiMixins.ContainerEvents.rightdowncapture`

***

### rightup

> **rightup**: \[[`FederatedPointerEvent`](../classes/FederatedPointerEvent.md)\]

#### Inherited from

`PixiMixins.ContainerEvents.rightup`

***

### rightupcapture

> **rightupcapture**: \[[`FederatedPointerEvent`](../classes/FederatedPointerEvent.md)\]

#### Inherited from

`PixiMixins.ContainerEvents.rightupcapture`

***

### rightupoutside

> **rightupoutside**: \[[`FederatedPointerEvent`](../classes/FederatedPointerEvent.md)\]

#### Inherited from

`PixiMixins.ContainerEvents.rightupoutside`

***

### rightupoutsidecapture

> **rightupoutsidecapture**: \[[`FederatedPointerEvent`](../classes/FederatedPointerEvent.md)\]

#### Inherited from

`PixiMixins.ContainerEvents.rightupoutsidecapture`

***

### tap

> **tap**: \[[`FederatedPointerEvent`](../classes/FederatedPointerEvent.md)\]

#### Inherited from

`PixiMixins.ContainerEvents.tap`

***

### tapcapture

> **tapcapture**: \[[`FederatedPointerEvent`](../classes/FederatedPointerEvent.md)\]

#### Inherited from

`PixiMixins.ContainerEvents.tapcapture`

***

### touchcancel

> **touchcancel**: \[[`FederatedPointerEvent`](../classes/FederatedPointerEvent.md)\]

#### Inherited from

`PixiMixins.ContainerEvents.touchcancel`

***

### touchcancelcapture

> **touchcancelcapture**: \[[`FederatedPointerEvent`](../classes/FederatedPointerEvent.md)\]

#### Inherited from

`PixiMixins.ContainerEvents.touchcancelcapture`

***

### touchend

> **touchend**: \[[`FederatedPointerEvent`](../classes/FederatedPointerEvent.md)\]

#### Inherited from

`PixiMixins.ContainerEvents.touchend`

***

### touchendcapture

> **touchendcapture**: \[[`FederatedPointerEvent`](../classes/FederatedPointerEvent.md)\]

#### Inherited from

`PixiMixins.ContainerEvents.touchendcapture`

***

### touchendoutside

> **touchendoutside**: \[[`FederatedPointerEvent`](../classes/FederatedPointerEvent.md)\]

#### Inherited from

`PixiMixins.ContainerEvents.touchendoutside`

***

### touchendoutsidecapture

> **touchendoutsidecapture**: \[[`FederatedPointerEvent`](../classes/FederatedPointerEvent.md)\]

#### Inherited from

`PixiMixins.ContainerEvents.touchendoutsidecapture`

***

### touchmove

> **touchmove**: \[[`FederatedPointerEvent`](../classes/FederatedPointerEvent.md)\]

#### Inherited from

`PixiMixins.ContainerEvents.touchmove`

***

### touchmovecapture

> **touchmovecapture**: \[[`FederatedPointerEvent`](../classes/FederatedPointerEvent.md)\]

#### Inherited from

`PixiMixins.ContainerEvents.touchmovecapture`

***

### touchstart

> **touchstart**: \[[`FederatedPointerEvent`](../classes/FederatedPointerEvent.md)\]

#### Inherited from

`PixiMixins.ContainerEvents.touchstart`

***

### touchstartcapture

> **touchstartcapture**: \[[`FederatedPointerEvent`](../classes/FederatedPointerEvent.md)\]

#### Inherited from

`PixiMixins.ContainerEvents.touchstartcapture`

***

### visibleChanged

> **visibleChanged**: \[`boolean`\]

Defined in: node\_modules/pixi.js/lib/scene/container/Container.d.ts:142

Emitted when the visible property on the container is changed.
Useful for tracking visibility changes and triggering related behaviors.

#### Param

The new visibility state of the container

#### Example

```ts
const container = new Container();
container.on('visibleChanged', (visible) => {
    console.log('Container visibility changed:', visible);
});
```

***

### wheel

> **wheel**: \[[`FederatedWheelEvent`](../classes/FederatedWheelEvent.md)\]

#### Inherited from

`PixiMixins.ContainerEvents.wheel`

***

### wheelcapture

> **wheelcapture**: \[[`FederatedWheelEvent`](../classes/FederatedWheelEvent.md)\]

#### Inherited from

`PixiMixins.ContainerEvents.wheelcapture`
