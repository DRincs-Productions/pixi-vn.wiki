[**@drincs/pixi-vn**](../../README.md)

***

[@drincs/pixi-vn](../../README.md) / [pixi-js](../README.md) / LoaderParserPriority

# Enumeration: LoaderParserPriority

Defined in: node\_modules/pixi.js/lib/assets/loader/parsers/LoaderParser.d.ts:11

The extension priority for loader parsers.
Helpful when managing multiple parsers that share the same extension test.
The higher priority parsers will be checked first.

## Advanced

## Enumeration Members

### High

> **High**: `2`

Defined in: node\_modules/pixi.js/lib/assets/loader/parsers/LoaderParser.d.ts:17

Specific texture types: svg, png, ktx, dds, basis

***

### Low

> **Low**: `0`

Defined in: node\_modules/pixi.js/lib/assets/loader/parsers/LoaderParser.d.ts:13

Generic parsers: txt, json, webfonts

***

### Normal

> **Normal**: `1`

Defined in: node\_modules/pixi.js/lib/assets/loader/parsers/LoaderParser.d.ts:15

PixiJS assets with generic extensions: spritesheets, bitmapfonts
