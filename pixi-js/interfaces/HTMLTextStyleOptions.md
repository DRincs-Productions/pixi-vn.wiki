[**@drincs/pixi-vn**](../../README.md)

***

[@drincs/pixi-vn](../../README.md) / [pixi-js](../README.md) / HTMLTextStyleOptions

# Interface: HTMLTextStyleOptions

Defined in: node\_modules/pixi.js/lib/scene/text-html/HTMLTextStyle.d.ts:38

Options for HTML text style, extends standard text styling with HTML-specific capabilities.
Omits certain base text properties that don't apply to HTML rendering.

## Example

```ts
// Basic HTML text style
const text = new HTMLText({
    text: '<p>Hello World</p>',
    style: {
        fontSize: 24,
        fill: '#ff0000',
        fontFamily: 'Arial',
        align: 'center'
    }
});

// Custom tag styling
const taggedText = new HTMLText({
    text: '<custom>Custom Tag</custom>',
    style: {
        fontSize: 16,
        tagStyles: {
            custom: {
                fontSize: 32,
                fill: '#00ff00',
                fontStyle: 'italic'
            }
        }
    }
});
```

## Standard

## Extends

- `Omit`\<[`TextStyleOptions`](TextStyleOptions.md), `"leading"` \| `"textBaseline"` \| `"trim"` \| `"filters"`\>

## Properties

### align?

> `optional` **align?**: [`TextStyleAlign`](../type-aliases/TextStyleAlign.md)

Defined in: node\_modules/pixi.js/lib/scene/text/TextStyle.d.ts:481

Alignment for multiline text, does not affect single line text

#### Default

```ts
'left'
```

#### Inherited from

