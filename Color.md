The abstract class color is a class used for properties that describe a color, but which still have to be calculated mathematically.

# Abstract attributes and methods
> [!NOTE]
> Only the methods and attributes marked with the keyword `public` are explained here

add(value: `number`): `this`
<br/>
This method adds `value` to every color attribute.

    const color = new Color.RGB(0, 0, 0).add(32);
    console.log(`${color.first} ${color.second} ${color.third}`); // Output: 32 32 32

transformToCSS(): `string`
<br/>
Transform the class Color to a CSS color.

    const color = new Color.RGB(0, 0, 0).transformToCSS();
    console.log(color); // Output: rgb(32, 32, 32)
  