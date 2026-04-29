[**@drincs/pixi-vn**](../../README.md)

***

[@drincs/pixi-vn](../../README.md) / [pixi-js](../README.md) / FillGradient

# Class: FillGradient

Defined in: node\_modules/pixi.js/lib/scene/graphics/shared/fill/FillGradient.d.ts:185

Class representing a gradient fill that can be used to fill shapes and text.
Supports both linear and radial gradients with multiple color stops.

For linear gradients, color stops define colors and positions (0 to 1) along a line from start point (x0,y0)
to end point (x1,y1).

For radial gradients, color stops define colors between two circles - an inner circle centered at (x0,y0) with radius r0,
and an outer circle centered at (x1,y1) with radius r1.

## Example

```ts
// Create a vertical linear gradient from red to blue
const linearGradient = new FillGradient({
    type: 'linear',
    start: { x: 0, y: 0 },  // Start at top
    end: { x: 0, y: 1 },    // End at bottom
    colorStops: [
        { offset: 0, color: 'red' },   // Red at start
        { offset: 1, color: 'blue' }   // Blue at end
    ],
    // Use normalized coordinate system where (0,0) is the top-left and (1,1) is the bottom-right of the shape
    textureSpace: 'local'
});

// Create a radial gradient from yellow center to green edge
const radialGradient = new FillGradient({
    type: 'radial',
    center: { x: 0.5, y: 0.5 },
    innerRadius: 0,
    outerCenter: { x: 0.5, y: 0.5 },
    outerRadius: 0.5,
    colorStops: [
        { offset: 0, color: 'yellow' }, // Center color
        { offset: 1, color: 'green' }   // Edge color
    ],
    // Use normalized coordinate system where (0,0) is the top-left and (1,1) is the bottom-right of the shape
    textureSpace: 'local'
});

// Create a rainbow linear gradient in global coordinates
const globalGradient = new FillGradient({
    type: 'linear',
    start: { x: 0, y: 0 },
    end: { x: 100, y: 0 },
    colorStops: [
        { offset: 0, color: 0xff0000 },    // Red
        { offset: 0.33, color: 0x00ff00 }, // Green
        { offset: 0.66, color: 0x0000ff }, // Blue
        { offset: 1, color: 0xff00ff }     // Purple
    ],
    textureSpace: 'global'  // Use world coordinates
});

// Create an offset radial gradient
const offsetRadial = new FillGradient({
    type: 'radial',
    center: { x: 0.3, y: 0.3 },
    innerRadius: 0.1,
    outerCenter: { x: 0.5, y: 0.5 },
    outerRadius: 0.5,
    colorStops: [
        { offset: 0, color: 'white' },
        { offset: 1, color: 'black' }
    ],
    // Use normalized coordinate system where (0,0) is the top-left and (1,1) is the bottom-right of the shape
    textureSpace: 'local'
});
```

Internally this creates a  texture of the gradient then applies a
transform to it to give it the correct size and angle.

This means that it's important to destroy a gradient when it is no longer needed
to avoid memory leaks.

If you want to animate a gradient then it's best to modify and update an existing one
rather than creating a whole new one each time. That or use a custom shader.

## Standard

## Implements

- `CanvasGradient`

## Constructors

### Constructor

> **new FillGradient**(`options`): `FillGradient`

Defined in: node\_modules/pixi.js/lib/scene/graphics/shared/fill/FillGradient.d.ts:239

Creates a new gradient fill. The constructor behavior changes based on the gradient type.

#### Parameters

##### options

[`GradientOptions`](../type-aliases/GradientOptions.md)

The options for the gradient

#### Returns

`FillGradient`

#### See

 - [LinearGradientOptions](../interfaces/LinearGradientOptions.md)
 - [RadialGradientOptions](../interfaces/RadialGradientOptions.md)

## Properties

### \_tick

> **\_tick**: `number`

Defined in: node\_modules/pixi.js/lib/scene/graphics/shared/fill/FillGradient.d.ts:200

**`Internal`**

Internal tick counter to track changes in the gradient.
This is used to invalidate the gradient when the texture changes.

***

### center

> **center**: [`PointData`](../interfaces/PointData.md)

Defined in: node\_modules/pixi.js/lib/scene/graphics/shared/fill/FillGradient.d.ts:222

The center point of the inner circle of the radial gradient

***

### colorStops

> **colorStops**: `object`[]

Defined in: node\_modules/pixi.js/lib/scene/graphics/shared/fill/FillGradient.d.ts:208

Array of color stops defining the gradient

#### color

> **color**: `string`

#### offset

> **offset**: `number`

***

### end

> **end**: [`PointData`](../interfaces/PointData.md)

Defined in: node\_modules/pixi.js/lib/scene/graphics/shared/fill/FillGradient.d.ts:218

The end point of the linear gradient

***

### innerRadius

> **innerRadius**: `number`

Defined in: node\_modules/pixi.js/lib/scene/graphics/shared/fill/FillGradient.d.ts:226

