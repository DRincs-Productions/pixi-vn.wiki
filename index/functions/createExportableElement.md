[**@drincs/pixi-vn**](../../index.md)

***

[@drincs/pixi-vn](../../modules.md) / [index](../index.md) / createExportableElement

# Function: createExportableElement()

> **createExportableElement**\<`T`\>(`element`): `T`

Defined in: [src/utils/export-utility.ts:10](https://github.com/DRincs-Productions/pixi-vn/blob/0aa04f4766a2fbdd0413f263bd6b541baffd35d0/src/utils/export-utility.ts#L10)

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
