# Custom guis
This feature allows you to make dynamic commands loaded from datapacks. This is not to be confused with Minecraft's function command.
They are written in JS and are actually executed on the server. They are sandboxed and don't have access to anything except the command code.

## Files
The commands are in the `data/[your pack namespace]/anduril/commands` folder and its subfolders. To create a command, create a new file with only lowercase Latin letters, the digits 0-9, and the . or _ characters in the name and with a `.js` file extension.

There is a utility command, `/anduril_reload` which reloads all the server's resources.

## Writing a command
The name of the file will be the name of the command. There are several special global variables:
* `util` The utility object. (see [IScriptUtil](https://github.com/SybylineNetwork/Anduril/blob/master/src/main/java/sybyline/anduril/scripting/api/common/IScriptUtil.java))
* `server` The server wrapper object. (see [IScriptServer](https://github.com/SybylineNetwork/Anduril/blob/master/src/main/java/sybyline/anduril/scripting/api/server/IScriptServer.java))
* `cmd` The command wrapper object. (see [IScriptCommand](https://github.com/SybylineNetwork/Anduril/blob/master/src/main/java/sybyline/anduril/scripting/api/server/IScriptCommand.java))

Here's an example command that demonstrates a few basic concepts and uses some in-depth features:

```javascript
cmd.arg_player_self("player").arg_double("num", 5.5).runs(function(args, defaults) {
  var data = args.player.data();
  if (defaults.num) {
    data.setData("test_number", args.num);
  } else if (data.containsData("test_number")) {
    args.player.send_chat("test_number: " + data.getData("test_number"));
  } else {
    args.player.send_chat("Nothing");
  }
  if (args.num == 69) {
    server.command("/summon minecraft:zombie %s {}", args.player.pos().add(10, 0, 10));
  }
  var i = 5;
  var func = function() {
    if (--i > 0) util.call_sync(func, 5);
    var up = args.player.pos().asVector().add(0, i, 0).asIntVector();
    server.command("/setblock %s minecraft:stone", up);
    args.player.send_chat(util.color(util.format("&7Thing: %s %s", i, up)));
  };
  util.call_sync(func);
});
```