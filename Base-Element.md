### What does it do ?
this element is mostly used internally and it's purpose is to hold everything together
[Source code](https://github.com/DocilElm/DocGuiLib/blob/main/DocGuiLib/elements/Base.js)
### Handles
  + Position of the element
  + Size of the element
  + Custom events of the element (e.g onMouseClickEvent, onMouseReleaseEvent)
  + Default values and values
  + String (in case the element requires it)
  + Element type
  + Color scheme
### Parameters
This class accepts up to 7 different values
  + X
  + Y
  + Width
  + Height
  + Default Value/Value
  + Color scheme
  + Element type

### Example code
```js
// Obviously at the top of your file you have to import the class itself
// This is just an example therefor this import code won't work for you
// since this is taking the path from this library's directory
import BaseElement from "./Base"

// We can then make an element class with this
// e.g https://github.com/DocilElm/DocGuiLib/blob/main/DocGuiLib/elements/Button.js

// Extending the button class to the base element
// so that we can have all of that class's methods
class ButtonElement extends BaseElement {
    /**
     * @param {String} string The string text to render on the button
     */
    constructor(string = "Placeholder", x, y, width, height) {
        // Using super() here (if you don't know what it does)
        // it basically creates a new BaseElement with the given params
        super(x, y, width, height, string, null, "Button")
    }

    /**
     * - Creates this [Button] component and returns it
     * @returns {Button}
     */
    _create(colorScheme) {
        // If the main class [HandleGui] gives a color scheme
        // then we set that to this class's color scheme in case we don't have any set
        if (!this.colorScheme) this.setColorScheme(colorScheme)

        // Basically just elementa code. creating the button and text
        this.button = new UIRoundedRectangle(3)
            .setX(this.x)
            .setY(this.y)
            .setWidth(this.width)
            .setHeight(this.height)
            .setColor(this._getColor("backgroundBox"))

        this.text = new UIWrappedText(this.value)
            .setX(new CenterConstraint())
            .setY(new CenterConstraint())
            .setChildOf(this.button)

        // Event handlers
        // Using elementa components methods to call our custom events
        this.button.onMouseClick((comp, event) => {
            // Trigger the custom event set by the user
            // If the user set the [shouldCancel] param to true
            // then this function will return 1 which then will cancel the following code
            // this is to ensure that the custom set event by the dev (aka the bottom animation in this case)
            // is cancelled
            if (this._triggerEvent(this.onMouseClick, comp, event) === 1) return
            
            animate(comp, (animation) => {
                animation.setColorAnimation(
                    Animations.OUT_EXP,
                    0.2,
                    new ConstantColorConstraint(this._getColor("mouseClick")),
                    0
                    )
                
                animation.onComplete(() => {
                    comp.setColor(this._getColor("backgroundBox"))
                })
            })
        })

        // Return the main component so that the [HandleGui] class can set it as a children
        return this.button
    }
}
```