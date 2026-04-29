[**@drincs/pixi-vn**](../../README.md)

***

[@drincs/pixi-vn](../../README.md) / [pixi-js](../README.md) / ColorMatrixFilter

# Class: ColorMatrixFilter

Defined in: node\_modules/pixi.js/lib/filters/defaults/color-matrix/ColorMatrixFilter.d.ts:48

The ColorMatrixFilter class lets you apply color transformations to display objects using a 5x4 matrix.
The matrix transforms the RGBA color and alpha values of every pixel to produce a new set of values.

The class provides convenient methods for common color adjustments like brightness, contrast, saturation,
and various photo filter effects.

## Example

```js
import { ColorMatrixFilter } from 'pixi.js';

// Create a new color matrix filter
const colorMatrix = new ColorMatrixFilter();

// Apply it to a container
container.filters = [colorMatrix];

// Adjust contrast
colorMatrix.contrast(2);

// Chain multiple effects
colorMatrix
    .saturate(0.5)     // 50% saturation
    .brightness(1.2)    // 20% brighter
    .hue(90);          // 90 degree hue rotation
```

Common use cases:
- Adjusting brightness, contrast, or saturation
- Applying color tints or color grading
- Creating photo filter effects (sepia, negative, etc.)
- Converting to grayscale
- Implementing dynamic day/night transitions

## Author

Clément Chenebault <clement@goodboydigital.com>

## Standard

## No Inherit Doc

## Extends

- [`Filter`](Filter.md)

## Constructors

### Constructor

> **new ColorMatrixFilter**(`options?`): `ColorMatrixFilter`

Defined in: node\_modules/pixi.js/lib/filters/defaults/color-matrix/ColorMatrixFilter.d.ts:49

#### Parameters

##### options?

[`FilterOptions`](../interfaces/FilterOptions.md)

#### Returns

`ColorMatrixFilter`

#### Overrides

