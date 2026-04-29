[**@drincs/pixi-vn**](../../README.md)

***

[@drincs/pixi-vn](../../README.md) / [pixi-js](../README.md) / accessibilityTarget

# Variable: accessibilityTarget

> `const` **accessibilityTarget**: `AccessibleTarget`

Defined in: node\_modules/pixi.js/lib/accessibility/accessibilityTarget.d.ts:155

**`Internal`**

Default property values of accessible objects
used by [AccessibilitySystem](../classes/AccessibilitySystem.md).

## Example

```ts
import { accessibleTarget } from 'pixi.js';

function MyObject() {}
Object.assign(MyObject.prototype, accessibleTarget);
```
