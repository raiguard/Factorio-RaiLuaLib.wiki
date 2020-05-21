# RAILUALIB IS BEING DEPRECATED, USE [FLIB](https://github.com/factoriolib/flib) INSTEAD!

RaiLuaLib is being made for my personal use, but I am designing it in a way that will allow others to use it as well. This wiki contains documentation on how to use the lualib.

### File paths
All modules are contained in the `__RaiLuaLib__.lualib` directory, and that is how you will require them. For example, `local event = require('__RaiLuaLib__.lualib.event')`. Each module's filename is just the name of the module, lowercase.

Requires **must** use periods (`.`), **not** slashes (`/`). If you use slashes in your requires, bad things will happen!

### Global data
Several of the modules deal with data in the `global` table. These are all kept under `global.__lualib`. _DO NOT, UNDER ANY CIRCUMSTANCES, MANUALLY MODIFY OR READ THIS TABLE!_ Do everything through the functions provided by the lualib. If not, things will break!

On occasion, I may change how the global data is structured. In this case, the modules will handle their own migrations. I will try to keep these changes to a minimum, but they are guaranteed to break your mod if you manually read or modify the data.

### Events
Several of the modules directly listen for certain game events. These will be using the event module, and if something is using the event module, _everything_ must use it. **If you use RaiLuaLib in your mod, you _must_ use the event module. Otherwise the other modules may not behave properly.**

### Module documentation
Each module's documentation lists the functions available, usage for each one, and general tips and tricks on where and how to use the module.

- [Event](Event)
- [GUI](GUI)
- [Migration](Migration)
- [Translation](Translation)