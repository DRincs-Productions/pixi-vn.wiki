[**@drincs/pixi-vn**](../../index.md)

***

[@drincs/pixi-vn](../../modules.md) / [index](../index.md) / CharacterInterface

# Interface: CharacterInterface

Defined in: [src/characters/interfaces/CharacterInterface.ts:56](https://github.com/DRincs-Productions/pixi-vn/blob/ed0f0ca19c57c417ef4ad39b8f907aa4aee2e554/src/characters/interfaces/CharacterInterface.ts#L56)

CharacterInterface is the interface that character must implement or extend.
So if you want to create your own Character, you must override this interface, implement or extend it and extend the [CharacterStoredClass](../classes/CharacterStoredClass.md) class.
You can override this interface to add your own props.

## Example

```typescript
// pixi-vn.d.ts
declare module '@drincs/pixi-vn' {
    interface CharacterInterface {
        name: string
        surname?: string
        age?: number
        icon?: string
        color?: string
    }
}
// You Character class
export class Character extends CharacterStoredClass implements CharacterInterface {
    constructor(id: string, props: CharacterProps) {
        super(id)
        this.defaultName = props.name
        this.defaultSurname = props.surname
        this.defaultAge = props.age
        this.icon = props.icon
        this.color = props.color
    }
    readonly defaultName: string = ""
    get name(): string {
        return this.getStorageProperty<string>("name") || this.defaultName
    }
    set name(value: string | undefined) {
        this.setStorageProperty("name", value)
    }
    readonly defaultSurname?: string
    get surname(): string | undefined {
        return this.getStorageProperty<string>("surname") || this.defaultSurname
    }
    set surname(value: string | undefined) {
        this.setStorageProperty("surname", value)
    }
    readonly defaultAge?: number | undefined
    get age(): number | undefined {
        return this.getStorageProperty<number>("age") || this.defaultAge
    }
    set age(value: number | undefined) {
        this.setStorageProperty("age", value)
    }
    readonly icon?: string
    get icon(): string | undefined {
        return this._icon
    }
    readonly color?: string | undefined
}
```

## Properties

### id

> **id**: `string`

Defined in: [src/characters/interfaces/CharacterInterface.ts:60](https://github.com/DRincs-Productions/pixi-vn/blob/ed0f0ca19c57c417ef4ad39b8f907aa4aee2e554/src/characters/interfaces/CharacterInterface.ts#L60)

The id of the character. It must be unique.
