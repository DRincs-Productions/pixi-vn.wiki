[**@drincs/pixi-vn**](../../README.md)

***

[@drincs/pixi-vn](../../README.md) / [pixi-js](../README.md) / parseSVGStyle

# Function: parseSVGStyle()

> **parseSVGStyle**(`svg`, `session`): [`StyleResult`](../type-aliases/StyleResult.md)

Defined in: node\_modules/pixi.js/lib/scene/graphics/shared/svg/parseSVGStyle.d.ts:80

**`Internal`**

Parses SVG style attributes and inline styles to determine fill and stroke properties.
Handles both direct attributes and CSS-style declarations in the style attribute.

## Parameters

### svg

`SVGElement`

The SVG element to parse styles from

### session

[`Session`](../interfaces/Session.md)

The current SVG parsing session containing definitions

## Returns

[`StyleResult`](../type-aliases/StyleResult.md)

An object containing the parsed fill and stroke styles
