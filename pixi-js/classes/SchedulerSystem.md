[**@drincs/pixi-vn**](../../README.md)

***

[@drincs/pixi-vn](../../README.md) / [pixi-js](../README.md) / SchedulerSystem

# Class: SchedulerSystem

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/SchedulerSystem.d.ts:8

The SchedulerSystem manages scheduled tasks with specific intervals.

## Advanced

## Implements

- [`System`](../interfaces/System.md)\<`null`\>

## Constructors

### Constructor

> **new SchedulerSystem**(): `SchedulerSystem`

#### Returns

`SchedulerSystem`

## Methods

### cancel()

> **cancel**(`id`): `void`

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/SchedulerSystem.d.ts:32

Cancels a scheduled task.

#### Parameters

##### id

`number`

The unique identifier of the task to cancel.

#### Returns

`void`

***

### destroy()

> **destroy**(): `void`

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/SchedulerSystem.d.ts:42

**`Internal`**

Destroys the scheduler system and removes all tasks.

#### Returns

`void`

#### Implementation of

[`System`](../interfaces/System.md).[`destroy`](../interfaces/System.md#destroy)

***

### init()

> **init**(): `void`

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/SchedulerSystem.d.ts:19

Initializes the scheduler system and starts the ticker.

#### Returns

`void`

#### Implementation of

[`System`](../interfaces/System.md).[`init`](../interfaces/System.md#init)

***

### repeat()

> **repeat**(`func`, `duration`, `useOffset?`): `number`

Defined in: node\_modules/pixi.js/lib/rendering/renderers/shared/SchedulerSystem.d.ts:27

Schedules a repeating task.

#### Parameters

##### func

(`elapsed`) => `void`

The function to execute.

##### duration

`number`

The interval duration in milliseconds.

##### useOffset?

`boolean`

this will spread out tasks so that they do not all run at the same time

#### Returns

`number`

The unique identifier for the scheduled task.
