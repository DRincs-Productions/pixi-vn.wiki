[**@drincs/pixi-vn**](../../README.md)

***

[@drincs/pixi-vn](../../README.md) / [pixi-js](../README.md) / isMobile

# Variable: isMobile

> `const` **isMobile**: [`isMobileResult`](../type-aliases/isMobileResult.md)

Defined in: node\_modules/pixi.js/lib/utils/browser/isMobile.d.ts:217

Detects whether the device is mobile and what type of mobile device it is.
Provides a comprehensive detection system for mobile platforms and devices.

## Example

```ts
import { isMobile } from 'pixi.js';

// Check specific device types
if (isMobile.apple.tablet) {
   console.log('Running on iPad');
}

// Check platform categories
if (isMobile.android.any) {
   console.log('Running on Android');
}

// Conditional rendering
if (isMobile.phone) {
   renderer.resolution = 2;
   view.style.width = '100vw';
}
```

## Remarks

- Detects all major mobile platforms
- Distinguishes between phones and tablets
- Updates when navigator changes
- Common in responsive design

## Standard

## See

[isMobileResult](../type-aliases/isMobileResult.md) For full type definition
