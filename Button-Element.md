### How it looks
![image](https://github.com/DocilElm/DocGuiLib/assets/65479309/6a52667c-39e7-49c3-a605-e9126ac7bca5)

### Parameters
  + String
  + X
  + Y
  + Width
  + Height

### Example code
```js
// Obviously at the top of your file you have to import the class itself
// This is just an example therefor this import code won't work for you
// since this is taking the path from this library's directory
import ButtonElement from "./elements/Button"
import HandleGui from "./core/Gui"

// Then we create the actual button with the given params
const exampleButton = new ButtonElement("test", 1, 5, 80, 8)
    // Adding a custom click event to trigger whenever this button is clicked
    .onMouseClickEvent(() => ChatLib.chat("test 1"))

// You can use the [HandleGui] class to render the button in the screen
// Creating a new gui with the given params and setting the command
const gui = new HandleGui("data/DefaultColors.json").setCommand("testdoc")
    // Drawing the button itself
    .draw(exampleButton)
```