[`Filter`](Filter.md).[`constructor`](Filter.md#constructor)

## Properties

### \_destroyed

> **\_destroyed**: `boolean`

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/shader/Shader.d.ts:194

**`Internal`**

#### Inherited from

[`Filter`](Filter.md).[`_destroyed`](Filter.md#_destroyed)

***

### \_state

> **\_state**: [`State`](State.md)

Defined in: node\_modules/pixi.js/lib/filters/Filter.d.ts:143

**`Internal`**

The gpu state the filter requires to render.

#### Inherited from

[`Filter`](Filter.md).[`_state`](Filter.md#_state)

***

### \_uniformBindMap

> **\_uniformBindMap**: `Record`\<`number`, `Record`\<`number`, `string`\>\>

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/shader/Shader.d.ts:191

**`Internal`**

A record of the uniform groups and resources used by the shader.
This is used by WebGL renderer to sync uniform data.

#### Inherited from

[`Filter`](Filter.md).[`_uniformBindMap`](Filter.md#_uniformbindmap)

***

### antialias

> **antialias**: [`FilterAntialias`](../type-aliases/FilterAntialias.md)

Defined in: node\_modules/pixi.js/lib/filters/Filter.d.ts:136

should the filter use antialiasing?

#### Default

```ts
inherit
```

#### Inherited from

[`Filter`](Filter.md).[`antialias`](Filter.md#antialias)

***

### blendRequired

> **blendRequired**: `boolean`

Defined in: node\_modules/pixi.js/lib/filters/Filter.d.ts:154

Whether or not this filter requires the previous render texture for blending.

#### Default

```ts
false
```

#### Inherited from

[`Filter`](Filter.md).[`blendRequired`](Filter.md#blendrequired)

***

### clipToViewport

> **clipToViewport**: `boolean`

Defined in: node\_modules/pixi.js/lib/filters/Filter.d.ts:159

Clip texture into viewport or not

#### Default

```ts
true
```

#### Inherited from

[`Filter`](Filter.md).[`clipToViewport`](Filter.md#cliptoviewport)

***

### compatibleRenderers

> `readonly` **compatibleRenderers**: `number`

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/shader/Shader.d.ts:181

A number that uses two bits on whether the shader is compatible with the WebGL renderer and/or the WebGPU renderer.
0b00 - not compatible with either
0b01 - compatible with WebGL
0b10 - compatible with WebGPU
This is automatically set based on if a [GlProgram](GlProgram.md) or [GpuProgram](GpuProgram.md) is provided.

#### Inherited from

[`Filter`](Filter.md).[`compatibleRenderers`](Filter.md#compatiblerenderers)

***

### enabled

> **enabled**: `boolean`

Defined in: node\_modules/pixi.js/lib/filters/Filter.d.ts:138

If enabled is true the filter is applied, if false it will not.

#### Inherited from

[`Filter`](Filter.md).[`enabled`](Filter.md#enabled)

***

### glProgram

> **glProgram**: [`GlProgram`](GlProgram.md)

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/shader/Shader.d.ts:173

An instance of the GL program used by the WebGL renderer

#### Inherited from

[`Filter`](Filter.md).[`glProgram`](Filter.md#glprogram)

***

### gpuProgram

> **gpuProgram**: [`GpuProgram`](GpuProgram.md)

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/shader/Shader.d.ts:171

An instance of the GPU program used by the WebGPU renderer

#### Inherited from

[`Filter`](Filter.md).[`gpuProgram`](Filter.md#gpuprogram)

***

### groups

> **groups**: `Record`\<`number`, [`BindGroup`](BindGroup.md)\>

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/shader/Shader.d.ts:183

#### Inherited from

[`Filter`](Filter.md).[`groups`](Filter.md#groups)

***

### padding

> **padding**: `number`

Defined in: node\_modules/pixi.js/lib/filters/Filter.d.ts:131

The padding of the filter. Some filters require extra space to breath such as a blur.
Increasing this will add extra width and height to the bounds of the object that the
filter is applied to.

#### Default

```ts
0
```

#### Inherited from

[`Filter`](Filter.md).[`padding`](Filter.md#padding)

***

### resolution

> **resolution**: `number` \| `"inherit"`

Defined in: node\_modules/pixi.js/lib/filters/Filter.d.ts:149

The resolution of the filter. Setting this to be lower will lower the quality but
increase the performance of the filter.

#### Default

```ts
1
```

#### Inherited from

[`Filter`](Filter.md).[`resolution`](Filter.md#resolution)

***

### resources

> **resources**: `Record`\<`string`, `any`\>

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/shader/Shader.d.ts:185

A record of the resources used by the shader.

#### Inherited from

[`Filter`](Filter.md).[`resources`](Filter.md#resources)

***

### uid

> `readonly` **uid**: `number`

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/shader/Shader.d.ts:169

A unique identifier for the shader

#### Inherited from

[`Filter`](Filter.md).[`uid`](Filter.md#uid)

***

### defaultOptions

> `static` **defaultOptions**: [`FilterOptions`](../interfaces/FilterOptions.md)

Defined in: node\_modules/pixi.js/lib/filters/Filter.d.ts:124

The default filter settings

#### Inherited from

[`Filter`](Filter.md).[`defaultOptions`](Filter.md#defaultoptions)

***

### prefixed

> `static` **prefixed**: `string` \| `boolean`

Defined in: node\_modules/eventemitter3/index.d.ts:9

#### Inherited from

[`Filter`](Filter.md).[`prefixed`](Filter.md#prefixed)

## Accessors

### alpha

#### Get Signature

> **get** **alpha**(): `number`

Defined in: node\_modules/pixi.js/lib/filters/defaults/color-matrix/ColorMatrixFilter.d.ts:637

The opacity value used to blend between the original and transformed colors.

This value controls how much of the color transformation is applied:
- 0 = Original color only (no effect)
- 0.5 = 50% blend of original and transformed colors
- 1 = Fully transformed color (default)

##### Default

```ts
1
```

##### Example

```ts
const colorMatrix = new ColorMatrixFilter();

// Apply sepia at 50% strength
colorMatrix.sepia(false);
colorMatrix.alpha = 0.5;

// Fade between effects
colorMatrix
    .saturate(1.5)      // Increase saturation
    .contrast(1.2);     // Boost contrast
colorMatrix.alpha = 0.7; // Apply at 70% strength
```

##### Returns

`number`

#### Set Signature

> **set** **alpha**(`value`): `void`

Defined in: node\_modules/pixi.js/lib/filters/defaults/color-matrix/ColorMatrixFilter.d.ts:638

##### Parameters

###### value

`number`

##### Returns

`void`

***

### blendMode

#### Get Signature

> **get** **blendMode**(): [`BLEND_MODES`](../type-aliases/BLEND_MODES.md)

Defined in: node\_modules/pixi.js/lib/filters/Filter.d.ts:176

Get the blend mode of the filter.

##### Default

```ts
"normal"
```

##### Returns

[`BLEND_MODES`](../type-aliases/BLEND_MODES.md)

#### Set Signature

> **set** **blendMode**(`value`): `void`

Defined in: node\_modules/pixi.js/lib/filters/Filter.d.ts:178

Sets the blend mode of the filter.

##### Parameters

###### value

[`BLEND_MODES`](../type-aliases/BLEND_MODES.md)

##### Returns

`void`

#### Inherited from

[`Filter`](Filter.md).[`blendMode`](Filter.md#blendmode)

***

### matrix

#### Get Signature

> **get** **matrix**(): [`ColorMatrix`](../type-aliases/ColorMatrix.md)

Defined in: node\_modules/pixi.js/lib/filters/defaults/color-matrix/ColorMatrixFilter.d.ts:612

The current color transformation matrix of the filter.

This 5x4 matrix transforms RGBA color and alpha values of each pixel. The matrix is stored
as a 20-element array in row-major order.

##### Default

```ts
[
    1, 0, 0, 0, 0,  // Red channel
    0, 1, 0, 0, 0,  // Green channel
    0, 0, 1, 0, 0,  // Blue channel
    0, 0, 0, 1, 0   // Alpha channel
]
```

##### Example

```ts
const colorMatrix = new ColorMatrixFilter();
// Get the current color matrix
const currentMatrix = colorMatrix.matrix;
// Modify the matrix
colorMatrix.matrix = [
    1, 0, 0, 0, 0,
    0, 1, 0, 0, 0,
    0, 0, 1, 0, 0,
    0, 0, 0, 1, 0
];

##### Returns

[`ColorMatrix`](../type-aliases/ColorMatrix.md)

#### Set Signature

> **set** **matrix**(`value`): `void`

Defined in: node\_modules/pixi.js/lib/filters/defaults/color-matrix/ColorMatrixFilter.d.ts:613

##### Parameters

###### value

[`ColorMatrix`](../type-aliases/ColorMatrix.md)

##### Returns

`void`

## Methods

### addListener()

> **addListener**\<`T`\>(`event`, `fn`, `context?`): `this`

Defined in: node\_modules/eventemitter3/index.d.ts:45

#### Type Parameters

##### T

`T` *extends* `"destroy"`

#### Parameters

##### event

`T`

##### fn

(...`args`) => `void`

##### context?

`any`

#### Returns

`this`

#### Inherited from

`Filter.addListener`

***

### addResource()

> **addResource**(`name`, `groupIndex`, `bindIndex`): `void`

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/shader/Shader.d.ts:218

Sometimes a resource group will be provided later (for example global uniforms)
In such cases, this method can be used to let the shader know about the group.

#### Parameters

##### name

`string`

the name of the resource group

##### groupIndex

`number`

the index of the group (should match the webGPU shader group location)

##### bindIndex

`number`

the index of the bind point (should match the webGPU shader bind point)

#### Returns

`void`

#### Inherited from

[`Filter`](Filter.md).[`addResource`](Filter.md#addresource)

***

### apply()

> **apply**(`filterManager`, `input`, `output`, `clearMode`): `void`

Defined in: node\_modules/pixi.js/lib/filters/Filter.d.ts:171

Applies the filter

#### Parameters

##### filterManager

[`FilterSystem`](FilterSystem.md)

The renderer to retrieve the filter from

##### input

[`Texture`](Texture.md)

The input render target.

##### output

[`RenderSurface`](../type-aliases/RenderSurface.md)

The target to output to.

##### clearMode

`boolean`

Should the output be cleared before rendering to it

#### Returns

`void`

#### Inherited from

[`Filter`](Filter.md).[`apply`](Filter.md#apply)

***

### blackAndWhite()

> **blackAndWhite**(`multiply`): `void`

Defined in: node\_modules/pixi.js/lib/filters/defaults/color-matrix/ColorMatrixFilter.d.ts:187

Converts the display object to pure black and white using a luminance-based threshold.

This method applies a matrix transformation that removes all color information and reduces
the image to just black and white values based on the luminance of each pixel. The transformation
uses standard luminance weightings: 30% red, 60% green, and 10% blue.

#### Parameters

##### multiply

`boolean`

When true, the new matrix is multiplied with the current matrix instead of replacing it.
                 This allows for cumulative effects when calling multiple color adjustments.

#### Returns

`void`

#### Example

```ts
const colorMatrix = new ColorMatrixFilter();

// Convert to black and white
colorMatrix.blackAndWhite(false);

// Chain with other effects
colorMatrix
    .blackAndWhite(true)     // Apply B&W effect
    .brightness(1.2, true);   // Then increase brightness
```

***

### brightness()

> **brightness**(`b`, `multiply`): `void`

Defined in: node\_modules/pixi.js/lib/filters/defaults/color-matrix/ColorMatrixFilter.d.ts:89

Adjusts the brightness of a display object.

The brightness adjustment works by multiplying the RGB channels by a scalar value while keeping
the alpha channel unchanged. Values below 1 darken the image, while values above 1 brighten it.

#### Parameters

##### b

`number`

The brightness multiplier to apply. Values between 0-1 darken the image (0 being black),
          while values > 1 brighten it (2.0 would make it twice as bright)

##### multiply

`boolean`

When true, the new matrix is multiplied with the current one instead of replacing it.
                 This allows for cumulative effects when calling multiple color adjustments.

#### Returns

`void`

#### Example

```ts
// Create a new color matrix filter
const colorMatrix = new ColorMatrixFilter();

// Darken the image to 50% brightness
colorMatrix.brightness(0.5, false);

// Chain with other effects by using multiply
colorMatrix
    .brightness(1.2, true)  // Brighten by 20%
    .saturate(1.1, true);   // Increase saturation by 10%
```

***

### browni()

> **browni**(`multiply`): `void`

Defined in: node\_modules/pixi.js/lib/filters/defaults/color-matrix/ColorMatrixFilter.d.ts:445

Applies a stylized brown-tinted effect to the display object.

This method applies a matrix transformation that creates a rich, warm brown tone
with enhanced contrast and subtle color shifts.

#### Parameters

##### multiply

`boolean`

When true, the new matrix is multiplied with the current matrix instead of replacing it.
                 This allows for cumulative effects when calling multiple color adjustments.

#### Returns

`void`

#### Example

```ts
const colorMatrix = new ColorMatrixFilter();

// Apply browni effect
colorMatrix.browni(false);

// Chain with other effects
colorMatrix
    .browni(true)          // Add brown tint
    .brightness(1.1, true)  // Slightly brighten
    .contrast(1.2, true);   // Boost contrast
```

***

### colorTone()

> **colorTone**(`desaturation`, `toned`, `lightColor`, `darkColor`, `multiply`): `void`

Defined in: node\_modules/pixi.js/lib/filters/defaults/color-matrix/ColorMatrixFilter.d.ts:495

We don't know exactly what it does, kind of gradient map, but funny to play with!

#### Parameters

##### desaturation

`number`

Tone values.

##### toned

`number`

Tone values.

##### lightColor

[`ColorSource`](../type-aliases/ColorSource.md)

Tone values, example: `0xFFE580`

##### darkColor

[`ColorSource`](../type-aliases/ColorSource.md)

Tone values, example: `0xFFE580`

##### multiply

`boolean`

if true, current matrix and matrix are multiplied. If false,
 just set the current matrix with matrix

#### Returns

`void`

#### Example

```ts
const colorMatrix = new ColorMatrixFilter();

// Create sepia-like effect with custom colors
colorMatrix.colorTone(
    0.3,        // Moderate desaturation
    0.2,        // Moderate toning
    0xFFE580,   // Warm highlight color
    0x338000,   // Dark green shadows
    false
);

// Chain with other effects
colorMatrix
    .colorTone(0.2, 0.15, 0xFFE580, 0x338000, true)
    .brightness(1.1, true);  // Slightly brighten
```

***

### contrast()

> **contrast**(`amount`, `multiply`): `void`

Defined in: node\_modules/pixi.js/lib/filters/defaults/color-matrix/ColorMatrixFilter.d.ts:242

Adjusts the contrast of the display object by modifying the separation between dark and bright values.

This method applies a matrix transformation that affects the difference between dark and light areas
in the image. Increasing contrast makes shadows darker and highlights brighter, while decreasing
contrast brings shadows up and highlights down, reducing the overall dynamic range.

#### Parameters

##### amount

`number`

The contrast adjustment value. Range is 0 to 1, where:
               - 0 represents minimum contrast (flat gray)
               - 0.5 represents normal contrast
               - 1 represents maximum contrast

##### multiply

`boolean`

When true, the new matrix is multiplied with the current matrix instead of replacing it.
                 This allows for cumulative effects when calling multiple color adjustments.

#### Returns

`void`

#### Example

```ts
const colorMatrix = new ColorMatrixFilter();

// Increase contrast by 50%
colorMatrix.contrast(0.75, false);

// Chain with other effects
colorMatrix
    .contrast(0.6, true)     // Boost contrast
    .brightness(1.1, true)   // Slightly brighten
    .saturate(1.2, true);    // Increase color intensity
```

***

### desaturate()

> **desaturate**(): `void`

Defined in: node\_modules/pixi.js/lib/filters/defaults/color-matrix/ColorMatrixFilter.d.ts:288

Completely removes color information from the display object, creating a grayscale version.

This is a convenience method that calls `saturate(-1)` internally. The transformation preserves
the luminance of the original image while removing all color information.

#### Returns

`void`

#### Example

```ts
const colorMatrix = new ColorMatrixFilter();

// Convert image to grayscale
colorMatrix.desaturate();

// Can be chained with other effects
colorMatrix
    .desaturate()         // Remove all color
    .brightness(1.2);     // Then increase brightness
```

***

### destroy()

> **destroy**(`destroyPrograms?`): `void`

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/shader/Shader.d.ts:226

Use to destroy the shader when its not longer needed.
It will destroy the resources and remove listeners.

#### Parameters

##### destroyPrograms?

`boolean`

if the programs should be destroyed as well.
Make sure its not being used by other shaders!

#### Returns

`void`

#### Inherited from

[`Filter`](Filter.md).[`destroy`](Filter.md#destroy)

***

### emit()

> **emit**\<`T`\>(`event`, ...`args`): `boolean`

Defined in: node\_modules/eventemitter3/index.d.ts:32

Calls each of the listeners registered for a given event.

#### Type Parameters

##### T

`T` *extends* `"destroy"`

#### Parameters

##### event

`T`

##### args

...[`ArgumentMap`](../namespaces/EventEmitter/type-aliases/ArgumentMap.md)\<\{ `destroy`: [`Shader`](Shader.md); \}\>\[`Extract`\<`T`, `"destroy"`\>\]

#### Returns

`boolean`

#### Inherited from

`Filter.emit`

***

### eventNames()

> **eventNames**(): `"destroy"`[]

Defined in: node\_modules/eventemitter3/index.d.ts:15

Return an array listing the events for which the emitter has registered
listeners.

#### Returns

`"destroy"`[]

#### Inherited from

`Filter.eventNames`

***

### grayscale()

> **grayscale**(`scale`, `multiply`): `void`

Defined in: node\_modules/pixi.js/lib/filters/defaults/color-matrix/ColorMatrixFilter.d.ts:165

Converts the display object to grayscale by applying a weighted matrix transformation.

The grayscale effect works by setting equal RGB values for each pixel based on the scale parameter,
effectively removing color information while preserving luminance.

#### Parameters

##### scale

`number`

The intensity of the grayscale effect. Value between 0-1, where:
              - 0 produces black
              - 0.5 produces 50% grey
              - 1 produces white

##### multiply

`boolean`

When true, the new matrix is multiplied with the current matrix instead of replacing it.
                 This allows for cumulative effects when calling multiple color adjustments.

#### Returns

`void`

#### Example

```ts
const colorMatrix = new ColorMatrixFilter();

// Convert to 50% grey
colorMatrix.grayscale(0.5, false);

// Chain with other effects
colorMatrix
    .grayscale(0.6, true)    // Add grey tint
    .brightness(1.2, true);   // Brighten the result
```

***

### greyscale()

> **greyscale**(`scale`, `multiply`): `void`

Defined in: node\_modules/pixi.js/lib/filters/defaults/color-matrix/ColorMatrixFilter.d.ts:140

Converts the display object to greyscale by applying a weighted matrix transformation.

The greyscale effect works by setting equal RGB values for each pixel based on the scale parameter,
effectively removing color information while preserving luminance.

#### Parameters

##### scale

`number`

The intensity of the greyscale effect. Value between 0-1, where:
              - 0 produces black
              - 0.5 produces 50% grey
              - 1 produces white

##### multiply

`boolean`

When true, the new matrix is multiplied with the current matrix instead of replacing it.
                 This allows for cumulative effects when calling multiple color adjustments.

#### Returns

`void`

#### Example

```ts
const colorMatrix = new ColorMatrixFilter();

// Convert to 50% grey
colorMatrix.greyscale(0.5, false);

// Chain with other effects
colorMatrix
    .greyscale(0.6, true)    // Add grey tint
    .brightness(1.2, true);   // Brighten the result
```

***

### hue()

> **hue**(`rotation`, `multiply`): `void`

Defined in: node\_modules/pixi.js/lib/filters/defaults/color-matrix/ColorMatrixFilter.d.ts:215

Adjusts the hue of the display object by rotating the color values around the color wheel.

This method uses an optimized matrix transformation that accurately rotates the RGB color space
around its luminance axis. The implementation is based on RGB cube rotation in 3D space, providing
better results than traditional matrices with magic luminance constants.

#### Parameters

##### rotation

`number`

The angle of rotation in degrees around the color wheel:
                 - 0 = no change
                 - 90 = rotate colors 90° clockwise
                 - 180 = invert all colors
                 - 270 = rotate colors 90° counter-clockwise

##### multiply

`boolean`

When true, the new matrix is multiplied with the current matrix instead of replacing it.
                 This allows for cumulative effects when calling multiple color adjustments.

#### Returns

`void`

#### Example

```ts
const colorMatrix = new ColorMatrixFilter();

// Rotate hue by 90 degrees
colorMatrix.hue(90, false);

// Chain multiple color adjustments
colorMatrix
    .hue(45, true)          // Rotate colors by 45°
    .saturate(1.2, true)    // Increase saturation
    .brightness(1.1, true); // Slightly brighten
```

***

### kodachrome()

> **kodachrome**(`multiply`): `void`

Defined in: node\_modules/pixi.js/lib/filters/defaults/color-matrix/ColorMatrixFilter.d.ts:423

Applies a Kodachrome color effect that simulates the iconic film stock.

This method applies a matrix transformation that recreates the distinctive look of Kodachrome film,
known for its rich, vibrant colors and excellent image preservation qualities. The effect emphasizes
reds and blues while producing deep, true blacks.

#### Parameters

##### multiply

`boolean`

When true, the new matrix is multiplied with the current matrix instead of replacing it.
                 This allows for cumulative effects when calling multiple color adjustments.

#### Returns

`void`

#### Example

```ts
const colorMatrix = new ColorMatrixFilter();

// Apply Kodachrome effect
colorMatrix.kodachrome(false);

// Chain with other effects
colorMatrix
    .kodachrome(true)       // Add Kodachrome effect
    .contrast(1.1, true)    // Boost contrast
    .brightness(0.9, true); // Slightly darken
```

***

### listenerCount()

> **listenerCount**(`event`): `number`

Defined in: node\_modules/eventemitter3/index.d.ts:27

Return the number of listeners listening to a given event.

#### Parameters

##### event

`"destroy"`

#### Returns

`number`

#### Inherited from

`Filter.listenerCount`

***

### listeners()

> **listeners**\<`T`\>(`event`): (...`args`) => `void`[]

Defined in: node\_modules/eventemitter3/index.d.ts:20

Return the listeners registered for a given event.

#### Type Parameters

##### T

`T` *extends* `"destroy"`

#### Parameters

##### event

`T`

#### Returns

(...`args`) => `void`[]

#### Inherited from

`Filter.listeners`

***

### lsd()

> **lsd**(`multiply`): `void`

Defined in: node\_modules/pixi.js/lib/filters/defaults/color-matrix/ColorMatrixFilter.d.ts:567

Applies a psychedelic color effect that creates dramatic color shifts.

This method applies a matrix transformation that produces vibrant colors
through channel mixing and amplification. Creates an effect reminiscent of
color distortions in psychedelic art.

#### Parameters

##### multiply

`boolean`

When true, the new matrix is multiplied with the current matrix instead of replacing it.
                 This allows for cumulative effects when calling multiple color adjustments.

#### Returns

`void`

#### Example

```ts
const colorMatrix = new ColorMatrixFilter();

// Apply psychedelic effect
colorMatrix.lsd(false);

// Chain with other effects
colorMatrix
    .lsd(true)             // Add color distortion
    .brightness(0.9, true)  // Slightly darken
    .contrast(1.2, true);   // Boost contrast
```

***

### negative()

> **negative**(`multiply`): `void`

Defined in: node\_modules/pixi.js/lib/filters/defaults/color-matrix/ColorMatrixFilter.d.ts:310

Creates a negative effect by inverting all colors in the display object.

This method applies a matrix transformation that inverts the RGB values of each pixel
while preserving the alpha channel. The result is similar to a photographic negative.

#### Parameters

##### multiply

`boolean`

When true, the new matrix is multiplied with the current matrix instead of replacing it.
                 This allows for cumulative effects when calling multiple color adjustments.

#### Returns

`void`

#### Example

```ts
const colorMatrix = new ColorMatrixFilter();

// Create negative effect
colorMatrix.negative(false);

// Chain with other effects
colorMatrix
    .negative(true)       // Apply negative effect
    .brightness(1.2, true) // Increase brightness
    .contrast(0.8, true);  // Reduce contrast
```

***

### night()

> **night**(`intensity`, `multiply`): `void`

Defined in: node\_modules/pixi.js/lib/filters/defaults/color-matrix/ColorMatrixFilter.d.ts:522

Applies a night vision effect to the display object.

This method applies a matrix transformation that simulates night vision by enhancing
certain color channels while suppressing others, creating a green-tinted effect
similar to night vision goggles.

#### Parameters

##### intensity

`number`

The intensity of the night effect (0-1):
                  - 0 produces no effect
                  - 0.1 produces a subtle night vision effect (default)
                  - 1 produces maximum night vision effect

##### multiply

`boolean`

When true, the new matrix is multiplied with the current matrix instead of replacing it.
                 This allows for cumulative effects when calling multiple color adjustments.

#### Returns

`void`

#### Example

```ts
const colorMatrix = new ColorMatrixFilter();

// Apply night vision effect
colorMatrix.night(0.3, false);

// Chain with other effects
colorMatrix
    .night(0.2, true)        // Add night vision
    .brightness(1.1, true)    // Slightly brighten
    .contrast(1.2, true);     // Boost contrast
```

***

### off()

> **off**\<`T`\>(`event`, `fn?`, `context?`, `once?`): `this`

Defined in: node\_modules/eventemitter3/index.d.ts:69

#### Type Parameters

##### T

`T` *extends* `"destroy"`

#### Parameters

##### event

`T`

##### fn?

(...`args`) => `void`

##### context?

`any`

##### once?

`boolean`

#### Returns

`this`

#### Inherited from

`Filter.off`

***

### on()

> **on**\<`T`\>(`event`, `fn`, `context?`): `this`

Defined in: node\_modules/eventemitter3/index.d.ts:40

Add a listener for a given event.

#### Type Parameters

##### T

`T` *extends* `"destroy"`

#### Parameters

##### event

`T`

##### fn

(...`args`) => `void`

##### context?

`any`

#### Returns

`this`

#### Inherited from

`Filter.on`

***

### once()

> **once**\<`T`\>(`event`, `fn`, `context?`): `this`

Defined in: node\_modules/eventemitter3/index.d.ts:54

Add a one-time listener for a given event.

#### Type Parameters

##### T

`T` *extends* `"destroy"`

#### Parameters

##### event

`T`

##### fn

(...`args`) => `void`

##### context?

`any`

#### Returns

`this`

#### Inherited from

`Filter.once`

***

### polaroid()

> **polaroid**(`multiply`): `void`

Defined in: node\_modules/pixi.js/lib/filters/defaults/color-matrix/ColorMatrixFilter.d.ts:378

Applies a vintage Polaroid camera effect to the display object.

This method applies a matrix transformation that simulates the distinctive look of
Polaroid instant photographs, characterized by slightly enhanced contrast, subtle color shifts,
and a warm overall tone.

#### Parameters

##### multiply

`boolean`

When true, the new matrix is multiplied with the current matrix instead of replacing it.
                 This allows for cumulative effects when calling multiple color adjustments.

#### Returns

`void`

#### Example

```ts
const colorMatrix = new ColorMatrixFilter();

// Apply Polaroid effect
colorMatrix.polaroid(false);

// Chain with other effects
colorMatrix
    .polaroid(true)         // Add Polaroid effect
    .brightness(1.1, true)  // Slightly brighten
    .contrast(1.1, true);   // Boost contrast
```

***

### predator()

> **predator**(`amount`, `multiply`): `void`

Defined in: node\_modules/pixi.js/lib/filters/defaults/color-matrix/ColorMatrixFilter.d.ts:544

Predator effect

Erase the current matrix by setting a new independent one

#### Parameters

##### amount

`number`

how much the predator feels his future victim

##### multiply

`boolean`

if true, current matrix and matrix are multiplied. If false,
 just set the current matrix with matrix

#### Returns

`void`

#### Example

```ts
const colorMatrix = new ColorMatrixFilter();

// Apply thermal vision effect
colorMatrix.predator(0.5, false);

// Chain with other effects
colorMatrix
    .predator(0.3, true)      // Add thermal effect
    .contrast(1.2, true)      // Boost contrast
    .brightness(1.1, true);   // Slightly brighten
```

***

### removeAllListeners()

> **removeAllListeners**(`event?`): `this`

Defined in: node\_modules/eventemitter3/index.d.ts:79

Remove all listeners, or those of the specified event.

#### Parameters

##### event?

`"destroy"`

#### Returns

`this`

#### Inherited from

`Filter.removeAllListeners`

***

### removeListener()

> **removeListener**\<`T`\>(`event`, `fn?`, `context?`, `once?`): `this`

Defined in: node\_modules/eventemitter3/index.d.ts:63

Remove the listeners of a given event.

#### Type Parameters

##### T

`T` *extends* `"destroy"`

#### Parameters

##### event

`T`

##### fn?

(...`args`) => `void`

##### context?

`any`

##### once?

`boolean`

#### Returns

`this`

#### Inherited from

`Filter.removeListener`

***

### reset()

> **reset**(): `void`

Defined in: node\_modules/pixi.js/lib/filters/defaults/color-matrix/ColorMatrixFilter.d.ts:586

Resets the color matrix filter to its default state.

This method resets all color transformations by setting the matrix back to its identity state.
The identity matrix leaves colors unchanged, effectively removing all previously applied effects.

#### Returns

`void`

#### Example

```ts
const colorMatrix = new ColorMatrixFilter();

// Apply some effects
colorMatrix
    .sepia(true)
    .brightness(1.2, true);

// Reset back to original colors
colorMatrix.reset();
```

***

### saturate()

> **saturate**(`amount?`, `multiply?`): `void`

Defined in: node\_modules/pixi.js/lib/filters/defaults/color-matrix/ColorMatrixFilter.d.ts:269

Adjusts the saturation of the display object by modifying color separation.

This method applies a matrix transformation that affects the intensity of colors.
Increasing saturation makes colors more vivid and intense, while decreasing saturation
moves colors toward grayscale.

#### Parameters

##### amount?

`number`

The saturation adjustment value. Range is -1 to 1, where:
               - -1 produces grayscale
               - 0 represents no change
               - 1 produces maximum saturation

##### multiply?

`boolean`

When true, the new matrix is multiplied with the current matrix instead of replacing it.
                 This allows for cumulative effects when calling multiple color adjustments.

#### Returns

`void`

#### Example

```ts
const colorMatrix = new ColorMatrixFilter();

// Double the saturation
colorMatrix.saturate(1, false);

// Chain with other effects
colorMatrix
    .saturate(0.5, true)     // Increase saturation by 50%
    .brightness(1.1, true)    // Slightly brighten
    .contrast(0.8, true);     // Reduce contrast
```

***

### sepia()

> **sepia**(`multiply`): `void`

Defined in: node\_modules/pixi.js/lib/filters/defaults/color-matrix/ColorMatrixFilter.d.ts:332

Applies a sepia tone effect to the display object, creating a warm brown tint reminiscent of vintage photographs.

This method applies a matrix transformation that converts colors to various shades of brown while
preserving the original luminance values.

#### Parameters

##### multiply

`boolean`

When true, the new matrix is multiplied with the current matrix instead of replacing it.
                 This allows for cumulative effects when calling multiple color adjustments.

#### Returns

`void`

#### Example

```ts
const colorMatrix = new ColorMatrixFilter();

// Apply sepia effect
colorMatrix.sepia(false);

// Chain with other effects
colorMatrix
    .sepia(true)           // Add sepia tone
    .brightness(1.1, true)  // Slightly brighten
    .contrast(0.9, true);   // Reduce contrast
```

***

### technicolor()

> **technicolor**(`multiply`): `void`

Defined in: node\_modules/pixi.js/lib/filters/defaults/color-matrix/ColorMatrixFilter.d.ts:355

Applies a Technicolor-style effect that simulates the early color motion picture process.

This method applies a matrix transformation that recreates the distinctive look of the
Technicolor process. The effect produces highly
saturated colors with a particular emphasis on reds, greens, and blues.

#### Parameters

##### multiply

`boolean`

When true, the new matrix is multiplied with the current matrix instead of replacing it.
                 This allows for cumulative effects when calling multiple color adjustments.

#### Returns

`void`

#### Example

```ts
const colorMatrix = new ColorMatrixFilter();

// Apply Technicolor effect
colorMatrix.technicolor(false);

// Chain with other effects
colorMatrix
    .technicolor(true)      // Add Technicolor effect
    .contrast(1.1, true)    // Boost contrast
    .brightness(0.9, true); // Slightly darken
```

***

### tint()

> **tint**(`color`, `multiply?`): `void`

Defined in: node\_modules/pixi.js/lib/filters/defaults/color-matrix/ColorMatrixFilter.d.ts:115

Sets each channel on the diagonal of the color matrix to apply a color tint.

This method provides a way to tint display objects using the color matrix filter, similar to
the tint property available on Sprites and other display objects. The tint is applied by
scaling the RGB channels of each pixel.

#### Parameters

##### color

[`ColorSource`](../type-aliases/ColorSource.md)

The color to use for tinting, this can be any valid color source.

##### multiply?

`boolean`

When true, the new tint matrix is multiplied with the current matrix instead
                 of replacing it. This allows for combining tints with other color effects.

#### Returns

`void`

#### Example

```ts
const colorMatrix = new ColorMatrixFilter();

// Apply a red tint
colorMatrix.tint(0xff0000);

// Layer a green tint on top of existing effects
colorMatrix.tint('green', true);

// Chain with other color adjustments
colorMatrix
    .tint('blue')       // Blue tint
    .brightness(1.2, true) // Increase brightness
```

***

### toBGR()

> **toBGR**(`multiply`): `void`

Defined in: node\_modules/pixi.js/lib/filters/defaults/color-matrix/ColorMatrixFilter.d.ts:400

Swaps the red and blue color channels in the display object.

This method applies a matrix transformation that exchanges the red and blue color values
while keeping the green channel and alpha unchanged.

#### Parameters

##### multiply

`boolean`

When true, the new matrix is multiplied with the current matrix instead of replacing it.
                 This allows for cumulative effects when calling multiple color adjustments.

#### Returns

`void`

#### Example

```ts
const colorMatrix = new ColorMatrixFilter();

// Swap red and blue channels
colorMatrix.toBGR(false);

// Chain with other effects
colorMatrix
    .toBGR(true)           // Swap R and B channels
    .brightness(1.1, true)  // Slightly brighten
    .contrast(0.9, true);   // Reduce contrast
```

***

### vintage()

> **vintage**(`multiply`): `void`

Defined in: node\_modules/pixi.js/lib/filters/defaults/color-matrix/ColorMatrixFilter.d.ts:467

Applies a vintage photo effect that simulates old photography techniques.

This method applies a matrix transformation that creates a nostalgic, aged look
with muted colors, enhanced warmth, and subtle vignetting.

#### Parameters

##### multiply

`boolean`

When true, the new matrix is multiplied with the current matrix instead of replacing it.
                 This allows for cumulative effects when calling multiple color adjustments.

#### Returns

`void`

#### Example

```ts
const colorMatrix = new ColorMatrixFilter();

// Apply vintage effect
colorMatrix.vintage(false);

// Chain with other effects
colorMatrix
    .vintage(true)          // Add vintage look
    .brightness(0.9, true)  // Slightly darken
    .contrast(1.1, true);   // Boost contrast
```

***

### from()

> `static` **from**(`options`): [`Filter`](Filter.md)

Defined in: node\_modules/pixi.js/lib/filters/Filter.d.ts:184

A short hand function to create a filter based of a vertex and fragment shader src.

#### Parameters

##### options

[`FilterOptions`](../interfaces/FilterOptions.md) & [`ShaderFromResources`](../type-aliases/ShaderFromResources.md)

#### Returns

[`Filter`](Filter.md)

A shiny new PixiJS filter!

#### Inherited from

[`Filter`](Filter.md).[`from`](Filter.md#from)
