# Custom guis
This feature allows you to make dynamic interactive guis to display information to players.
They are written in JS and are actually executed on the client. Don't worry, though, they are sandboxed and don't have access to anything except rendering code. They can't be used to cheat, as there is also no access to the game state.

## Files
The guis are in the `assets/[your pack namespace]/anduril/guis` folder and its subfolders. To create a gui, create a new file with only lowercase Latin letters, the digits 0-9, and the . or _ characters in the name and with a `.js` file extension.

## Displaying a gui
The guis can only be displayed by using the command `/anduril_gui <players> <loc> [<redisplay>] [<data>]`.
* `<players>` The players to whom the gui will be displayed.
* `<loc>` The location in the resourcepack of the gui. For example, to display a gui named `assets/sybyline/guis/testgui.js`, you would need to pass `sybyline:testgui` as the argument.
* `[<redisplay>]` Whether this gui should replace any custom guis the player might have open. If `false`, it can be used to update the client with data.
* `[<data>]` A compound NBT tag representing the data the client should use.

## Writing a gui
There are six functions that you can define to draw gui elements and update them:
* `tick` This function is called every Minecraft client tick and can be used to update some things in your gui.
* `init` This is where you set up your screen and add basic elements to it.
* `update_data` This is called when the server sends custom data to the client. The custom data is placed in the global variable `data`.
* `render_pre` Render function that gets called before the widgets (buttons etc.) you added are rendered. Render backgrounds here.
* `render` Render function that gets called after the widgets, but before subscreens are rendered.
* `render_post` Render function that gets called after everything. Render text and tooltips here.

There are three numerical variables bound on the render calls:
* `mouseX` and `mouseY` The position of the cursor on the screen.
* `partialTicks` The time of the current frame in-between ticks, e.g., `0.5` means halfway between frames.
There is one global variable bound on the tick call:
* `ticks` The number of ticks the player has existed.

There are several special global variables:
* `util` The utility object. (see [IScriptUtil](https://github.com/SybylineNetwork/Anduril/blob/master/src/main/java/sybyline/anduril/scripting/api/common/IScriptUtil.java))
* `screen` The window context object. (see [IScriptWindow](https://github.com/SybylineNetwork/Anduril/blob/master/src/main/java/sybyline/anduril/scripting/api/client/IScriptWindow.java))
* `gui` The renderer context object. (see [IScriptUtil](https://github.com/SybylineNetwork/Anduril/blob/master/src/main/java/sybyline/anduril/scripting/api/client/IScriptGui.java))
