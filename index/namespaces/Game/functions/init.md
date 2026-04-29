[**@drincs/pixi-vn**](../../../../README.md)

***

[@drincs/pixi-vn](../../../../README.md) / [index](../../../README.md) / [Game](../README.md) / init

# Function: init()

## Call Signature

> **init**(`element`, `options`, `devtoolsOptions?`): `Promise`\<`void`\>

Defined in: [src/index.ts:77](https://github.com/DRincs-Productions/pixi-vn/blob/813ff9b73315ac4104347e96283da0282e312af8/src/index.ts#L77)

Initialize the Game and PixiJS Application and the interface div.
This method should be called before any other method.

### Parameters

#### element

`HTMLElement`

The html element where I will put the canvas. Example: document.body

#### options

`Partial`\<[`ApplicationOptions`](../../../../pixi-js/interfaces/ApplicationOptions.md)\> & `object`

The options of PixiJS Application and other options

#### devtoolsOptions?

`Devtools`

The options of the devtools. You can read more about it in the [PixiJS Devtools documentation](https://pixijs.io/devtools/docs/plugin/)

### Returns

`Promise`\<`void`\>

### Example

```typescript
const body = document.body
if (!body) {
    throw new Error('body element not found')
}
await Game.initialize(body, {
    navigate: (path) => {
        // navigate to the path
    },
    width: 1920,
    height: 1080,
    backgroundColor: "#303030"
    resizeMode: "contain"
})
```

## Call Signature

> **init**(): `Promise`\<`void`\>

Defined in: [src/index.ts:105](https://github.com/DRincs-Productions/pixi-vn/blob/813ff9b73315ac4104347e96283da0282e312af8/src/index.ts#L105)

Initialize only the GameUnifier, and not the PixiJS Application and the interface div.
This method can be used if you want to use only the GameUnifier features, such as save/load game,
without initializing the canvas.

### Returns

`Promise`\<`void`\>
