> [!WARNING]
> This class is still in beta and may will be removed in the future.

The abstract class color is a class used for properties that describe a color, but which still have to be calculated mathematically.

# Content
> [!NOTE]
> Only things marked with the keyword `public` are explained here

## Methods

abstract add`(`value: `number` `)`: `this`
<br/>
This method adds `value` to every color attribute.

    const color = new Color.RGB(0, 0, 0).add(32);
    console.log(`${color.first} ${color.second} ${color.third}`); // Output: 32 32 32

abstract transformToCSS`(` `)`: `string`
<br/>
Transform the class Color to a CSS color.

    const color = new Color.RGB(0, 0, 0).transformToCSS();
    console.log(color); // Output: rgb(32, 32, 32)

## Subclasses
### RGB
The RGB subclass is a class where you can add RGB values.

#### Methods
> [!NOTE]
> Things have already been explained in the class Color won’t be explained here.

constructor`(`r: `number`, g: `number`, b: `number` `)`
<br/>
The constructor has three different params which are nessecary for the rgb color:

r for red

g for green

b for blue

### RGBA
The same class like RGB except of the alpha property.

#### Methods
> [!NOTE]
> Things have already been explained in the class Color won’t be explained here.

constructor`(`r: `number`, g: `number`, b: `number`, a: `number` `)`

The same like in the class RGB expect of a which stands for alpha.
<br/>
The method `add` has in this class a new parameter called `a` to add any number to the alpha property.

## Statics
white = `new Color.RGB(255, 255, 255)`

black = `new Color.RGB(0, 0, 0)`

red = `new Color.RGB(255, 0, 0)`

green = `new Color.RGB(0, 255, 0)`

blue = `new Color.RGB(0, 0, 255)`

