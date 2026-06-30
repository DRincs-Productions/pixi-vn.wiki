[**@drincs/pixi-vn**](../../index.md)

***

[@drincs/pixi-vn](../../modules.md) / [index](../index.md) / createExportableElement

# Function: createExportableElement()

> **createExportableElement**\<`T`\>(`element`): `T`

Defined in: [src/utils/export-utility.ts:10](https://github.com/DRincs-Productions/pixi-vn/blob/c708d2205603d38b8ada39cda8d0abac41e9a67f/src/utils/export-utility.ts#L10)

This function is used to create a deep copy of the element

## Type Parameters

### T

`T`

## Parameters

### element

`T`

The element to be copied

## Returns

`T`

The copied element

## Throws

when the element is not JSON serializable (e.g. contains functions or class instances).