The radius of the inner circle of the radial gradient

***

### outerCenter

> **outerCenter**: [`PointData`](../interfaces/PointData.md)

Defined in: node\_modules/pixi.js/lib/scene/graphics/shared/fill/FillGradient.d.ts:224

The center point of the outer circle of the radial gradient

***

### outerRadius

> **outerRadius**: `number`

Defined in: node\_modules/pixi.js/lib/scene/graphics/shared/fill/FillGradient.d.ts:228

The radius of the outer circle of the radial gradient

***

### rotation

> **rotation**: `number`

Defined in: node\_modules/pixi.js/lib/scene/graphics/shared/fill/FillGradient.d.ts:232

The rotation of the radial gradient

***

### scale

> **scale**: `number`

Defined in: node\_modules/pixi.js/lib/scene/graphics/shared/fill/FillGradient.d.ts:230

The scale of the radial gradient

***

### start

> **start**: [`PointData`](../interfaces/PointData.md)

Defined in: node\_modules/pixi.js/lib/scene/graphics/shared/fill/FillGradient.d.ts:216

The start point of the linear gradient

***

### texture

> **texture**: [`Texture`](Texture.md)

Defined in: node\_modules/pixi.js/lib/scene/graphics/shared/fill/FillGradient.d.ts:204

Internal texture used to render the gradient

***

### textureSpace

> **textureSpace**: [`TextureSpace`](../type-aliases/TextureSpace.md)

Defined in: node\_modules/pixi.js/lib/scene/graphics/shared/fill/FillGradient.d.ts:213

Whether gradient coordinates are in local or global space

***

### transform

> **transform**: [`Matrix`](Matrix.md)

Defined in: node\_modules/pixi.js/lib/scene/graphics/shared/fill/FillGradient.d.ts:206

Transform matrix for positioning the gradient

***

### type

> `readonly` **type**: [`GradientType`](../type-aliases/GradientType.md)

Defined in: node\_modules/pixi.js/lib/scene/graphics/shared/fill/FillGradient.d.ts:202

Type of gradient - currently only supports 'linear'

***

### uid

> `readonly` **uid**: `number`

Defined in: node\_modules/pixi.js/lib/scene/graphics/shared/fill/FillGradient.d.ts:194

**`Internal`**

Unique identifier for this gradient instance

***

### defaultLinearOptions

> `readonly` `static` **defaultLinearOptions**: [`LinearGradientOptions`](../interfaces/LinearGradientOptions.md)

Defined in: node\_modules/pixi.js/lib/scene/graphics/shared/fill/FillGradient.d.ts:187

Default options for creating a gradient fill

***

### defaultRadialOptions

> `readonly` `static` **defaultRadialOptions**: [`RadialGradientOptions`](../interfaces/RadialGradientOptions.md)

Defined in: node\_modules/pixi.js/lib/scene/graphics/shared/fill/FillGradient.d.ts:189

Default options for creating a radial gradient fill

## Accessors

### styleKey

#### Get Signature

> **get** **styleKey**(): `string`

Defined in: node\_modules/pixi.js/lib/scene/graphics/shared/fill/FillGradient.d.ts:278

Returns a unique key for this gradient instance.
This key is used for caching and texture management.

##### Returns

`string`

Unique key for the gradient

## Methods

### addColorStop()

> **addColorStop**(`offset`, `color`): `this`

Defined in: node\_modules/pixi.js/lib/scene/graphics/shared/fill/FillGradient.d.ts:252

Adds a color stop to the gradient

#### Parameters

##### offset

`number`

Position of the stop (0-1)

##### color

[`ColorSource`](../type-aliases/ColorSource.md)

Color of the stop

#### Returns

`this`

This gradient instance for chaining

#### Implementation of

`CanvasGradient.addColorStop`

***

### buildGradient()

> **buildGradient**(): `void`

Defined in: node\_modules/pixi.js/lib/scene/graphics/shared/fill/FillGradient.d.ts:264

**`Internal`**

Builds the internal texture and transform for the gradient.
Called automatically when the gradient is first used.

#### Returns

`void`

***

### buildLinearGradient()

> **buildLinearGradient**(): `void`

Defined in: node\_modules/pixi.js/lib/scene/graphics/shared/fill/FillGradient.d.ts:258

**`Internal`**

Builds the internal texture and transform for the gradient.
Called automatically when the gradient is first used.

#### Returns

`void`

***

### buildRadialGradient()

> **buildRadialGradient**(): `void`

Defined in: node\_modules/pixi.js/lib/scene/graphics/shared/fill/FillGradient.d.ts:270

**`Internal`**

Builds the internal texture and transform for the radial gradient.
Called automatically when the gradient is first used.

#### Returns

`void`

***

### destroy()

> **destroy**(): `void`

Defined in: node\_modules/pixi.js/lib/scene/graphics/shared/fill/FillGradient.d.ts:272

Destroys the gradient, releasing resources. This will also destroy the internal texture.

#### Returns

`void`
