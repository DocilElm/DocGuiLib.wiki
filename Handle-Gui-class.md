### What does it do ?
This class is _currently_ used to handle all of the necessary backend stuff.
[Source code](https://github.com/DocilElm/DocGuiLib/blob/main/DocGuiLib/core/Gui.js)
  + Drawing normal/custom components.
  + Making a CT Gui and handle the registers for the window.
  + Makes a window that will add every component in #draw method as a child to the window.
### Parameters
Currently this class requires 2 different parameters.
  + FilePath: The color scheme json file path.
  + ModuleName: The module name where the color scheme path is at.
### Methods
  + setColorScheme(filePath): Sets the current color scheme json to the given one.
  + setCommand(name): Sets the command to open this gui with.
  + getColorScheme: Gets the currently set color scheme as json.
  + getWindow: Gets the current window
  + _drawNormal(components): Draws the given component(s) as elementa would normally instead of using the _create method for custom elements _Internal use._
  + draw(components, isComponent): Draws the given component(s) with _create() method unless you set isComponent to false then it'll draw with the above method.