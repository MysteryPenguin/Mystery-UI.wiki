> [!WARNING]
> This class is still in beta and may will be removed in the future.

The abstract class color is a class used for properties that describe a color, but which still have to be calculated mathematically.

# Content
> [!NOTE]
> Only things marked with the keyword `public` are explained here

## Methods

add`(`value: `number`, a?: `number` `)`: `this`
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
### RGB extends Color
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

### RGBA extends Color
The same class like RGB except of the alpha property.

#### Methods
> [!NOTE]
> Things have already been explained in the class Color won’t be explained here.

constructor`(`r: `number`, g: `number`, b: `number`, a: `number` `)`

The same like in the class RGB expect of a which stands for alpha.

## Statics
WHITE = `new Color.RGB(255, 255, 255)`

BLACK = `new Color.RGB(0, 0, 0)`

RED = `new Color.RGB(255, 0, 0)`

ORANGE = `new Color.RGB(255, 127, 0)`

YELLOW = `new Color.RGB(255, 255, 0)`

LIME = `new Color.RGB(127, 255, 0)`

GREEN = `new Color.RGB(0, 255, 0)`

AQUAMARINE = `new Color.RGB(0, 255, 127)`

CYAN = `new Color.RGB(0, 255, 255)`

SKY_BLUE = `new Color.RGB(0, 127, 255)`

BLUE = `new Color.RGB(0, 0, 255)`

PURPLE = `new Color.RGB(127, 0, 255)`

VIOLET = `new Color.RGB(255, 0, 255)`

PINK = `new Color.RGB(255, 0, 127)`

