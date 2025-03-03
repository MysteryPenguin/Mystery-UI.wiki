> [!WARNING]
> This component is still in beta and may will be removed in the future.

The Button is a UI-Component for a better designed button

![button](https://github.com/user-attachments/assets/29299b1c-f1f4-4bdd-84e7-a54fe63a32bf)

# Using the Button
First you have to import the Button from Mystery-UI

    import { Button } from "mystery-ui;

Then you can add the button like normal JSX-Element.

    <Button>Enter text</Button>

> [!NOTE]
> You have to write "Button" because it's the component from Mystery-UI.
> <br/>
> If you wrote "button" instead of "Button", it would be the normal html button `<button></button>`

# Customizing the Button
There are some params that will help you to change some things.
<br/>
The parameters are written into the opening button tag like this:

`<Button type="button" onClick={() => {}}></Button>`

## Params
The params are listed here.
> [!NOTE]
> Other react params like `className` are not supported.
> <br/>
> Wrap it into a div tag to use this params.
> <br/>
> The button will be the same width and 20% of the height of the parent element.

buttonStyle: `ButtonStyleProps`
Describes the style of the button.
> [!NOTE]
> Due to an interface, so that it is an object, further props are declared under buttonStyle.

> backgroundColor: `Color` = `new Color.RGB(24, 215, 54)`
> <br/>
> Determines the color of the button whose default color is green.
> 
> color: `string` = `white`
> <br/>
> Determines the color of the text on the button.
> 
> borderRadius: `string` = `16px`
> <br/>
> Sets the border radius of the button.
>
> font: `string` = [`'Comic Neue', cursive`](https://fonts.google.com/specimen/Comic+Neue)
> <br/>
> Changes the font of the button

> [!NOTE]
> If you want to use another font which is not supported by every browser you have to import the font using the `link` tag.
> <br/>
> For [Comic Neue](https://fonts.google.com/specimen/Comic+Neue) you have to do that as well.

All other properties are the default for the [`HTMLAttributes<HTMLButtonElement>`](https://developer.mozilla.org/en-US/docs/Web/API/HTMLButtonElement).
There you are able to look up all other properties

> [!WARNING]
> It’s possible that something broke if you use properties from react.

# Example
    import './App.css'
    import { Button } from "mystery-ui";

    function App() {
      return (
        <>
          <Button 
            type="button" 
            buttonStyle={{ 
              backgroundColor: Color.RED
            }} 
            onClick={() => console.log("You clicked me")}
          >
            Text
          </Button>
        </>
      )
    }

    export default App