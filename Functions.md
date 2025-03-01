On this page is shown you functions that for which it is not worthwhile to create an extra class.

# Clone
clone`<`T extends Object`>` `(` value: `T` `)`: `T`

This function clones an object. It’s very similar to `Object.create(...)` but it returns `T` instead of `any`, so that in editors like VSCode, the methods of the object are shown and you can be 100% sure it's the type of the object you want to clone.

## Examples

    const color = new Color.RGB(255, 255, 255);
    const clone = clone(color).add(-32);
