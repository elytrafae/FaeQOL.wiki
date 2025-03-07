The Mod.Call system enables cross-mod communication.

This uses a very simple interface of the first argument of the Mod.Call being the "command" that gets ran.
But how do you actually use it?

Inside your Mod's PostSetupContent method, do the following:
```cs
if (ModLoader.TryGetMod("FaeQOL", out Mod faeQOL)) {
    // This code gets executed if FaeQOL is enabled!
    faeQOL.Call("CommandName", ...);
}
```

The other page of this wiki will detail what Mod.Calls can be done with my mod, and what arguments are needed!
Note that an invalid command name or invalid arguments WILL raise an `ArgumentException` with accompanying text detailing what was wrong!