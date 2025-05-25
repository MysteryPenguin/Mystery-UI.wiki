# Minor Update 0.2.0 `stable`
- Added component [`Input`](https://github.com/MysteryPenguin/Mystery-UI/wiki/Input)
- Better linking of Mystery UI documentation

## Version 0.2.0-rc3 `pre-release`
- Removed namespace `MysteryUI` so that you have to write `import * as MysteryUI from "mystery-ui"`

## Version 0.2.0-rc2 `pre-release`
- Fixed recursive library elements (`Color` was `Color$3`, etc.)

## Version 0.2.0-rc1 `pre-release`
- Fixed `@link` links

## Version 0.1.4 `beta`

### [Button Component](github.com/MysteryPenguin/Mystery-UI/wiki/Button)
- Added `@link`

### [Color Class](github.com/MysteryPenguin/Mystery-UI/wiki/Color)
- Added `@link`

### Config
- Removed const `config`

### [Functions](github.com/MysteryPenguin/Mystery-UI/wiki/Functions)
- Added `@link` to function [`clone`](https://github.com/MysteryPenguin/Mystery-UI/wiki/Functions#clone)

### [Input Component](https://github.com/MysteryPenguin/Mystery-UI/wiki/Input)
- Removed property `props`
- Added `element`, `input`, `icon` and `text` from `props` as direct input param
- Added `@link`

## Version 0.1.3 `beta`

### Namespace MysteryUI
- Changed namespace to const

## Version 0.1.2 `beta`

### [Button Component](github.com/MysteryPenguin/Mystery-UI/wiki/Button)
- Default values now depend on `config`

### Config
- Changed name of const `defaultConfig` to `config`

### [Input Component](https://github.com/MysteryPenguin/Mystery-UI/wiki/Input)
- Default values now depend on `config`

## Version 0.1.1 `beta`

### [Button Component](github.com/MysteryPenguin/Mystery-UI/wiki/Button)
- Added to namespace `MysteryUI`

### [Color Class](github.com/MysteryPenguin/Mystery-UI/wiki/Color)
- Added to namespace `MysteryUI`

### Config
- Added const `defaultConfig` with type `DefaultConfig`

### [Functions](github.com/MysteryPenguin/Mystery-UI/wiki/Functions)
- Added function [`clone`](https://github.com/MysteryPenguin/Mystery-UI/wiki/Functions#clone) to namespace `MysteryUI`

### [Input Component](https://github.com/MysteryPenguin/Mystery-UI/wiki/Input)
- Added to namespace `MysteryUI`
- Added component [`Input`](https://github.com/MysteryPenguin/Mystery-UI/wiki/Input)

# Minor Update 0.1.0 `stable`
- Added component [`Button`](github.com/MysteryPenguin/Mystery-UI/wiki/Button)
- Added class [`Color`](github.com/MysteryPenguin/Mystery-UI/wiki/Color)
- Added function [`clone`](github.com/MysteryPenguin/Mystery-UI/wiki/Functions#clone)

## Version 0.1.0-rc2 `pre-release`
### [Button Component](github.com/MysteryPenguin/Mystery-UI/wiki/Button)
- Added property `font` to `buttonStyle`

## Version 0.1.0-rc1 `pre-release`
### [Button Component](github.com/MysteryPenguin/Mystery-UI/wiki/Button)
- Removed unessecary imports 

## Version 0.0.4 `beta`
### [Button Component](github.com/MysteryPenguin/Mystery-UI/wiki/Button)
- Changed `height` from `20%` to `100%` relative to the parent element
- Added `@see` as reference to the [Button Component Wiki](github.com/MysteryPenguin/Mystery-UI/wiki/Button)
- Interface `ButtonProps` for the params of the Button now extends [`React.HTMLAttributes<HTMLButtonElement>`](https://developer.mozilla.org/en-US/docs/Web/API/HTMLButtonElement), so that you can use every property on the [`Button Component`](github.com/MysteryPenguin/Mystery-UI/wiki/Button)

### [Color Class](github.com/MysteryPenguin/Mystery-UI/wiki/Color)
- Added description and `@see` for the whole class, every subclass and every method as reference to the [Color Class Wiki](github.com/MysteryPenguin/Mystery-UI/wiki/Color)

### [Functions](github.com/MysteryPenguin/Mystery-UI/wiki/Functions)
- Added description and `@see` to function `clone` as reference to the [Function Wiki](github.com/MysteryPenguin/Mystery-UI/wiki/Function#clone)

## Version 0.0.3 `beta`
### [Color Class](github.com/MysteryPenguin/Mystery-UI/wiki/Color)
- Added new static variables for new colors like `CYAN`, `YELLOW` etc
- Subclasses `RGB` and `RGBA` and the static colors are now marked as public
- Method `add` is not abstract anymore
- Added optional number param `a` to method `add`
- Subclasses `RGB` and `RGBA` now extend Color
- Constructor of `RGB` and `RGBA` is now marked as public
- Changed statics for colors case from camelCase to SCREAMING_SNAKE_CASE

## Version 0.0.2 `beta`
### [Button Component](github.com/MysteryPenguin/Mystery-UI/wiki/Button)
- Changed type of `buttonStyle.backgroundColor` from `[number, number, number]` to [`Color`](github.com/MysteryPenguin/Mystery-UI/wiki/Color)
- Changed default value of `buttonStyle.borderRadius` from `10px` to `16px`
- Removed parent `div` container
- Removed properties `className`, `id` and `style` from the `div` container
- Changed font to [`Comic Neue`](https://fonts.google.com/specimen/Comic+Neue)

### [Color Class](github.com/MysteryPenguin/Mystery-UI/wiki/Color)
- Added statics for prefabricated colors.
- Added abstract methods `add` and `transformToCSS`
- Added subclasses `RGB` and `RGBA` with constructor
- Added class [`Color`](github.com/MysteryPenguin/Mystery-UI/wiki/Color)

### [Functions](github.com/MysteryPenguin/Mystery-UI/wiki/Functions)
- Added function [`clone`](https://github.com/MysteryPenguin/Mystery-UI/wiki/Functions#clone)

## Version 0.0.1 `beta`
### [Button Component](github.com/MysteryPenguin/Mystery-UI/wiki/Button)
- Added component [`Button`](github.com/MysteryPenguin/Mystery-UI/wiki/Button)
