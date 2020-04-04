WORK IN PROGRESS

`local translation = require('__RaiLuaLib__.lualib.translation')`.

[Click to view usage examples](https://github.com/raiguard/Factorio-RaiLualib/blob/master/src/tests/translation/control.lua).

## Functions

### start(player, dictionary_name, data, options)
Starts a translation.

#### Parameters
- player :: [LuaPlayer](https://lua-api.factorio.com/latest/LuaPlayer.html)
- dictionary_name :: [string](https://lua-api.factorio.com/latest/Builtin-Types.html#string)
- data :: [TranslationData](#translationdata)
- options :: [TranslationOptions](#translationoptions)

### cancel(player, dictionary_name)
Cancels translation of the specified dictionary.

#### Parameters
- player :: [LuaPlayer](https://lua-api.factorio.com/latest/LuaPlayer.html)
- dictionary_name :: [string](https://lua-api.factorio.com/latest/Builtin-Types.html#string)

### cancel_all_for_player(player)
Cancels all translations for the given player.

#### Parameters
- player :: [LuaPlayer](https://lua-api.factorio.com/latest/LuaPlayer.html)

### cancel_all()
Cancels all mod translations.