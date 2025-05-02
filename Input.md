> [!WARNING]
> This component is still in beta and may be removed in the future.
The component Input is a styled input.

![Input](https://github.com/user-attachments/assets/aaeb2c7a-1283-4c04-9db2-1fa5a678a48a)

# Using the Input
First you have to import the input from Mystery-UI.

```
import { Input } from "mystery-ui;

```

Then you can add the button like normal JSX-Element.

```
<Input>Enter text</Input>
```

> [!Note]
> You have to write "Input" because it's the component from Mystery-UI.
> If you wrote "input" instead of "Input", it would be the normal html input `<input/>`

# Customizing the Input
There are some parameters that will help you to change some things.
The parameters are written into the opening input tag like this:

```
<Input text="Example" onChange={() => {}}>Text</Input>
```

## Parameters
The params are listed here.

inputStyle: `InputStyleProps`
<br/>
Describes the style of the input.

> [!Note]
> Due to an interface, so that it is an object, further props are declared under inputStyle.
---

borderColor: `string` = `"white"`
<br/>
Determines the border color of the input.

---

text: `string` = `""`
<br/>
The text which is moving upwards if it's focused.

> [!Note]
> In the latest version the following parameters are summarized under `props` but it will be removed it the future.

element: [`HTMLAttributes<HTMLDivElement>`](https://developer.mozilla.org/en-US/docs/Web/API/HTMLDivElement)
<br/>
React properties of the parent div tag.

input: [`HTMLAttributes<HTMLInputElement>`](https://developer.mozilla.org/en-US/docs/Web/API/HTMLButtonElement)
<br/>
React properties of the actual input.

text: [`HTMLAttributes<HTMLSpanElement>`](https://developer.mozilla.org/en-US/docs/Web/API/HTMLButtonElement)
<br/>
React properties of the text which is moving upward if the input is focused.
 
icon: [`HTMLAttributes<HTMLDivElement>`](https://developer.mozilla.org/en-US/docs/Web/API/HTMLButtonElement)
<br/>
React properties of the div element on the right of the input.

> [!WARNING]
> It’s possible that something broke if you use properties from react.

# Example
```
import './App.css'
import { Button } from "mystery-ui";

function App() {
  return (
    <>
      <Input 
        text="Text"
        onChange={() => console.log("You changed me")}
      >
        Text
      </Input>
    </>
  )
}

export default App
```