[`TextStyleOptions`](TextStyleOptions.md).[`align`](TextStyleOptions.md#align)

***

### breakWords?

> `optional` **breakWords?**: `boolean`

Defined in: node\_modules/pixi.js/lib/scene/text/TextStyle.d.ts:496

Whether to allow line breaks within words.
Requires wordWrap to be true.

#### Example

```ts
// Enable word breaking
const style = new TextStyle({
   breakWords: true,
   wordWrap: true,
   wordWrapWidth: 200
});
```

#### Default

```ts
false
```

#### Inherited from

[`TextStyleOptions`](TextStyleOptions.md).[`breakWords`](TextStyleOptions.md#breakwords)

***

### cssOverrides?

> `optional` **cssOverrides?**: `string`[]

Defined in: node\_modules/pixi.js/lib/scene/text-html/HTMLTextStyle.d.ts:44

List of CSS style overrides to apply to the HTML text.
These styles are added after the built-in styles and can override any default styling.

#### Advanced

***

### dropShadow?

> `optional` **dropShadow?**: `boolean` \| `Partial`\<[`TextDropShadow`](../type-aliases/TextDropShadow.md)\>

Defined in: node\_modules/pixi.js/lib/scene/text/TextStyle.d.ts:502

Drop shadow configuration for the text.
Can be boolean or a TextDropShadow object.

#### Default

```ts
null
```

#### Inherited from

[`TextStyleOptions`](TextStyleOptions.md).[`dropShadow`](TextStyleOptions.md#dropshadow)

***

### fill?

> `optional` **fill?**: [`FillInput`](../type-aliases/FillInput.md)

Defined in: node\_modules/pixi.js/lib/scene/text/TextStyle.d.ts:508

Fill style for the text.
Can be a color, gradient, or pattern.

#### Default

```ts
'black'
```

#### Inherited from

[`TextStyleOptions`](TextStyleOptions.md).[`fill`](TextStyleOptions.md#fill)

***

### fontFamily?

> `optional` **fontFamily?**: `string` \| `string`[]

Defined in: node\_modules/pixi.js/lib/scene/text/TextStyle.d.ts:521

Font family or families to use.
Can be single name or array of fallbacks.

#### Example

```ts
// Single font family
fontFamily: 'Arial'
// Multiple font families
fontFamily: ['Helvetica', 'Arial', 'sans-serif']
```

#### Default

```ts
'Arial'
```

#### Inherited from

[`TextStyleOptions`](TextStyleOptions.md).[`fontFamily`](TextStyleOptions.md#fontfamily)

***

### fontSize?

> `optional` **fontSize?**: `string` \| `number`

Defined in: node\_modules/pixi.js/lib/scene/text/TextStyle.d.ts:538

Font size in pixels or as string.

Equivalents are '26px','20pt','160%' or '1.6em')

#### Example

```ts
// Numeric size
fontSize: 26
// String size
fontSize: '26px'
// Percentage size
fontSize: '160%' // 1.6 times the parent element's font size
// Em size
fontSize: '1.6em' // 1.6 times the parent element's font size
@default 26

#### Inherited from

[`TextStyleOptions`](TextStyleOptions.md).[`fontSize`](TextStyleOptions.md#fontsize)

***

### fontStyle?

> `optional` **fontStyle?**: [`TextStyleFontStyle`](../type-aliases/TextStyleFontStyle.md)

Defined in: node\_modules/pixi.js/lib/scene/text/TextStyle.d.ts:543

Font style (normal, italic, oblique).

#### Default

```ts
'normal'
```

#### Inherited from

[`TextStyleOptions`](TextStyleOptions.md).[`fontStyle`](TextStyleOptions.md#fontstyle)

***

### fontVariant?

> `optional` **fontVariant?**: [`TextStyleFontVariant`](../type-aliases/TextStyleFontVariant.md)

Defined in: node\_modules/pixi.js/lib/scene/text/TextStyle.d.ts:548

Font variant (normal, small-caps).

#### Default

```ts
'normal'
```

#### Inherited from

[`TextStyleOptions`](TextStyleOptions.md).[`fontVariant`](TextStyleOptions.md#fontvariant)

***

### fontWeight?

> `optional` **fontWeight?**: [`TextStyleFontWeight`](../type-aliases/TextStyleFontWeight.md)

Defined in: node\_modules/pixi.js/lib/scene/text/TextStyle.d.ts:553

Font weight (normal, bold, bolder, lighter, 100-900).

#### Default

```ts
'normal'
```

#### Inherited from

[`TextStyleOptions`](TextStyleOptions.md).[`fontWeight`](TextStyleOptions.md#fontweight)

***

### letterSpacing?

> `optional` **letterSpacing?**: `number`

Defined in: node\_modules/pixi.js/lib/scene/text/TextStyle.d.ts:557

The amount of spacing between letters, default is 0

#### Inherited from

[`TextStyleOptions`](TextStyleOptions.md).[`letterSpacing`](TextStyleOptions.md#letterspacing)

***

### lineHeight?

> `optional` **lineHeight?**: `number`

Defined in: node\_modules/pixi.js/lib/scene/text/TextStyle.d.ts:559

The line height, a number that represents the vertical space that a letter uses

#### Inherited from

[`TextStyleOptions`](TextStyleOptions.md).[`lineHeight`](TextStyleOptions.md#lineheight)

***

### padding?

> `optional` **padding?**: `number`

Defined in: node\_modules/pixi.js/lib/scene/text/TextStyle.d.ts:566

Padding around the text.

Occasionally some fonts are cropped. Adding some padding will prevent this from
happening by adding padding to all sides of the text.

#### Inherited from

[`TextStyleOptions`](TextStyleOptions.md).[`padding`](TextStyleOptions.md#padding)

***

### stroke?

> `optional` **stroke?**: [`StrokeInput`](../type-aliases/StrokeInput.md)

Defined in: node\_modules/pixi.js/lib/scene/text/TextStyle.d.ts:571

Stroke style for text outline.

#### Default

```ts
null
```

#### Inherited from

[`TextStyleOptions`](TextStyleOptions.md).[`stroke`](TextStyleOptions.md#stroke)

***

### tagStyles?

> `optional` **tagStyles?**: `Record`\<`string`, `HTMLTextStyleOptions`\>

Defined in: node\_modules/pixi.js/lib/scene/text-html/HTMLTextStyle.d.ts:73

Custom styles to apply to specific HTML tags.
Allows for consistent styling of custom elements without CSS overrides.

#### Example

```ts
const text = new HTMLText({
    text: `
        <red>Main Title</red>
        <grey>The subtitle</grey>
        <blue>Regular content text</blue>
    `,
    style: {
        tagStyles: {
            red: {
                fill: '#ff0000',
            },
            grey: {
                fill: '#666666',
            },
            blue: {
                fill: 'blue',
            }
        }
    }
});
```

#### Standard

#### Overrides

[`TextStyleOptions`](TextStyleOptions.md).[`tagStyles`](TextStyleOptions.md#tagstyles)

***

### whiteSpace?

> `optional` **whiteSpace?**: [`TextStyleWhiteSpace`](../type-aliases/TextStyleWhiteSpace.md)

Defined in: node\_modules/pixi.js/lib/scene/text/TextStyle.d.ts:589

How to handle whitespace.

It needs wordWrap to be set to true for this to have an effect.

#### Default

```ts
'pre'
```

#### Inherited from

[`TextStyleOptions`](TextStyleOptions.md).[`whiteSpace`](TextStyleOptions.md#whitespace)

***

### wordWrap?

> `optional` **wordWrap?**: `boolean`

Defined in: node\_modules/pixi.js/lib/scene/text/TextStyle.d.ts:591

Indicates if word wrap should be used

#### Inherited from

[`TextStyleOptions`](TextStyleOptions.md).[`wordWrap`](TextStyleOptions.md#wordwrap)

***

### wordWrapWidth?

> `optional` **wordWrapWidth?**: `number`

Defined in: node\_modules/pixi.js/lib/scene/text/TextStyle.d.ts:593

The width at which text will wrap, it needs wordWrap to be set to true

#### Inherited from

[`TextStyleOptions`](TextStyleOptions.md).[`wordWrapWidth`](TextStyleOptions.md#wordwrapwidth)
