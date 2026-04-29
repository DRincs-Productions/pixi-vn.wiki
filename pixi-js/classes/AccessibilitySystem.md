[**@drincs/pixi-vn**](../../README.md)

***

[@drincs/pixi-vn](../../README.md) / [pixi-js](../README.md) / AccessibilitySystem

# Class: AccessibilitySystem

Defined in: node\_modules/pixi.js/lib/accessibility/AccessibilitySystem.d.ts:63

The Accessibility system provides screen reader and keyboard navigation support for PixiJS content.
It creates an accessible DOM layer over the canvas that can be controlled programmatically or through user interaction.

By default, the system activates when users press the tab key. This behavior can be customized through options:
```js
const app = new Application({
    accessibilityOptions: {
    // Enable immediately instead of waiting for tab
    enabledByDefault: true,
    // Disable tab key activation
    activateOnTab: false,
    // Show/hide accessibility divs
    debug: false,
    // Prevent accessibility from being deactivated when mouse moves
    deactivateOnMouseMove: false,
}
});
```

The system can also be controlled programmatically by accessing the `renderer.accessibility` property:
```js
app.renderer.accessibility.setAccessibilityEnabled(true);
```

To make individual containers accessible:
```js
container.accessible = true;
```
There are several properties that can be set on a Container to control its accessibility which can
be found here: [AccessibleOptions](../interfaces/AccessibleOptions.md).

## Standard

## Implements

- [`System`](../interfaces/System.md)\<[`AccessibilitySystemOptions`](../interfaces/AccessibilitySystemOptions.md)\>

## Constructors

### Constructor

> **new AccessibilitySystem**(`renderer`, `_mobileInfo?`): `AccessibilitySystem`

Defined in: node\_modules/pixi.js/lib/accessibility/AccessibilitySystem.d.ts:121

#### Parameters

##### renderer

[`Renderer`](../type-aliases/Renderer.md)

A reference to the current renderer

##### \_mobileInfo?

[`isMobileResult`](../type-aliases/isMobileResult.md)

#### Returns

`AccessibilitySystem`

## Properties

### debug

> **debug**: `boolean`

Defined in: node\_modules/pixi.js/lib/accessibility/AccessibilitySystem.d.ts:85

Whether accessibility divs are visible for debugging

***

### defaultOptions

> `static` **defaultOptions**: [`AccessibilityOptions`](../interfaces/AccessibilityOptions.md)

Defined in: node\_modules/pixi.js/lib/accessibility/AccessibilitySystem.d.ts:83

The default options used by the system.
You can set these before initializing the [Application](Application.md) to change the default behavior.

#### Example

```js
import { AccessibilitySystem } from 'pixi.js';

AccessibilitySystem.defaultOptions.enabledByDefault = true;

const app = new Application()
app.init()
```

## Accessors

### div

#### Get Signature

> **get** **div**(): `HTMLElement`

Defined in: node\_modules/pixi.js/lib/accessibility/AccessibilitySystem.d.ts:143

The DOM element that will sit over the PixiJS element. This is where the div overlays will go.

##### Returns

`HTMLElement`

***

### hookDiv

#### Get Signature

> **get** **hookDiv**(): `HTMLElement`

Defined in: node\_modules/pixi.js/lib/accessibility/AccessibilitySystem.d.ts:138

Button element for handling touch hooks.

##### Returns

`HTMLElement`

***

### isActive

#### Get Signature

> **get** **isActive**(): `boolean`

Defined in: node\_modules/pixi.js/lib/accessibility/AccessibilitySystem.d.ts:127

Value of `true` if accessibility is currently active and accessibility layers are showing.

##### Returns

`boolean`

***

### isMobileAccessibility

#### Get Signature

> **get** **isMobileAccessibility**(): `boolean`

Defined in: node\_modules/pixi.js/lib/accessibility/AccessibilitySystem.d.ts:133

Value of `true` if accessibility is enabled for touch devices.

##### Returns

`boolean`

## Methods

### destroy()

> **destroy**(): `void`

Defined in: node\_modules/pixi.js/lib/accessibility/AccessibilitySystem.d.ts:246

Destroys the accessibility system. Removes all elements and listeners.
> [!IMPORTANT] This is typically called automatically when the [Application](Application.md) is destroyed.
> A typically user should not need to call this method directly.

#### Returns

`void`

#### Implementation of

[`System`](../interfaces/System.md).[`destroy`](../interfaces/System.md#destroy)

***

### setAccessibilityEnabled()

> **setAccessibilityEnabled**(`enabled`): `void`

Defined in: node\_modules/pixi.js/lib/accessibility/AccessibilitySystem.d.ts:256

Enables or disables the accessibility system.

#### Parameters

##### enabled

`boolean`

Whether to enable or disable accessibility.

#### Returns

`void`

#### Example

```js
app.renderer.accessibility.setAccessibilityEnabled(true); // Enable accessibility
app.renderer.accessibility.setAccessibilityEnabled(false); // Disable accessibility
```
