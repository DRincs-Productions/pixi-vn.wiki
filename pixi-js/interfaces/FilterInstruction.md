[**@drincs/pixi-vn**](../../README.md)

***

[@drincs/pixi-vn](../../README.md) / [pixi-js](../README.md) / FilterInstruction

# Interface: FilterInstruction

Defined in: node\_modules/pixi.js/lib/filters/FilterSystem.d.ts:38

**`Internal`**

The filter pipeline is responsible for applying filters scene items!

KNOWN BUGS:
1. Global bounds calculation is incorrect if it is used when flip flopping filters. The maths can be found below
eg: filters [noiseFilter, blurFilter] noiseFilter will calculate the global bounds incorrectly.

2. RenderGroups do not work with filters. This is because the renderGroup matrix is not currently taken into account.

Implementation notes:
1. Gotcha - nesting filters that require blending will not work correctly. This creates a chicken and egg problem
the complexity and performance required to do this is not worth it i feel.. but lets see if others agree!

2. Filters are designed to be changed on the fly, this is means that changing filter information each frame will
not trigger an instruction rebuild. If you are constantly turning a filter on and off.. its therefore better to set
enabled to true or false on the filter. Or setting an empty array.

3. Need to look at perhaps aliasing when flip flopping filters. Really we should only need to antialias the FIRST
Texture we render too. The rest can be non aliased. This might help performance.
Currently we flip flop with an antialiased texture if antialiasing is enabled on the filter.

## Extends

- [`Instruction`](Instruction.md)

## Properties

### action

> **action**: `"pushFilter"` \| `"popFilter"`

Defined in: node\_modules/pixi.js/lib/filters/FilterSystem.d.ts:40

the name of the instruction

#### Overrides

[`Instruction`](Instruction.md).[`action`](Instruction.md#action)

***

### canBundle

> **canBundle**: `boolean`

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/instructions/Instruction.d.ts:12

true if this instruction can be compiled into a WebGPU bundle

#### Inherited from

[`Instruction`](Instruction.md).[`canBundle`](Instruction.md#canbundle)

***

### container?

> `optional` **container?**: [`Container`](../classes/Container.md)\<[`ContainerChild`](../type-aliases/ContainerChild.md)\>

Defined in: node\_modules/pixi.js/lib/filters/FilterSystem.d.ts:41

***

### filterEffect

> **filterEffect**: [`FilterEffect`](../classes/FilterEffect.md)

Defined in: node\_modules/pixi.js/lib/filters/FilterSystem.d.ts:43

***

### renderables?

> `optional` **renderables?**: [`Renderable`](../type-aliases/Renderable.md)[]

Defined in: node\_modules/pixi.js/lib/filters/FilterSystem.d.ts:42

***

### renderPipeId

> **renderPipeId**: `"filter"`

Defined in: node\_modules/pixi.js/lib/filters/FilterSystem.d.ts:39

a the id of the render pipe that can run this instruction

#### Overrides

[`Instruction`](Instruction.md).[`renderPipeId`](Instruction.md#renderpipeid)
